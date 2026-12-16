# ADR-003: Coreografia e processamento dos pipelines contínuos stateless

**Data:** 2026-12-07  
**Status:** Proposto

## Contexto

Hoje o `extractloadlivedata` registra cada arquivo na tabela `to_be_processed.raw`, que o `orchestratetransform` consulta para disparar o `transformlivedata` ([ADR legado 0002](../legacy/adr/0002-microservico-extracao-apscheduler.md)). Os demais pipelines contínuos são encadeados por Airflow Datasets ([ADR legado 0010](../legacy/adr/0010-airflow-datasets-para-orquestracao.md)).

Os pipelines que rodam continuamente foram projetados para serem desacoplados do Airflow: cada DAG é uma wrapper que chama uma função Python, e entre elas trafega apenas um `logical_date_string`. Com a ingestão a cada 1 minuto, são 1.440 execuções por dia.

Hoje um arquivo com falha no `transformlivedata` é retentado para sempre, e a ordem de processamento só se mantém enquanto as execuções têm sucesso. O backfill precisa conseguir passar todo o histórico pelos pipelines e reconstruir todas as camadas seguintes, pois é necessário sempre que o modelo de dados ou o processamento mudam.

**Escopo:** os pipelines contínuos stateless (`transformlivedata`, `updatelatestpositions` e `refinedtripfacts`). O `refinedfinishedtrips`, stateful, é tratado no [ADR-004](./004-pipeline-stateful-refinedfinishedtrips.md) e aparece aqui apenas no fluxo de mensagens.

## Decisão

### Coreografia

Substituir a tabela de solicitações e os Airflow Datasets por **Amazon SQS**, com uma fila **FIFO** por consumidor, e usar **Amazon SNS** apenas onde há mais de um consumidor.

| Origem | Destino |
|---|---|
| `extractloadlivedata` | fila do `transformlivedata` |
| `transformlivedata` | tópico SNS FIFO, que alimenta as filas do `refinedfinishedtrips` e do `updatelatestpositions` |
| `refinedfinishedtrips` | fila do `refinedtripfacts` |

- **Por que SQS:** basta trocar a wrapper fina do Airflow por um handler que lê a mensagem, chama a mesma função e publica um evento conforme definido no contrato das mensagens. É o equivalente mais próximo do modelo produtor/consumidor dos Datasets.
- **Por que uma fila, e não um evento entregue diretamente:** se o serviço que recebe um evento direto falhar, ele não faz o processamento quando voltar. No SQS a mensagem permanece até ser processada com sucesso.
- **Por que SNS só no fan-out:** cada mensagem de uma fila é entregue a um consumidor, e `transformed_positions_ready` tem dois. Nos demais casos um tópico acrescentaria recursos e permissões sem benefício.
- **Por que o serviço de ingestão é o produtor:** ele retenta a partir do disco até o SQS aceitar a mensagem.

### Contrato das mensagens

As mensagens entre os pipelines são **eventos**, não comandos: fatos que já aconteceram, publicados pelo pipeline que os produziu, que não sabe quem os consome.

Uma mensagem carrega uma **referência aos dados, nunca os dados**. O componente que grava os dados é dono do layout deles, então a mensagem carrega o caminho, e nenhum consumidor o monta a partir de configuração.

Uma mensagem tem um envelope, com o contexto, e um payload, com a referência aos dados.

| Campo do envelope | Significado |
|---|---|
| `event_type` | O que aconteceu |
| `event_version` | A versão do contrato |
| `event_id` | Identifica a mensagem, para reconhecer uma repetição |
| `correlation_id` | Identifica a cadeia dos dados |
| `producer` | O serviço que a publicou, e seu `execution_id` |
| `published_at` | Quando foi publicada |

| Campo do payload | Significado |
|---|---|
| `logical_date` | A identidade dos dados |
| `location` | Onde estão os dados que foram gravados: `s3://<bucket>/<caminho>/<arquivo>` para um arquivo, `table://<schema>/<tabela>` para uma tabela de banco |

Para uma tabela, as linhas são as da `logical_date`. Configurações de conexão e credenciais não fazem parte da mensagem.

Regras do `correlation_id`:
- É criado uma única vez, pelo componente onde o dado nasce, e repassado sem alteração.
- Um pipeline o recebe como parâmetro e nunca o deriva.
- É um dos parâmetros de entrada do pipeline, recebido da mesma forma qualquer que seja o modo de iniciá-lo.
- É opcional, pois uma execução manual pode não tê-lo.

