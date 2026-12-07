> **Documento em revisão/construção**

Este projeto proporciona aos seus usuários visualizações sobre as posições atuais de todos os ônibus rastreados pela SPTrans e apresenta informações sobre as viagens concluídas nas últimas horas.

Para isto, o Sptransinsights, em intervalos regulares, extrai as posições de todos os ônibus em circulação em cada momento, armazenando estes dados para gerar informações sobre as viagens de cada veículo de cada linha e, assim, proporcionar insights aos seus usuários, permitindo que identifiquem os melhores momentos para fazerem suas viagens.

Um framework completo de qualidade de dados, com validações orientadas a configuração (JSON Schema e Great Expectations), quarentena de registros inválidos, detecção ativa de desvio (drift) de linhagem no nível de coluna mapeada para eventos de alerta, e geração de relatório de qualidade com resumo e detalhes do processamento proporcionando informações de observabilidade é aplicado nos pipelines mais críticos.


Os pipelines e microserviços adotam observabilidade estruturada com logs em JSON, coleta centralizada e regras de alerta na stack Loki/Grafana/Alertmanager.

A solução adota o conceito de monorepo e é composta por alguns subprojetos. Cada um deles possui um README com informações sobre o seu papel e os requisitos para o seu funcionamento.

## Arquitetura
As principais decisões de design do projeto — tecnologias escolhidas, alternativas descartadas e tradeoffs aceitos — serão documentadas como Architecture Decision Records em `docs/adr/`. Os ADRs cobrem desde a escolha da arquitetura Medallion e do DuckDB como motor de transformação até o uso de fila durável, o framework de qualidade de dados multi-camada e o workflow de promoção de pipelines.

A plataforma adota observabilidade estruturada, gerando ganhos diretos de rastreabilidade ponta a ponta entre componentes e pipelines, redução do tempo de diagnóstico de falhas e maior confiabilidade operacional no acompanhamento contínuo da saúde dos serviços. Essa abordagem entrega rastreamento de execuções ao longo dos múltiplos pipelines por meio de instrumentação de métricas, com correlação por `correlation_id` baseado na data/hora do ingest (dado processado) e `execution_id` (execução). O resultado é auditoria ponta a ponta e monitoramento operacional consistente com visão da linhagem de dados.

[Índice de ADRs](./docs/adr/README.md)
![Diagrama da solução](./diagrama_solucao.png)

