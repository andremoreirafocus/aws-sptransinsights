# ADR-005: Pipelines de ingestão e processamento do GTFS

**Data:** 2026-12-07  
**Status:** Proposto

## Contexto

O `gtfs` é um lote diário (`1 0 * * *`) com quatro etapas dependentes e 3 retentativas por etapa: extração e carga, transformação, criação de `trip_details` e relatório de qualidade. Ao criar `trip_details`, publica o Dataset `gtfs://trip_details_ready`, que dispara o `refinedsynctripdetails` ([ADR legado 0010](../legacy/adr/0010-airflow-datasets-para-orquestracao.md)).

O pipeline grava duas camadas. A **camada raw** guarda os arquivos originais como estão. A **camada trusted** tem cada tabela raw limpa e processada, e a `trip_details`, que o pipeline cria a partir delas.

Hoje cada execução diária substitui a anterior em todas as camadas: os arquivos raw e as tabelas trusted são gravados em caminhos fixos, e a `trip_details` da camada refined é esvaziada e recarregada, então nenhuma versão anterior sobrevive. Duas necessidades decorrem disso:
- As viagens passadas e o backfill de posições antigas precisam da `trip_details` que era válida na época.
- Uma linha de ônibus precisa continuar disponível para enriquecer posições enquanto houver ônibus operando nela, mesmo depois de sair do feed. Uma posição cuja linha não está na `trip_details` não pode ser enriquecida.

Um terceiro problema é a completude do feed. As validações verificam os registros: um arquivo raw precisa de pelo menos duas linhas, e as tabelas trusted são verificadas quanto a colunas, tipos, nulos, unicidade e intervalos. Nada verifica se o conjunto de linhas está completo, nem o compara com o dia anterior. Um feed válido mas incompleto substitui tudo, e as linhas que ele não tem somem do enriquecimento de imediato.

## Decisão

Orquestrar os dois pipelines em um único workflow do **AWS Step Functions**, iniciado diariamente pelo **Amazon EventBridge Scheduler**. O `refinedsynctripdetails` é uma etapa do workflow, executada após a criação de `trip_details`.

- **Por que um orquestrador, e não filas:** são etapas dependentes que precisam de retentativa por etapa, histórico de execuções e reinício a partir da etapa que falhou.
- **Por que Step Functions e não MWAA:** custo.
- **Por que o `refinedsynctripdetails` no mesmo workflow:** é uma dependência diária e um para um.
- **Por que Lambda:** o `gtfs` e o `refinedsynctripdetails` rodam em Lambda. Um lote diário consome computação apenas enquanto executa, e o Step Functions invoca a Lambda e recebe cada resultado diretamente.
- **Por que várias Lambdas no `gtfs`:** a expectativa é dividi-lo em mais de uma Lambda, para aproveitar o Step Functions, com retentativa, histórico e reinício por etapa.
- **Por que o Scheduler:** o Step Functions não tem agendamento próprio, e a precisão do horário de início não importa em um lote diário.

### Armazenamento

O pipeline `gtfs` grava duas camadas:

- **Camada raw:** os arquivos originais, salvos como estão.
- **Camada trusted:** cada tabela raw, limpa e processada, e a `trip_details`, que o pipeline cria a partir delas.

A `trip_details` mantém seu histórico com **SCD Tipo 2**, em Parquet, e **nenhuma linha é jamais excluída**. As demais tabelas trusted são substituídas a cada execução, pois apenas alimentam a criação da `trip_details`.

- **Por que SCD Tipo 2:** hoje cada execução substitui os dados anteriores. Manter os registros antigos preserva o histórico, necessário para consultar viagens passadas com os dados válidos na época e para o backfill processar posições antigas com esses dados.
- **Por que nenhuma linha é excluída:** ainda pode haver ônibus operando em uma linha depois que ela sai do feed, e as consultas históricas precisam encontrar as linhas de viagens passadas.
- **Por que Parquet:** a `trip_details` é pequena, cerca de 50 KiB, então reescrevê-la inteira a cada execução não custa nada, e a tabela não precisa de catálogo nem de um motor de tabelas para atualizar registros.
- Um leitor do `trip_details` obtém o arquivo inteiro em uma única requisição. O S3 então garante que ele receba a tabela anterior ou a nova, também enquanto a tabela está sendo substituída, portanto nenhum formato de tabela ACID é necessário. Há um único escritor, e escritas concorrentes não são suportadas.

### Implementação recomendada

Os detalhes abaixo são uma implementação recomendada, mantida aqui por ora. As questões em aberto estão listadas nos pontos em aberto e serão tratadas durante a implementação.

#### Campos de controle

| Campo | Significado |
|---|---|
| `created_at` | Quando esta versão foi vista pela primeira vez, o horário da execução |
| `valid_until` | Quando a versão deixou de ser a atual. Vazio enquanto ela é a atual |
| `status` | `active`, `superseded` ou `retired` |