**Repetições e ordem:** um consumidor pode receber a mesma mensagem mais de uma vez, e isso é seguro, pois todo o processamento é idempotente. A ordem é mantida pelas filas FIFO.

Exemplo:

```json
{
  "envelope": {
    "event_type": "positions_transformed",
    "event_version": 1,
    "event_id": "c4b81d02-3e6a-4f97-a1d5-6f2e9b7c8a10",
    "correlation_id": "2026-12-15T14:58:00Z",
    "producer": {
      "service": "transformlivedata",
      "execution_id": "e2d6f7a9-14bc-4c83-9a5e-3b0c7d1f6e42"
    },
    "published_at": "2026-12-15T14:58:31Z"
  },
  "payload": {
    "logical_date": "2026-12-15T14:58:00Z",
    "location": "s3://<bucket>/<path>/<file>.parquet"
  }
}
```

### Processamento ao vivo

- **O `transformlivedata`, o `updatelatestpositions` e o `refinedtripfacts` rodam em AWS Lambda.** A memória e o limite de tempo são uma questão de dimensionar cada função.
- O handler recebe a mensagem, chama o pipeline, publica a mensagem seguinte em caso de sucesso e só então permite que a mensagem seja excluída.
- **FIFO, com um grupo de mensagens por fila:** mantém uma execução por vez e a ordem de criação.

### Falhas e reinvocação

Hoje as retentativas são definidas no Airflow, não nos pipelines: o `orchestratetransform` dispara novamente uma execução com falha do `transformlivedata`, o `refinedtripfacts` tem 3 retentativas de task, e o `updatelatestpositions` e o `refinedfinishedtrips` não têm nenhuma. Cada DAG também permite uma execução por vez. Na nova arquitetura nada disso acontece a menos que seja projetado, então a política é definida por pipeline.

A entrega é a informação das viagens. Uma execução do `transformlivedata` que não é processada deixa uma lacuna nas posições que compõem uma viagem, e a posição raw existe, caso contrário a ingestão não teria enviado a mensagem. O que decide é se o erro é recuperável, não quantas vezes foi tentado.

- **`transformlivedata`, erro recuperável: esperar.** Por exemplo, uma dependência de serviço indisponível, timeout ou limitação de taxa. A mensagem permanece na fila e o handler é invocado novamente com ela até ter sucesso. A ordem é mantida, e as mensagens atrás dela esperam.
- **`transformlivedata`, erro irrecuperável: seguir adiante.** O próprio dado raw é inválido e não pode ser capturado novamente. O handler envia a mensagem à dead-letter queue por conta própria, não pela contagem de recebimentos, e o fluxo continua. O arquivo raw permanece no S3, então o que puder ser recuperado é reprocessado depois por backfill.
- **Um erro não classificado espera por padrão:** pular perde posições de uma viagem, enquanto esperar apenas a atrasa.
- **Nenhum limite automático para a espera:** seguir adiante após algum tempo deixaria lacunas nas viagens. Um alarme sobre a idade da mensagem mais antiga mostra o bloqueio, e uma pessoa decide se corrige a causa ou move a mensagem para a dead-letter queue.
- **O pipeline precisa informar se uma falha é recuperável**, para que o handler aplique essa regra.
- **`updatelatestpositions`: sem reinvocação.** Ele mostra apenas o estado atual, então a próxima mensagem corrige. Seu handler reporta uma execução com falha e retorna sucesso, então a mensagem é excluída, sem reentrega e sem dead-letter queue.
- **`refinedtripfacts`: reinvocações limitadas, depois a dead-letter queue.** Uma execução perdida deixa viagens sem fatos, e repeti-la é seguro, pois as linhas que já existem são ignoradas. O intervalo entre as tentativas, vezes o número de tentativas, precisa ser longo o bastante para cobrir uma indisponibilidade de qualquer serviço da AWS que o pipeline use; caso contrário, a indisponibilidade envia suas mensagens à dead-letter queue.
- **`refinedfinishedtrips`:** espera-se o mesmo raciocínio do `updatelatestpositions`, e ele é tratado no [ADR-004](./004-pipeline-stateful-refinedfinishedtrips.md).
- Um problema em uma camada seguinte pode ter solução, corrigindo o código do pipeline que produziu o dado e reprocessando.