Para implementar a solução foram adotados os componentes:
- Docker e Docker Compose: utilizados para empacotar e executar os componentes da solução em containers, além de orquestrar a subida do ambiente local com serviços como Airflow, PostgreSQL, MinIO, Jupyter, extractloadlivedata, Loki, Promtail e Grafana, reduzindo o esforço de configuração manual e aumentando a reprodutibilidade do ambiente.
- [extractloadlivedata](./extractloadlivedata/README.md): microserviço que extrai os dados da API da SPTrans a cada 1 minuto, executando no Amazon ECS Fargate. Ele é dono do próprio agendamento, o que mantém o intervalo preciso. Salva os dados primeiro em um buffer persistente no Amazon EFS, depois na camada raw no Amazon S3, e envia uma solicitação de processamento ao Amazon SQS. Deployments não podem perder capturas, e apenas um extrator fica ativo por vez.
- Minio: utilizado para implementar a camada raw, para armazenamento de dados brutos extraídos da API SPTrans e dados GTFS da SPTrans, e para a camada trusted, com dados transformados e com qualidade checada. As posições brutas dos ônibus passam para o Amazon S3.
- DuckDB: utilizado nos processos de transformação para fazer queries SQL diretamente nas tabelas armazenadas em formato Parquet na camada trusted, implementada através do Minio, com excelente performance, e sem requerer a implementação de motores SQL como o Presto, assim reduzindo a complexidade da infraestrutura. Utilizado também para análise exploratória de dados com intermédio do Jupyter.
- [Jupyter](./jupyter/README.md): usado para criar notebooks com a finalidade de viabilizar a exploração de dados na camada trusted armazenada no object storage.
- PostgreSQL: utilizado para armazenar a camada refined, proporcionando consultas com baixa latência na camada de visualização.
- [Metabase](./metabase/README.md): utilizado para implementar a camada de visualização, consumindo dados diretamente da camada refined do PostgreSQL através do datasource read-only `sptrans_insights`. O dashboard SPTrans Insights é provisionado automaticamente, expondo KPIs operacionais, análises de frequência e duração de viagens e o mapa de posições ao vivo da frota.
- Loki: backend de agregação e consulta de logs estruturados, responsável por indexar streams de logs por labels e disponibilizar consultas LogQL para monitoramento operacional. [Mais informações de Observabilidade](./observability/README.md).
- Promtail: agente de coleta e envio de logs dos containers Docker para o Loki, realizando descoberta via Docker socket e etapas de parsing para logs JSON. [Mais informações de Observabilidade](./observability/README.md).
- Grafana: camada de visualização da observabilidade, com datasource Loki e dashboards provisionados para análise de execução, falhas, warnings e métricas operacionais. [Mais informações de Observabilidade](./observability/README.md).
- Amazon SQS e SNS: utilizados para orquestrar os pipelines, substituindo os Airflow Datasets e a tabela de solicitações de processamento. Cada consumidor tem sua própria fila FIFO, e o SNS é usado apenas quando uma mensagem tem mais de um consumidor. Os pipelines foram projetados para serem desacoplados do orquestrador, portanto wrappers finas leem a mensagem e invocam a lógica de negócio por injeção de dependências.
- AWS Step Functions e Amazon EventBridge Scheduler: utilizados apenas no pipeline `gtfs`. O Step Functions executa suas etapas dependentes com retentativas por etapa e histórico de execuções, e o EventBridge Scheduler o inicia diariamente.
O ambiente de desenvolvimento se encontra na pasta [dags-dev](./dags-dev/README.md)
Detalhes sobre as DAGs:
    - [DAG gtfs](./dags-dev/gtfs/README.md): processo composto de 3 etapas principais, com checagem de qualidade ao longo do fluxo, geração de um relatório consolidado por execução e publicação de uma mensagem em uma fila SQS ao final de uma execução bem sucedida para disparar a sincronização downstream para a camada refined. É iniciado diariamente pelo EventBridge Scheduler e suas etapas são executadas pelo Step Functions.   
        - extração e carga de arquivos: extrai os dados GTFS da SPTrans, valida os arquivos e salva na camada raw, gerando diagnóstico consolidado em caso de falha.
        - transformação: converte as tabelas base do GTFS para Parquet, aplica checagem de qualidade (Great Expectations quando configurado), usa staging antes da promoção para o caminho final e quarentena em caso de falha.
        - enrichment: cria a tabela `trip_details` em staging, valida sua qualidade e promove ou quarentena o artefato conforme o resultado.
    - [DAG transformlivedata](./dags-dev/transformlivedata/README.md): processo de transformação dos dados brutos de posição da camada raw em dados enriquecidos e confiáveis na camada trusted, com quarentena de registros inválidos e geração de relatório de qualidade consolidado. É disparado por sua fila SQS, alimentada pelo `extractloadlivedata`, e publica em um tópico SNS quando conclui com sucesso.
        - Objetos configuráveis principais:
        - JSON Schema para validação estrutural do dado bruto
        - suite Great Expectations para validação pós-transformação
    - [DAG orchestratetransform](./dags-dev/orchestratetransform/README.md): processo de identificação de dados de posição dos ônibus pendentes de processamento e que dispara a DAG de transformação.
    - [DAG refinedfinishedtrips](./dags-dev/refinedfinishedtrips/README.md): processo de transformação para criação das viagens finalizadas na camada refined a partir dos dados enriquecidos da camada trusted, com checagens de qualidade sobre posições, extração e persistência, além de geração de relatório consolidado.
        - Este pipeline executa como uma task stateful no Amazon ECS, para acabar com a releitura constante dos mesmos dados históricos. É disparado por sua fila SQS, inscrita no tópico SNS do `transformlivedata`, e envia uma mensagem para a fila do `refinedtripfacts` quando conclui com sucesso.
    - [DAG refinedtripfacts](./dags-dev/refinedtripfacts/README.md): processo de construção da tabela fato analítica `refined.trip_facts` a partir das viagens finalizadas produzidas pelo `refinedfinishedtrips`, derivando atributos analíticos para suporte a métricas operacionais avançadas em Metabase. Disparada por sua fila SQS, que recebe a mensagem `finished_trips_ready` do `refinedfinishedtrips`.
    - [DAG refinedsynctripdetails](./dags-dev/refinedsynctripdetails/README.md): processo de carga dos detalhes de viagens canônicos da camada trusted para a camada refined, com adaptação leve para consumo da camada de visualização, especialmente em linhas circulares. Esta DAG é iniciada assim que o `gtfs` é finalizado com sucesso, disparada por sua fila SQS.
    - [DAG updatelatestpositions](./dags-dev/updatelatestpositions/README.md): processo de transformação para criação dos dados de última posição de cada ônibus na camada refined a partir dos dados da camada trusted. É disparado por sua fila SQS, inscrita no tópico SNS do `transformlivedata`, o que maximiza o freshness da tabela `refined.latest_positions`, que passa a ser atualizada logo após a publicação bem sucedida dos dados transformados.