Os valores de `status`:
- `active`: a versão atual de uma linha que está no feed.
- `superseded`: substituída por uma versão mais nova com valores diferentes.
- `retired`: a linha saiu do feed, e não existe versão mais nova.

#### Como cada execução atualiza a tabela

Cada execução tem duas etapas:

1. **Construir o snapshot.** Todas as tabelas são recriadas do zero a partir dos novos arquivos, e uma nova `trip_details` é construída a partir delas, como hoje. Este é o **snapshot**: as linhas que estão no feed naquele dia. Ele é validado antes de qualquer outra coisa acontecer.
2. **Fazer o merge do snapshot na `trip_details`.** O snapshot é comparado com a tabela armazenada pelas regras abaixo, e o resultado substitui a tabela armazenada. O merge só roda depois de o snapshot passar por suas validações, então uma execução com falha deixa o histórico intacto.

O `trip_id` identifica uma linha e seu sentido. Cada registro do snapshot é comparado com a versão mais recente do mesmo `trip_id`, e um registro igual não acrescenta nada.

| Evento | Registro existente | Novo registro |
|---|---|---|
| Um `trip_id` novo | Nenhum | `status = active`, `created_at` = agora, `valid_until` vazio |
| Os valores de uma linha mudam | `status = superseded`, `valid_until` = agora | `status = active`, `created_at` = agora, `valid_until` vazio |
| Uma linha está ausente do feed | `status = retired`, `valid_until` = agora | Nenhum |
| Uma linha retired volta | `status = superseded`, `valid_until` inalterado | `status = active`, `created_at` = agora, `valid_until` vazio |

Uma linha retired que volta sempre recebe um novo registro, mesmo com valores iguais, para que a lacuna fique visível.

**Proteção quanto à completude do snapshot.** Ela responde ao problema de completude do Contexto: as validações verificam os registros, não se o conjunto de linhas está completo, e um feed com linhas faltando as retiraria. A proteção compara o número de linhas ativas da tabela armazenada com o número de linhas do snapshot. Se o snapshot tiver menos linhas que as ativas por mais que um limite, o merge não é aplicado e a situação é reportada. O limite é um ponto em aberto.

A tabela é um único objeto, reescrito inteiro a cada execução, então um leitor vê o estado anterior ou o novo, nunca uma mistura. Reexecutar com o mesmo feed não muda nada. A cada execução, no máximo um registro por `trip_id` não é `superseded`.

#### Como a tabela é lida

- **Enriquecimento ao vivo:** os registros com status `active` ou `retired`, um por `trip_id`, de modo que uma linha que saiu do feed continua enriquecendo os ônibus que operam nela.
- **Backfill e viagens passadas:** o registro válido na data, em que `created_at` não é posterior a ela e `valid_until` está vazio ou é posterior a ela. Para posições posteriores à retirada de uma linha, usa-se o registro retired.
- **Busca por intervalo:** um registro foi válido em um intervalo quando `created_at` não é posterior ao fim do intervalo e `valid_until` está vazio ou não é anterior ao início. A lacuna de uma linha que saiu e voltou não corresponde a nada.

## Alternativas consideradas e descartadas

- **Uma fila SQS por etapa:** teríamos que construir a orquestração e o histórico.
- **MWAA provisionado:** custo, para um lote diário.
- **MWAA Serverless:** custaria pouco para um lote diário, mas exige reescrever a DAG em YAML, e suas tarefas Python, segundo fontes consultadas, não acessam endpoints externos como o download da SPTrans. Não verificado na documentação da AWS.
- **Manter arquivos Parquet substituídos a cada execução:** os registros antigos se perdem.
- **Apache Iceberg para a `trip_details`:** acrescentaria um catálogo do qual todo pipeline que lê a tabela dependeria, para uma tabela de cerca de 50 KiB. O que ele ofereceria não é necessário aqui: atualização de linhas, pois a tabela é reescrita inteira; histórico, pois o SCD Type 2 o mantém nas linhas; e transações ACID, pois há um único escritor e um leitor obtém o arquivo inteiro em uma única requisição. Sua vantagem restante, a evolução de schema, contaria pouco em uma tabela que é reescrita inteira. Ele também traria manutenção de tabela, como remover snapshots antigos e executar compactações, e todo escritor e leitor teria de trabalhar por meio do Iceberg. Uma vantagem tão pequena não paga esses custos.
- **Excluir as linhas que saem do feed:** ainda pode haver ônibus operando nelas, e as consultas históricas precisam delas.

## Consequências

**Positivo:**
- Retentativa por etapa e histórico de execuções gerenciados.
- A dependência entre os dois pipelines fica explícita no workflow.
- O histórico da `trip_details` é mantido, e nenhuma linha se perde.
- Nenhum catálogo e nenhum motor de tabelas para a `trip_details`.

