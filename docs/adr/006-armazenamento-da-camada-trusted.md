# ADR-006: Armazenamento da camada trusted

**Data:** 2026-12-07  
**Status:** Proposto

## Contexto

Hoje a camada trusted é formada por arquivos Parquet. As posições são gravadas pelo `transformlivedata`, particionadas por ano, mês, dia e hora; com a ingestão a cada 1 minuto, são pelo menos 1.440 arquivos pequenos por dia. As consultas por tempo combinam com esse layout, mas a busca de viagens é melhor por veículo. As tabelas GTFS passam para Apache Iceberg com SCD Tipo 2 ([ADR-005](./005-ingestao-e-processamento-do-gtfs.md)).

## Decisão

- Manter a camada trusted, tabelas GTFS e posições, em tabelas **Apache Iceberg** no Amazon S3.
- Usar o **AWS Glue Data Catalog** como catálogo Iceberg.
- Usar o **DuckDB** para ler e gravar as tabelas.
- Particionar as posições **por dia** e ordená-las **por veículo** na compactação.
- Compactar com **um job diário próprio em DuckDB**.

Motivos:

- **Por que Iceberg:** os arquivos pequenos precisam ser resolvidos em qualquer formato. O Iceberg os compacta em um passo atômico, substitui um período de forma atômica no backfill, permite que os leitores filtrem por tempo ou veículo sem conhecer o layout dos arquivos e que o layout mude depois. Também dá à camada um único formato.
- **Por que partições por dia ordenadas por veículo:** consultas por tempo e por veículo se beneficiam, sem particionar por veículo.
- **Por que o Glue Data Catalog:** um catálogo gerenciado, ao qual o DuckDB se conecta.
- **Por que DuckDB:** já é o motor dos pipelines.
- **Por que compactação própria:** custo.

## Alternativas consideradas e descartadas

- **Arquivos Parquet para as posições, com compactação própria:** uma consulta poderia ver duplicatas durante a compactação, o reprocessamento ficaria restrito a períodos inteiros e os leitores dependem do layout das pastas.
- **Particionar por veículo:** com milhares de veículos, multiplicaria os arquivos pequenos.
- **Otimizador gerenciado do Glue Data Catalog:** ordena, mas custa mais (cerca de US$ 6 a US$ 32 por mês, estimados).
- **`OPTIMIZE` do Athena:** segundo fontes de terceiros, junta arquivos mas não ordena.
- **S3 Tables:** não foi encontrado preço publicado para a compactação ordenada.
- **Job Spark próprio:** acrescenta outro motor para executar e manter.

## Consequências

**Positivo:**
- Um único formato de tabela na camada trusted.
- A compactação e a substituição de períodos não expõem duplicatas.

**Negativo / Tradeoffs:**
- O DuckDB precisa ser atualizado da versão 1.5.2 para a 2.0.
- Um job a mais para agendar e monitorar.
- Reprocessar uma captura deixa de sobrescrever um arquivo: é preciso substituir as linhas daquela captura para continuar idempotente.
- A gravação no `transformlivedata` e todas as leituras de posições precisam mudar, incluindo o `updatelatestpositions`, que hoje procura o arquivo mais recente.
- Custo estimado em `us-east-1`: cerca de US$ 1,21 por mês para compactação e requisições S3, sem o armazenamento (cálculos abaixo).

### Requisitos para a estimativa

Os valores abaixo são uma estimativa. Estes são os dados que ela exige, a serem obtidos para que possa ser revisada:

| Dado necessário | Valor assumido | Origem |
|---|---|---|
| Duração da compactação diária | 10 minutos | Assumido; não medido |
| Tamanho da task de compactação | 1 vCPU e 4 GB | Assumido; não medido |
| Arquivos gravados por commit | 4 | Assumido |
| Commits por mês | 44.640 | Um por minuto |
| Requisições ao catálogo por leitura e por gravação | 1 e 2 | Assumido; não verificado |
| Tamanho de um dia de posições | não incluído | Não medido |
| Retenção dos dados e das versões antigas das tabelas | não incluído | Não definido |

### Cálculo do custo da compactação

Premissa: uma task ECS Fargate por dia, 1 vCPU e 4 GB, por 10 minutos, em um mês de 31 dias.

- 31 x 10 min = 5,17 h x (US$ 0,04048 + 4 x US$ 0,004445)
- **Total: US$ 0,30 por mês**

Em Lambda, com 4 GB por 10 minutos, seriam cerca de US$ 1,24.

### Cálculo do custo das requisições S3

- PUT: 44.640 commits x 4 arquivos x US$ 0,005 por 1.000 = US$ 0,89
- GET na compactação: 44.640 x US$ 0,0004 por 1.000 = US$ 0,02
- **Total: US$ 0,91 por mês**

Com arquivos Parquet, as gravações seriam cerca de US$ 0,22.

### Cálculo do custo do catálogo

Premissas: uma requisição ao catálogo por leitura e duas por gravação. O primeiro milhão de objetos e o primeiro milhão de requisições por mês são gratuitos; acima disso, US$ 1,00 a cada 100.000 objetos e US$ 1,00 por milhão de requisições.

- `transformlivedata`, lendo a `trip_details` e gravando as posições: 3 x 44.640 = 133.920 requisições
- `updatelatestpositions` e `refinedfinishedtrips`, lendo as posições: 2 x 44.640 = 89.280 requisições
- Objetos: poucas tabelas
- **Total: 223.200 requisições por mês, dentro da franquia gratuita: US$ 0,00**

### Cálculo do custo total

| Item | Custo mensal (US$) |
|---|---|
| Compactação | 0,30 |
| Requisições S3 | 0,91 |
| Glue Data Catalog | 0,00 |
| **Total** | **1,21** |

O armazenamento e as leituras feitas pelos pipelines não estão incluídos. Preços a confirmar nas páginas oficiais da AWS.

## Pontos em aberto

- Condição para a ordenação: confirmar que o DuckDB 2.0 consegue definir uma ordem de classificação, gravar na tabela ordenada a cada minuto e manter a ordem na compactação. Na versão 1.5.5 não conseguia; um mantenedor afirma que foi corrigido na 2.0, sem documentação encontrada.
- Se o DuckDB consegue limpar as versões antigas das tabelas e os arquivos órfãos.
- Onde o job de compactação será executado (ECS ou Lambda).
- Retenção da camada trusted.
- Armazenamento dos dados em quarentena.
