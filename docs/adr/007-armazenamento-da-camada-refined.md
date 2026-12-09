# ADR-007: Armazenamento da camada refined

**Data:** 2026-12-08  
**Status:** Proposto

## Contexto

Hoje a camada refined é um banco PostgreSQL 16 lido pelos dashboards. Ele é gravado continuamente: a `latest_positions`, com cerca de 11.000 veículos, é esvaziada e recarregada a cada captura, e as viagens finalizadas são acrescentadas ao longo do dia. Os pipelines e as consultas dos dashboards são escritos para PostgreSQL.

A `trip_facts` é particionada por dia e mantém 90 dias: as partições mais antigas são removidas, e esse histórico se perde.

Manter os dados com mais de 90 dias é um novo recurso importante, a ser implementado após a migração, para permitir a análise de tendências de longo prazo. Ele não existe em produção hoje, mas a nova arquitetura proposta o suportará como um requisito.

## Decisão

### PostgreSQL para a camada refined

Manter o **PostgreSQL** como banco da camada refined.

- **Por quê:** baixa latência para os dashboards e para as gravações a cada minuto.
- **Por quê:** compatibilidade com o que existe hoje (tabelas, particionamento, código dos pipelines e SQL), o que reduz o atrito da migração.

### Objetivo de recuperação

A camada refined tem um objetivo de tempo de recuperação (RTO) de **30 minutos**, que é um requisito. Nenhum objetivo de ponto de recuperação (RPO) foi definido.

Os dashboards leem diretamente do banco, então, enquanto ele está indisponível, não há dashboards: o RTO é o maior tempo aceito sem eles. Durante uma indisponibilidade, os pipelines que gravam no banco falham a cada execução, incluindo o `refinedfinishedtrips`. O [ADR-003](./003-coreografia-e-processamento-dos-pipelines-continuos-stateless.md) define como os pipelines stateless são retentados, e o [ADR-004](./004-pipeline-stateful-refinedfinishedtrips.md) definirá isso para o `refinedfinishedtrips`.

As opções são avaliadas frente a duas falhas: uma **instância com falha**, o caso comum, e a **perda do volume de armazenamento**, que é rara, pois a AWS documenta uma taxa anual de falha de no máximo 0,2% para volumes gp3. Falhas de zona não são um critério. A AWS informa tempos de recuperação típicos, não garantias.

### Amazon Aurora PostgreSQL

Usar o **Amazon Aurora PostgreSQL**, provisionado, começando com `db.t4g.medium`. É a menor classe e não um dimensionamento: não foi medido se 4 GB bastam.

- **Por que Aurora:** ele cumpre o RTO. Uma instância que falha é recuperada na mesma zona, tipicamente em menos de 10 minutos, sem perda de dados. O volume do cluster mantém cópias dos dados em três zonas, independentemente do número de instâncias, então a perda de um volume de armazenamento não exige restauração, seja qual for o tamanho do banco.
- **Por que não RDS single-AZ:** a perda do volume de armazenamento exige uma recuperação para um ponto no tempo em uma nova instância, que a AWS descreve como levando de minutos a horas conforme o tamanho do banco. O histórico faz o banco crescer, e o tempo de restauração cresce junto. Uma instância com falha é recuperada tipicamente em menos de 30 minutos, o que não deixa margem no RTO.
- **Por que não RDS Multi-AZ:** um standby assume tipicamente em 60 a 120 segundos, segundo a AWS, mas custa cerca do dobro do single-AZ, para a instância e para o armazenamento. Na estimativa, custa mais que o Aurora em todos os tamanhos de banco.
- **Por que provisionado:** o banco está ocupado o tempo todo.
- **Armazenamento redundante:** é um benefício, não um requisito do projeto: não é preciso uma segunda instância para manter os dados seguros contra falhas de armazenamento.

#### Cobranças de I/O do Aurora

Diferentemente do RDS, o Aurora na configuração Standard cobra requisições de I/O à parte do armazenamento, o que aumenta o custo, especialmente com a alta taxa de gravação. O Aurora I/O-Optimized não cobra I/O, com preço maior da instância e do armazenamento.

Começar com **Standard**, medir o I/O e mudar para **I/O-Optimized** se passar de cerca de 94 milhões de requisições por mês, ponto em que os dois custam o mesmo.

### O histórico permanece no banco

Os dados com mais de 90 dias permanecem no banco: as partições da `trip_facts` são mantidas além dos 90 dias e não removidas. Motivo: o volume. O histórico é estimado em cerca de 0,55 GB por ano (premissa); seu tamanho no banco, com os 6 índices da `trip_facts`, não foi medido.

