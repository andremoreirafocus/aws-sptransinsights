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

- **Por que SQS:** basta trocar a wrapper fina do Airflow por um handler que lê a mensagem, chama a mesma função e publica o mesmo dado. É o equivalente mais próximo do modelo produtor/consumidor dos Datasets.
- **Por que uma fila, e não um evento entregue diretamente:** se o serviço que recebe um evento direto falhar, ele não faz o processamento quando voltar. No SQS a mensagem permanece até ser processada com sucesso.
- **Por que SNS só no fan-out:** cada mensagem de uma fila é entregue a um consumidor, e `transformed_positions_ready` tem dois. Nos demais casos um tópico acrescentaria recursos e permissões sem benefício.
- **Por que o serviço de ingestão é o produtor:** ele retenta a partir do disco até o SQS aceitar a mensagem.

### Processamento ao vivo

- O handler recebe a mensagem, chama o pipeline, publica a mensagem seguinte em caso de sucesso e só então permite que a mensagem seja excluída.
- **FIFO, com um grupo de mensagens por fila:** mantém uma execução por vez e a ordem de criação.
- **Retentativas limitadas e curtas, depois uma dead-letter queue (`transformlivedata`):** um dado raw corrompido nunca será resolvido, pois não é possível capturá-lo novamente, então o processamento precisa seguir adiante.
- **O processamento ao vivo nunca espera por uma correção:** com intervalo de 1 minuto, não é viável corrigir um problema a tempo. O que puder ser recuperado é reprocessado depois por backfill.
- Esse raciocínio vale para o dado raw: um problema em uma camada seguinte pode ter solução, corrigindo o código do pipeline que produziu o dado e reprocessando.

### Backfill

Os detalhes de processamento abaixo foram definidos sobre o `transformlivedata`.

- Uma **task ECS manual** que recebe o período como parâmetros, por sobrescrita do comando.
- Ela obtém a lista de arquivos no S3 e os processa fora das filas ao vivo, sem publicar mensagens. Motivo: publicar colocaria dados antigos nas filas ao vivo, atrasando os dados atuais.
- O pipeline é um **pacote** que não depende de quem o chama. Uma única **imagem de container versionada**, enviada uma vez ao ECR, atende a Lambda do processamento ao vivo e a task de backfill. Motivo: as duas executam sempre o mesmo código, com um único build e deployment, e o rollback é aplicar a versão anterior.
- Pode ser repetido com segurança, pois reprocessar um arquivo sobrescreve a mesma saída.
- Dados com mais de cerca de 90 dias ficam em uma classe de armazenamento mais fria, e seu backfill é um processo manual que pode exigir restauração.
- O `updatelatestpositions` não precisa de backfill, pois guarda apenas o estado atual.

## Alternativas consideradas e descartadas

- **Notificações de eventos do S3 como produtor:** um evento não pode ser solicitado novamente; se não chegar à fila, nada registra que há um arquivo aguardando.
- **Evento entregue diretamente ao consumidor:** o processamento se perde se o consumidor falhar.
- **Fila standard:** não mantém a ordem de processamento.
- **Retentar para sempre:** um arquivo que nunca poderá ser processado ficaria em loop sem ser resolvido.
- **Step Functions para os pipelines contínuos:** viável, mas com mais lock-in e mais trabalho.
- **MWAA, provisionado ou serverless:** não se encaixa no intervalo de 1 minuto. Executar o Airflow em intervalos de 1 ou mesmo 2 minutos não é uma boa prática, pois ele é feito para agendamento em lote. Pesam também o custo (cerca de US$ 350 e US$ 240 por mês, respectivamente, estimados) e o atraso de agendamento do Airflow.
- **Airflow auto-gerenciado no ECS:** executar o Airflow em containers só faz sentido no EKS, que não faz parte da proposta atual.
- **Kinesis:** um stream só pode ser retrocedido a um ponto de partida, dentro de sua retenção, e o backfill precisa poder usar todo o histórico.
- **Backfill pela fila ao vivo:** os dados atuais esperariam atrás dos antigos.
- **Uma implementação separada para o backfill:** duas versões do mesmo pipeline para manter.

## Consequências

**Positivo:**
- A lógica de negócio dos pipelines permanece.
- Retentativas, dead-letter queue e alarmes de idade das mensagens são gerenciados.
- O processamento ao vivo e o backfill usam o mesmo código.

**Negativo / Tradeoffs:**
- Uma mensagem com falha retém as seguintes até ter sucesso ou ir para a dead-letter queue.
- Os arquivos enviados à dead-letter queue ficam fora de ordem, e sua recuperação é manual.
- O SQS retém uma mensagem por no máximo 14 dias, inclusive na dead-letter queue. O arquivo raw permanece no S3.
- Cada consumidor precisa, em regra, terminar em menos de 60 segundos para não acumular fila. Ainda não medido.
- Mudanças de código: `mark_request_as_processed` e a conexão de banco exigida pela configuração do `transformlivedata` deixam de existir, `update_latest_positions_table` precisa sair do arquivo da DAG, todo handler precisa lançar exceção em caso de falha, o `pipeline_configurator` precisa de um carregador para a AWS, e a imagem precisa incluir os módulos compartilhados e o `awslambdaric`.

## Pontos em aberto

- Número de tentativas e o espaçamento entre elas.
- Como tratar falhas nos consumidores das camadas seguintes.
- Como o backfill reconstrói as camadas refined.
- Se o `transformlivedata` cabe em Lambda, o que depende de duração e memória ainda não medidas.
- Onde serão executados o `updatelatestpositions` e o `refinedtripfacts`, e se os detalhes de processamento valem para eles.
- Como detectar trabalho que expire em uma dead-letter queue.