#### Enquanto o `transformlivedata` espera

A ingestão continua funcionando, pois as posições não podem ser capturadas novamente, então a fila cresce. Os arquivos raw são a fonte da verdade, e a fila guarda apenas notificações. As mensagens são drenadas uma por vez: com uma execução de cerca de 20 segundos (assumido, não medido) e uma mensagem chegando por minuto, a fila drena 2 mensagens por minuto, então recuperar o atraso leva cerca de metade da duração da indisponibilidade.

| Duração da indisponibilidade | Mensagens acumuladas | Tempo para recuperar |
|---|---|---|
| 30 minutos | 30 | cerca de 15 minutos |
| 1 hora | 60 | cerca de 30 minutos |
| 1 dia | 1.440 | cerca de 12 horas |

### Backfill

Os detalhes de processamento abaixo foram definidos sobre o `transformlivedata`.

- **Uma máquina de estados do AWS Step Functions para o backfill do `transformlivedata`**, iniciada manualmente pelo console da AWS com os **timestamps de início e fim da janela** como entrada. A única permissão necessária é iniciá-la, e o console mostra os logs e o progresso de cada execução.
- Ela processa os arquivos da janela fora das filas ao vivo, com até **5 execuções da Lambda ao mesmo tempo** (uma concorrência máxima ajustável). Ao terminar, publica um evento com a janela para os pipelines seguintes por SQS.
- **Por que Step Functions:** é um lote longo, iniciado manualmente, que se beneficia dos logs e da visão de cada execução. Cada passo é a execução normal do pipeline, então não há código de processamento extra para manter.
- **O mesmo código e a mesma imagem:** o pipeline é um **pacote** que não depende de quem o chama. Uma única **imagem de container versionada**, enviada uma vez ao ECR, atende o handler ao vivo e o backfill, com um ponto de entrada diferente que não publica no tópico ao vivo. Motivo: os dois executam sempre o mesmo código, com um único build e deployment, e o rollback é aplicar a versão anterior.
- **Seguro para repetir:** um backfill pode ser executado novamente sobre a mesma janela.
- Dados com mais de cerca de 90 dias podem ficar em uma classe de armazenamento mais fria, e seu backfill é um processo manual que pode exigir restauração.
- O `updatelatestpositions` não precisa de backfill, pois guarda apenas o estado atual.

#### Tempo do backfill

Com 5 execuções ao mesmo tempo e cerca de 20 segundos por execução (assumido, não medido), o backfill processa cerca de 15 arquivos por minuto:

| Janela | Arquivos | Tempo |
|---|---|---|
| 1 dia | 1.440 | cerca de 1,6 hora |
| 1 mês | 43.200 | cerca de 2 dias |
| 1 ano | 525.600 | cerca de 24 dias |

A Lambda ao vivo e o backfill compartilham a concorrência de Lambda da conta, então os pipelines ao vivo precisam de concorrência reservada, para que um backfill não os esgote.

#### Pipelines seguintes

O backfill do `transformlivedata` inicia a reconstrução das camadas seguintes por SQS.

- **Separado das filas ao vivo:** os dados atuais nunca são atrasados, e por isso o backfill nunca publica nelas.
- **O `updatelatestpositions` não participa:** ele esvazia e recarrega a partir do snapshot que recebe, então um snapshot antigo sobrescreveria o estado atual, e ele não precisa de backfill.
- **O evento carrega a janela:** os timestamps de início e fim da janela.
- **O `transformlivedata` não tem fila de backfill:** ele é o início da cadeia e é iniciado apenas manualmente.

#### Backfill do `refinedtripfacts`

O mecanismo acima é assumido inicialmente como a abordagem sugerida para esse pipeline até que uma análise e revisão mais profundas sejam feitas.

- Uma reconstrução do `refinedtripfacts` precisa substituir os fatos que já existem.
- Esse mecanismo pode não ser a melhor abordagem, e uma task ECS pode ser uma opção. Isso será decidido após uma revisão arquitetural desse pipeline.

## Alternativas consideradas e descartadas