Mover o histórico para tabelas **Apache Iceberg** no S3 reduziria o preço do armazenamento, mas acrescenta um processo de arquivamento, um endpoint do Glue e consultas históricas. Apenas pelo preço do armazenamento, ele se paga a partir de cerca de **107 GB** de histórico arquivado com o Aurora Standard (cerca de 41 GB com I/O-Optimized), muito acima do tamanho estimado, então fica adiado. Se o histórico se aproximar desse tamanho, o processo de arquivamento pode ser acrescentado: o Aurora PostgreSQL consulta diretamente tabelas Iceberg do AWS Glue Data Catalog, como tabelas estrangeiras somente de leitura (disponível a partir do Aurora PostgreSQL 17.11 e 18.6), então o motor e o SQL não mudam.

## Alternativas consideradas e descartadas

- **RDS single-AZ:** o mais barato, mas não se pode contar com ele para cumprir o RTO, pois o tempo de restauração após a perda do volume de armazenamento cresce com o histórico.
- **RDS Multi-AZ:** cumpre o RTO, mas custa cerca do dobro do single-AZ e mais que o Aurora em todos os tamanhos da estimativa.
- **Aurora com o histórico em Iceberg desde o início:** o volume ainda não justifica o processo de arquivamento, o endpoint do Glue e as consultas históricas. É um possível passo posterior.
- **RDS com Iceberg consultado por um motor externo, como Athena ou DuckDB:** além do processo de arquivamento, esse motor precisa consultar o Iceberg e também consultar o RDS, para juntar o histórico com os dados recentes e com a `dim_time` e a `trip_details`, e os dashboards precisam ser escritos para ele, ou para duas fontes. É um segundo componente de consulta para construir, executar e proteger, duplicando trabalho.
- **Aurora Serverless v2:** o banco está ocupado o tempo todo, então pagaria por uma elasticidade que não usa.
- **Redshift Serverless e Snowflake:** praticamente sempre ligados com gravações a cada minuto, a um custo muito maior.
- **ClickHouse Cloud:** cerca de US$ 160 a US$ 190 por mês, e a recarga e o tratamento de duplicatas teriam que ser redesenhados.
- **Iceberg para toda a camada refined:** não oferece a latência necessária nem se adequa à reescrita constante das tabelas ao vivo.

## Consequências

**Positivo:**
- O RTO de 30 minutos é cumprido sem uma segunda instância.
- A perda de um volume de armazenamento não exige restauração.
- O histórico fica no mesmo motor e no mesmo SQL dos dados recentes, sem um processo de arquivamento para construir.
- Código e SQL atuais mantidos em grande parte.

**Negativo / Tradeoffs:**
- O Aurora custa mais que o RDS single-AZ: cerca de US$ 14,58 a mais por mês com Standard, com 20 GB.
- O Aurora Standard cobra I/O, que ainda não foi medido.
- O banco cresce com o histórico, e com ele o custo de armazenamento, que é de US$ 0,10 por GB-mês no Aurora Standard.
- Quando o histórico for movido para Iceberg mais adiante, será preciso construir um processo de arquivamento, e os dados precisarão ser gravados e validados **antes** de as partições serem removidas. Um painel que lê o histórico não deverá ter então atualização automática, pois cada execução custa requisições S3 e CPU.

### Requisitos para a estimativa

Os valores abaixo são uma estimativa. Estes são os dados que ela exige, a serem obtidos para que possa ser revisada:

| Dado necessário | Valor assumido | Origem |
|---|---|---|
| Instância | `db.t4g.medium`, 1 instância, uma zona | A confirmar |
| Requisições de I/O de gravação por minuto | 1.000 | Assumido; não medido |
| Requisições de I/O de leitura | não incluídas | Assumidas como atendidas pela memória; não medidas |
| Tamanhos de banco comparados | 20, 100 e 250 GB | Cenários; o tamanho real não foi medido |
| Preço do armazenamento por GB-mês (US$) | 0,115 no RDS, 0,23 no RDS Multi-AZ, 0,10 no Aurora Standard, 0,225 no Aurora I/O-Optimized, 0,023 no S3 | A confirmar nas páginas oficiais da AWS; Multi-AZ assumido como o dobro do single-AZ |
| Preço da instância RDS Multi-AZ por hora (US$) | 0,130 | Assumido como o dobro do preço single-AZ; a confirmar |
| Tamanho do histórico | cerca de 0,55 GB por ano | 25.000 viagens por dia e 60 bytes por linha, assumidos |
| Consultas históricas por dia, se movido para Iceberg | 20, cada uma sobre um ano de histórico | Assumido |
| Requisições S3 por consulta histórica | 2.000 | Assumido: um arquivo por dia, poucas leituras em cada; não medido |
| CPU por consulta histórica | 10 s em 2 vCPUs, toda cobrada como crédito extra | Assumido; não medido |
| Backups | não incluídos | Não estimados |

### Cálculo do custo