### Orquestração por eventos com SQS e SNS
O diagrama abaixo complementa a descrição dos pipelines mostrando como as mensagens circulam entre eles.

```mermaid
flowchart LR
    E[extractloadlivedata] --> Q1[SQS FIFO] --> T[transformlivedata]
    T --> S{{SNS FIFO: transformed_positions_ready}}
    S --> Q2[SQS FIFO] --> F[refinedfinishedtrips]
    S --> Q3[SQS FIFO] --> U[updatelatestpositions]
    F --> Q4[SQS FIFO: finished_trips_ready] --> TF[refinedtripfacts]
    ES[EventBridge Scheduler: diário] --> G[gtfs no Step Functions]
    G --> Q5[SQS FIFO: trip_details_ready] --> SY[refinedsynctripdetails]
```

- `extractloadlivedata` envia uma mensagem por arquivo raw para a fila do `transformlivedata`
- `transformlivedata` publica `transformed_positions_ready` em um tópico SNS, que alimenta as filas do `refinedfinishedtrips` e do `updatelatestpositions`
- `refinedfinishedtrips` envia `finished_trips_ready` para a fila do `refinedtripfacts`
- O EventBridge Scheduler inicia o `gtfs` diariamente, e o Step Functions executa suas etapas
- `gtfs` envia `trip_details_ready` para a fila do `refinedsynctripdetails`
- Uma mensagem permanece na fila até ser processada com sucesso. Após falhas demais, ela vai para uma dead-letter queue

### Retenção de logs
Na AWS, os logs vão para o Amazon CloudWatch Logs e são mantidos por 90 dias.

## Configuração
O arquivo `.env` na raiz do projeto contém todas as variáveis de ambiente necessárias para o funcionamento da infraestrutura (MinIO, Airflow, extractloadlivedata), conforme o template de configuração disponível em `.env.example`.
Para detalhes específicos de observabilidade e alertas, consulte [observability/README.md](./observability/README.md).

## Pré-requisitos

- Docker 28.3.2 ou superior
- Docker Compose v2.39.1 ou superior

## Para executar o Sptransinsights
O caminho recomendado para iniciar a plataforma sem falhas prematuras de serviços dependentes de banco é:

```bash
cd automation
./platform_bootstrap_and_start.sh
```

Esse script:
- sobe primeiro `airflow_postgres`, `postgres` e `minio`
- executa o bootstrap do MinIO
- executa o bootstrap dos artefatos obrigatórios de banco
- sobe a camada de aplicação do Airflow e executa seu bootstrap
- executa o bootstrap da stack de observabilidade
- sobe o restante da plataforma somente após a conclusão do bootstrap
- executa o bootstrap do Metabase (admin, datasource e timezone) e o provisionamento automático do dashboard SPTrans Insights

Caso deseje subir a plataforma manualmente, o comando base continua sendo:

```bash
docker compose up -d
```

Caso deseje iniciar serviços específicos:
```shell
docker compose up -d minio
docker compose up -d postgres
docker compose up -d airflow_postgres airflow_webserver airflow_scheduler
docker compose up -d extractloadlivedata
docker compose up -d jupyter
docker compose up -d metabase
docker compose up -d loki promtail grafana alertmanager
```

Porém será necessário seguir as instruções abaixo, executando alguns comandos de inicialização que estão discriminados em cada subprojeto:
- [Airflow](./airflow/README.md)
- [gtfs](./dags-dev/gtfs/README.md)
- [transformlivedata](./dags-dev/transformlivedata/README.md)
- [refinedfinishedtrips](./dags-dev/refinedfinishedtrips/README.md)
- [refinedtripfacts](./dags-dev/refinedtripfacts/README.md)
- [updatelatestpositions](./dags-dev/updatelatestpositions/README.md)
- [extractloadlivedata](./extractloadlivedata/README.md)

## Para monitorar os serviços ou efetuar configurações

 Minio:
 http://localhost:9001/login

 Airflow:
 http://localhost:8080/

 Jupyter:
 http://localhost:8888/

 Metabase:
 http://localhost:3001/

 Loki (readiness):
 http://localhost:3100/ready

 Promtail (readiness):
 http://localhost:9080/ready

 Grafana:
 http://localhost:3000/

 Alertmanager:
 http://localhost:9093/