- **Notificações de eventos do S3 como produtor:** um evento não pode ser solicitado novamente; se não chegar à fila, nada registra que há um arquivo aguardando.
- **Evento entregue diretamente ao consumidor:** o processamento se perde se o consumidor falhar.
- **Fila standard:** não mantém a ordem de processamento.
- **Reinvocar o handler a cada erro, para sempre:** um arquivo cujo dado nunca poderá ser processado ficaria em loop sem ser resolvido. Apenas os erros recuperáveis esperam.
- **Reinvocações limitadas e depois seguir adiante, para todo erro:** um erro recuperável, como uma indisponibilidade, enviaria posições à dead-letter queue e deixaria lacunas nas viagens.
- **Step Functions para os pipelines contínuos:** viável, mas com mais lock-in e mais trabalho.
- **MWAA, provisionado ou serverless:** não se encaixa no intervalo de 1 minuto. Executar o Airflow em intervalos de 1 ou mesmo 2 minutos não é uma boa prática, pois ele é feito para agendamento em lote. Pesam também o custo (cerca de US$ 350 e US$ 240 por mês, respectivamente, estimados) e o atraso de agendamento do Airflow.
- **Airflow auto-gerenciado no ECS:** executar o Airflow em containers só faz sentido no EKS, que não faz parte da proposta atual.
- **Kinesis:** um stream só pode ser retrocedido a um ponto de partida, dentro de sua retenção, e o backfill precisa poder usar todo o histórico.
- **Backfill pela fila ao vivo:** os dados atuais esperariam atrás dos antigos, e o `updatelatestpositions` sobrescreveria o estado atual com um snapshot antigo.
- **Um tópico SNS para o backfill:** cada mensagem de backfill tem um consumidor, então um tópico acrescentaria recursos e permissões sem benefício.
- **Executar o backfill de cada pipeline manualmente, em ordem:** nenhum recurso novo, mas a coordenação é manual e nada controla o fluxo.
- **Uma fila de backfill para o `transformlivedata`, só para iniciar todas as etapas da mesma forma:** ele é o início da cadeia, então a fila seria artificial.
- **Uma máquina de estados para o backfill de todos os pipelines:** acoplaria os pipelines, que de outra forma se encadeiam apenas por eventos.
- **Uma task ECS para o backfill do `transformlivedata`:** seria mais rápida, pois carregaria a `trip_details` uma vez, mas uma task simples é mais difícil de monitorar, e uma que otimiza o fluxo de várias execuções é mais código para manter.
- **Uma implementação separada para o backfill:** duas versões do mesmo pipeline para manter.

## Consequências

**Positivo:**
- A lógica de negócio dos pipelines permanece.
- Reinvocação, dead-letter queue e alarmes de idade das mensagens são gerenciados.
- O processamento ao vivo e o backfill usam o mesmo código.
- O backfill do `transformlivedata` pode iniciar a reconstrução das camadas seguintes por mensagens.
- Falhas recuperáveis se resolvem sozinhas, sem perder posições.
- Os pipelines que mostram apenas o estado atual se recuperam sem acúmulo.

**Negativo / Tradeoffs:**
- O backfill acrescenta filas para os pipelines seguintes, a serem definidas em suas revisões.
- O backfill do `transformlivedata` tem sua própria máquina de estados, e compartilha a concorrência de Lambda com os pipelines ao vivo.
- Uma mensagem que falha com um erro recuperável retém as seguintes até ter sucesso, e a fila cresce enquanto a ingestão continua funcionando. Com uma execução de cerca de 20 segundos, recuperar o atraso leva cerca de metade da duração da indisponibilidade.
- Os arquivos enviados à dead-letter queue ficam fora de ordem, e sua recuperação é manual.
- O SQS retém uma mensagem por no máximo 14 dias, inclusive na dead-letter queue. O arquivo raw permanece no S3.
- Cada consumidor precisa, em regra, terminar em menos de 60 segundos para não acumular fila. Assumem-se cerca de 20 segundos para o `transformlivedata`; ainda não medido.

## Pontos em aberto

- Como uma execução manual e um backfill atendem ao contrato das mensagens, incluindo os eventos de janela do backfill: o formato da janela, se seu fim é inclusivo e seu fuso horário.
- O mecanismo de backfill do `refinedtripfacts`, a ser decidido após uma revisão arquitetural do pipeline. O mecanismo acima é assumido nesse meio tempo, e uma task ECS é uma opção.
- Como detectar trabalho que expire em uma dead-letter queue.