**Negativo / Tradeoffs:**
- A definição do workflow é específica da AWS e substitui as DAGs.
- Os dados que hoje trafegam entre as etapas por XCom passam a trafegar pela entrada e saída dos estados.
- O `transformlivedata` e o `refinedsynctripdetails`, que hoje leem a `trip_details` como um registro por linha, precisam lê-la por status, e por data no backfill.
- O `refinedsynctripdetails` precisa carregar todas as versões com seus campos de controle, pois hoje ele esvazia e recarrega a tabela refined apenas com a versão atual.
- A tabela só cresce, pois nenhuma linha é excluída. Nesse tamanho o crescimento é desprezível.
- As datas são os horários em que as mudanças foram vistas, até um dia depois de ocorrerem, pois o pipeline roda diariamente.
- Uma linha nova só aparece com a execução diária, então os ônibus que operam nela antes disso não podem ser enriquecidos.
- Custo estimado em `us-east-1`: cerca de US$ 0,35 por mês (cálculos abaixo).

### Requisitos para a estimativa

Os valores abaixo são uma estimativa. Estes são os dados que ela exige, a serem obtidos para que possa ser revisada:

| Dado necessário | Valor assumido | Origem |
|---|---|---|
| Lambdas executadas por execução | 5 | Assumido; depende da divisão do `gtfs` |
| Duração de cada Lambda | 60 s | Assumido; as execuções locais levaram de 11 a 13 s (`gtfs`, execução inteira) e 1 s (`refinedsynctripdetails`, uma única execução) |
| Memória de cada Lambda | 2 GB | Assumido; não medido |
| Retentativas por execução | nenhuma | Assumido |
| Transições de estado por execução | 6 | Assumido; depende do desenho do workflow |
| Requisições S3 por execução | até 200 | Assumido; não medido |
| Tamanho das seis tabelas processadas | 9,2 MB em CSV, 2,3 MB em Parquet; a maior, `stop_times`, tem 5,1 MB e 98.804 linhas | Logs locais, última execução |
| Tamanho do download completo e retenção dos arquivos | não incluído | Não medido |
| Volume de logs por execução | 38.000 bytes | Logs locais |
| Tamanho da `trip_details` e crescimento de seu histórico | cerca de 50 KiB, 2.627 linhas | Tamanho informado pelo responsável do projeto, que não está no repositório; as linhas vêm dos logs locais. O crescimento não foi estimado |

### Cálculo do custo de computação

Premissas: as etapas rodam em Lambda, com 5 etapas por dia (4 do `gtfs` e 1 do `refinedsynctripdetails`), 2 GB de memória e 60 segundos cada, em um mês de 31 dias.

- Consumo: 5 etapas x 60 s x 2 GB x 31 dias = 18.600 GB-segundos
- **Total: 18.600 x US$ 0,0000166667 = US$ 0,31 por mês**

Se as etapas rodassem como tasks ECS (1 vCPU, 2 GB, cerca de 2 minutos cada incluindo a inicialização), seriam cerca de US$ 0,26. A franquia gratuita não foi descontada. Preços a confirmar na página oficial da AWS.

### Cálculo do custo do Step Functions

Premissas: workflow Standard, cerca de 6 transições de estado por execução, sem retentativas, US$ 0,025 por 1.000 transições.

- 6 x 31 = 186 transições
- **Total: menos de US$ 0,01 por mês**

### Cálculo do custo do EventBridge Scheduler

- 31 invocações por mês, a US$ 1,00 por milhão: **praticamente zero**

### Cálculo do custo do S3

Premissa: até 200 requisições por execução, todas com preço de PUT (US$ 0,005 por 1.000).

- **Total: 6.200 requisições = US$ 0,03 por mês**

O armazenamento dos arquivos GTFS não está incluído, pois o tamanho não foi medido.

### Cálculo do custo do CloudWatch Logs

Premissas: cerca de 38.000 bytes por execução dos dois pipelines, a partir dos logs locais.

- 31 x 38.000 bytes = 0,001 GB: **praticamente zero**

### Cálculo do custo total

| Item | Custo mensal (US$) |
|---|---|
| Lambda | 0,31 |
| Requisições S3 | 0,03 |
| Step Functions | 0,01 |
| EventBridge Scheduler | 0,00 |
| CloudWatch Logs | 0,00 |
| **Total** | **0,35** |

O banco de dados e o armazenamento no S3 não estão incluídos.

## Pontos em aberto

Estes pontos serão tratados durante a implementação.

- Quais colunas são comparadas para decidir que uma linha mudou, e como as coordenadas são comparadas.
- O tipo e o fuso horário de `created_at` e `valid_until`.
- Com que frequência os valores de uma linha mudam.
- Se a camada raw guarda uma cópia dos arquivos por dia ou os substitui.
- Se as demais tabelas trusted precisam de histórico, pois são substituídas a cada execução.
- Quanto tempo depois de os ônibus passarem a operar em uma linha nova o feed a publica, e se o pipeline precisa rodar com mais frequência que diariamente.
- O limite da queda no número de linhas, entre as linhas ativas da tabela armazenada e o snapshot, que interrompe o merge, e como um merge interrompido é resolvido.