Mês de 744 horas. Os preços das instâncias Aurora são da página de preços da AWS para `us-east-1`; os demais preços estão a confirmar nas páginas oficiais da AWS. Banco de 20 GB.

| Item | RDS single-AZ | RDS Multi-AZ | Aurora Standard | Aurora I/O-Optimized |
|---|---|---|---|---|
| Instância por hora (US$) | 0,065 | 0,130 | 0,073 | 0,095 |
| Instância | 48,36 | 96,72 | 54,31 | 70,68 |
| Armazenamento | 2,30 | 4,60 | 2,00 | 4,50 |
| Requisições de I/O | 0,00 | 0,00 | 8,93 | 0,00 |
| **Total (US$ por mês)** | **50,66** | **101,32** | **65,24** | **75,18** |

- I/O: 1.000 x 44.640 minutos = 44,64 milhões de requisições x US$ 0,20 por milhão = US$ 8,93

#### Custo por tamanho do banco

| Tamanho do banco | RDS single-AZ | RDS Multi-AZ | Aurora Standard | Aurora I/O-Optimized |
|---|---|---|---|---|
| 20 GB | 50,66 | 101,32 | 65,24 | 75,18 |
| 100 GB | 59,86 | 119,72 | 73,24 | 93,18 |
| 250 GB | 77,11 | 154,22 | 88,24 | 126,93 |

#### Sensibilidade à taxa de gravação

| I/O de gravação por minuto | I/O no Standard (US$ por mês) | Configuração mais barata |
|---|---|---|
| 1.000 | 8,93 | Standard |
| cerca de 2.100 | cerca de 18,87 | Iguais |
| 5.000 | 44,64 | I/O-Optimized |

#### Ponto de equilíbrio de mover o histórico para Iceberg

Se o histórico for movido para Iceberg, o Aurora já é a base, então o custo fixo extra é apenas o endpoint de interface do Glue, necessário a partir de uma sub-rede privada (744 h x US$ 0,01 = US$ 7,44 por mês, em uma zona), e as consultas históricas (20 por dia: US$ 0,50 de requisições S3 a US$ 0,0004 por 1.000 e US$ 0,31 de CPU extra a US$ 0,09 por vCPU-hora, US$ 0,81 no total): cerca de **US$ 8,25 por mês**. As requisições ao Glue Data Catalog ficam dentro da franquia gratuita. A economia é o preço do armazenamento por GB: US$ 0,10 no Aurora Standard, US$ 0,225 no I/O-Optimized, contra US$ 0,023 no S3.

| Tamanho do histórico arquivado | Armazenamento economizado no Aurora Standard (US$ por mês) | Iceberg menos permanecer no banco (US$ por mês) |
|---|---|---|
| 10 GB | 0,77 | +7,48 |
| 50 GB | 3,85 | +4,40 |
| 100 GB | 7,70 | +0,55 |
| 250 GB | 19,25 | -11,00 |
| 500 GB | 38,50 | -30,25 |

Ponto de equilíbrio: 8,25 / 0,077 = cerca de 107 GB com Standard, e 8,25 / 0,202 = cerca de 41 GB com I/O-Optimized. O tamanho no Iceberg deve ser menor que no banco, onde a `trip_facts` tem 6 índices, o que reduziria o ponto de equilíbrio; a proporção não foi medida. O esforço para construir o processo de arquivamento não está incluído.

## Pontos em aberto

- Tamanho da `trip_facts` por dia, com seus índices, e seu crescimento, para saber quando o ponto de equilíbrio do Iceberg estiver próximo.
- Medir o I/O de gravação, para escolher entre o Aurora Standard e o I/O-Optimized.
- Confirmar os preços ainda não confirmados: RDS, RDS Multi-AZ, armazenamento e S3.
- Reconstruções de períodos com mais de 90 dias: os dados raw que elas leem podem estar em uma classe de armazenamento S3 mais fria e precisar de restauração antes, o que depende da classe escolhida no ADR-002.
- Se uma segunda instância Aurora é desejada, para uma recuperação mais rápida após a falha de uma instância.

## Referências

- [Confiabilidade do armazenamento do Aurora (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)
- [Alta disponibilidade do Aurora (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)
- [Failover de uma instância Multi-AZ (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)
- [Amazon RDS Under the Hood: Single-AZ instance recovery (AWS Database Blog)](https://aws.amazon.com/blogs/database/amazon-rds-under-the-hood-single-az-instance-recovery/)
- [Volumes SSD de uso geral do Amazon EBS (AWS)](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)
- [Preços do Amazon Aurora (AWS)](https://aws.amazon.com/pt/rds/aurora/pricing/)
- [Preços do Amazon RDS for PostgreSQL (AWS)](https://aws.amazon.com/rds/postgresql/pricing/)
- [Consulta a dados Iceberg e Parquet no Aurora PostgreSQL (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/query-iceberg-and-parquet-data.html)