## Configuração unificada de pipelines
Para padronizar a configuração entre pipelines e ambientes, o projeto utiliza o módulo `pipeline_configurator` (em `dags-dev/pipeline_configurator` e promovido para `airflow/dags/pipeline_configurator`).  
Ele fornece um único ponto de entrada para carregar configurações e conexões, com validação estruturada via schemas Pydantic específicos para cada pipeline.

Padrão de saída (contrato canônico):
- `general`: parâmetros funcionais da pipeline (ex.: buckets, tabelas, pastas, janelas de análise)
- `connections`: credenciais e endpoints (ex.: `object_storage`, `database`, `http`)
- `raw_data_json_schema`: schema de validação do formato dos dados JSON provenientes da ingestão de dados da API, quando aplicável 
- `data_expectations`: suite de expectations para checagem de qualidade do pipeline, quando aplicável 

O módulo resolve automaticamente o ambiente de execução:
- **Local/dev**: carrega arquivos JSON de configuração e `.env` locais
- **Airflow**: usa Variables e Connections do Airflow

Esse padrão reduz acoplamento entre serviços e garante consistência entre todos os pipelines.
[Mais informações sobre o pipeline configurator](./dags-dev/pipeline_configurator/README.md)


## Ciclo de Desenvolvimento e Deployment

Para garantir a estabilidade do ambiente de produção, o projeto adota um fluxo de Promotion-based Development. No caso dos pipelines, todo o código é desenvolvido e testado no diretório `dags-dev` e, após validado, é "promovido" para o diretório de produção do Airflow (`airflow/dags`).

### Promoção de Pipelines (DAGs)
Para promover uma pipeline (ex: `transformlivedata`), utilize o script de gateway que realiza automaticamente a verificação de sintaxe (Linting), SAST, type checking e testes unitários antes de sincronizar os arquivos com a produção:

```shell
# Sintaxe: python automation/promote_pipeline.py <nome_da_pipeline> --check|--prod
# --check: apenas validações | --prod: validações + sincronização com produção
python automation/promote_pipeline.py transformlivedata --check
python automation/promote_pipeline.py transformlivedata --prod
```

Este script realiza os seguintes passos:
1. Análise estática: executa o `ruff` no subdiretório da pipeline.
2. SAST: executa o `bandit` (alta severidade) no subdiretório da pipeline.
3. Type checking: executa o `mypy` no subdiretório da pipeline.
4. Testes de unidade: executa o `pytest` na pasta `tests/` da pipeline (se existir).
5. Sincronização do código: sincroniza o subdiretório da pipeline para produção.
6. Sincronização de infraestrutura compartilhada: sincroniza as pastas `infra`, `quality`, `observability` e `pipeline_configurator` para produção.

O número total de passos exibido é ajustado automaticamente com base na presença de testes.

As suítes de testes do projeto priorizam injeção explícita de dependências, uso de fakes reutilizáveis e cobertura de serviços e fluxos de orquestração, evitando `monkeypatch` como estratégia padrão.

### Deployment de Microserviços
Para atualizar e reiniciar um microserviço (ex: `extractloadlivedata`), utilize o script de deployment:

```shell
# Sintaxe: python automation/deploy_service.py <nome_do_servico> <diretorio_do_servico>
python automation/deploy_service.py extractloadlivedata extractloadlivedata
```

Este script realiza os seguintes passos:
1. Análise estática: executa o `ruff` no diretório do serviço.
2. SAST: executa o `bandit` (alta severidade) no diretório do serviço.
3. Type checking: executa o `mypy` no diretório do serviço.
4. Testes de unidade: executa o `pytest` na pasta `tests/` do serviço (se existir).
5. Build da imagem Docker via Docker Compose.
6. Reinício do container via Docker Compose.

### Scripts auxiliares
Os scripts de deployment compartilham dois módulos auxiliares em `automation/`:

| Módulo | Responsabilidade |
|---|---|
| `os_command_helper.py` | `run_command(command, error_msg)` — executa subprocessos com `shell=False` e reporta o exit code em caso de falha |
| `deploy_helpers.py` | `run_code_validations(folder, label, step_offset, total_steps)` — executa linting, SAST e testes, retornando o número de passos consumidos para alinhamento do contador de steps |

[Mais informações sobre os scripts](./automation/README.md)
