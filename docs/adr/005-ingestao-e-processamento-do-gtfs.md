# ADR-005: Pipelines de ingestão e processamento do GTFS

**Data:** 2026-12-07  
**Status:** Proposto

## Contexto

O `gtfs` é um lote diário (`1 0 * * *`) com quatro etapas dependentes e 3 retentativas por etapa: extração e carga, transformação, criação de `trip_details` e relatório de qualidade. Ao criar `trip_details`, publica o Dataset `gtfs://trip_details_ready`, que dispara o `refinedsynctripdetails` ([ADR legado 0010](../legacy/adr/0010-airflow-datasets-para-orquestracao.md)).

## Decisão

Orquestrar os dois pipelines em um único workflow do **AWS Step Functions**, iniciado diariamente pelo **Amazon EventBridge Scheduler**. O `refinedsynctripdetails` é uma etapa do workflow, executada após a criação de `trip_details`.

- **Por que um orquestrador, e não filas:** são etapas dependentes que precisam de retentativa por etapa, histórico de execuções e reinício a partir da etapa que falhou.
- **Por que Step Functions e não MWAA:** custo.
- **Por que o `refinedsynctripdetails` no mesmo workflow:** é uma dependência diária e um para um.
- **Por que Lambda:** o `gtfs` e o `refinedsynctripdetails` rodam em Lambda. Um lote diário consome computação apenas enquanto executa, e o Step Functions invoca a Lambda e recebe cada resultado diretamente.
- **Por que várias Lambdas no `gtfs`:** a expectativa é dividi-lo em mais de uma Lambda, para aproveitar o Step Functions, com retentativa, histórico e reinício por etapa.
- **Por que o Scheduler:** o Step Functions não tem agendamento próprio, e a precisão do horário de início não importa em um lote diário.

### Armazenamento

O pipeline `gtfs` salva suas tabelas em **Apache Iceberg** em vez de arquivos Parquet, e implementa **SCD Tipo 2** para manter os registros antigos.

- **Por que SCD Tipo 2:** hoje cada execução substitui os dados anteriores. Manter os registros antigos preserva o histórico, necessário para consultar viagens passadas com os dados válidos na época e para o backfill processar posições antigas com esses dados.
- **Por que Iceberg:** o SCD Tipo 2 exige atualizar registros existentes, o que o Iceberg suporta em armazenamento de objetos e arquivos Parquet simples não.

## Alternativas consideradas e descartadas

- **Uma fila SQS por etapa:** teríamos que construir a orquestração e o histórico.
- **MWAA provisionado:** cerca de US$ 350 por mês para um lote diário.
- **MWAA Serverless:** custaria pouco para um lote diário, mas exige reescrever a DAG em YAML, e suas tarefas Python, segundo fontes consultadas, não acessam endpoints externos como o download da SPTrans. Não verificado na documentação da AWS.
- **Manter arquivos Parquet substituídos a cada execução:** os registros antigos se perdem.

## Consequências

**Positivo:**
- Retentativa por etapa e histórico de execuções gerenciados.
- A dependência entre os dois pipelines fica explícita no workflow.

**Negativo / Tradeoffs:**
- A definição do workflow é específica da AWS e substitui as DAGs.
- Os dados que hoje trafegam entre as etapas por XCom passam a trafegar pela entrada e saída dos estados.
- O `transformlivedata` e o `refinedsynctripdetails`, que hoje leem a `trip_details` como um arquivo Parquet, precisam ler a tabela Iceberg e selecionar a versão válida.
- O `refinedsynctripdetails` precisará ser atualizado para refletir essa mudança: hoje ele esvazia e recarrega a tabela refined, mantendo apenas a versão atual, enquanto as viagens passadas precisam ser consultadas com os dados válidos na época. Como o histórico chega à camada refined será tratado junto com o armazenamento dessa camada.
- O catálogo Iceberg passa a ser uma dependência de execução: sem ele, o `gtfs` não consegue publicar, e o `transformlivedata` e o `refinedsynctripdetails` não conseguem ler a `trip_details`. Como o `transformlivedata` a lê em toda execução, uma indisponibilidade do catálogo interrompe o processamento das posições ao vivo.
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
| Armazenamento Iceberg, crescimento do histórico e catálogo | não incluído | Não estimado |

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
