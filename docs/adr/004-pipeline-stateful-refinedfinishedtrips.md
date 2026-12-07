# ADR-004: Pipeline stateful `refinedfinishedtrips` no ECS com SQS na entrada e na saída

**Data:** 2026-12-07  
**Status:** Proposto

## Contexto

Hoje cada execução do `refinedfinishedtrips` lê novamente as posições das últimas horas, então os mesmos dados históricos são relidos constantemente. Ele é disparado por um Airflow Dataset e publica outro quando conclui.

## Decisão

Executar o `refinedfinishedtrips` como uma **task stateful no Amazon ECS**, com **SQS na entrada e na saída**: ele lê sua própria fila, alimentada pelo tópico SNS do `transformlivedata`, e envia uma mensagem para a fila do `refinedtripfacts` ([ADR-003](./003-coreografia-e-processamento-dos-pipelines-continuos-stateless.md)).

Ao iniciar, faz o que faz hoje. Depois disso, trata os dados novos de forma incremental.

- **Por que stateful:** para acabar com a releitura constante dos mesmos dados históricos.
- **Por que essa inicialização:** ela monta o estado a partir do qual o processamento incremental começa.
- **Por que SQS:** a mesma forma de conectar pipelines usada nos demais contínuos.

## Alternativas consideradas e descartadas

- **Manter um pipeline stateless:** os mesmos dados históricos continuariam sendo relidos.

## Consequências

**Positivo:**
- A releitura constante dos dados históricos acaba.

**Negativo / Tradeoffs:**
- É tratado como uma reescrita completa do pipeline, embora possa acabar sendo parcial.
- Custo estimado em `us-east-1`: cerca de US$ 48,02 por mês, dos quais US$ 43,35 são a task sempre ligada (cálculos abaixo).

### Cálculo do custo da task ECS Fargate

Premissas: uma task Linux x86 com 1 vCPU e 4 GB, ligada 24 horas por dia em um mês de 31 dias (744 horas).

Base para a memória: ao iniciar, a task faz o que o pipeline faz hoje, carregando a janela inteira. Um teste com 1 milhão de registros sintéticos usou cerca de 1,15 GB além dos 0,1 GB das bibliotecas. Os logs locais mostram até 1,26 milhão de registros por execução com intervalo de 2 minutos; com 1 minuto, são esperados cerca de 2,5 milhões, perto de 3 GB.

Por que 4 GB: deixa cerca de 1 GB de folga sobre esses 3 GB, para janelas mais movimentadas e para a própria extração de viagens, que não foi medida. Com 3 GB a economia seria de cerca de US$ 3,30 por mês, com o risco de a task ser encerrada durante a inicialização. A maior parte da memória vem da conversão atual da tabela inteira em uma lista de dicionários (no teste, a tabela sozinha usou cerca de 0,2 GB por milhão de registros, e a conversão cerca de 0,95 GB), portanto a reescrita pode permitir uma task menor. A confirmar com uma medição em dados reais.

- vCPU: 1 x 744 h x US$ 0,04048 = US$ 30,12
- Memória: 4 GB x 744 h x US$ 0,004445 = US$ 13,23
- **Total: US$ 43,35 por mês**

O processamento incremental ainda não existe, portanto seu uso de CPU e memória não foi medido. Com 0,5 vCPU e os mesmos 4 GB, o custo seria de US$ 28,29. Preços do Fargate obtidos de fontes de terceiros, a confirmar na página oficial da AWS.

### Cálculo do custo do IPv4 público

Premissa: a task usa IP público, como o serviço de ingestão. A rede deste pipeline ainda não foi decidida; um VPC endpoint para o SQS custaria cerca de US$ 15 por mês no lugar.

- 1 endereço x 744 h x US$ 0,005 = **US$ 3,72 por mês**

### Cálculo do custo das mensagens SQS

Premissas: filas FIFO, uma mensagem de entrada e uma de saída por minuto, menores que 64 KB, sem lotes e sem retentativas, um long poll de 20 s, US$ 0,50 por milhão de requisições.

- Recebimento e exclusão da entrada: 2 x 44.640 = 89.280 requisições
- Consultas à fila vazia (pior caso): 3 x 44.640 = 133.920 requisições
- Envio para a fila do `refinedtripfacts`: 44.640 requisições
- **Total: 267.840 requisições = US$ 0,13 por mês**

A entrega do SNS para a fila de entrada não está incluída. Preços obtidos de fontes de terceiros.

### Cálculo do custo do S3

Premissas: um novo arquivo trusted por minuto, lido com cerca de 3 requisições GET, e um relatório de qualidade gravado por execução.

- GET: 133.920 x US$ 0,0004 por 1.000 = US$ 0,05
- PUT dos relatórios: 44.640 x US$ 0,005 por 1.000 = US$ 0,22
- **Total: US$ 0,28 por mês**

O armazenamento da camada trusted pertence ao `transformlivedata`; o armazenamento dos relatórios e as leituras da inicialização não estão incluídos. Preços obtidos de fontes de terceiros.

### Cálculo do custo do CloudWatch Logs

Premissas: classe Standard, retenção de 90 dias, e 19.564 bytes em 43 linhas por execução, mediana de 24 execuções completas nos logs locais. Cada evento soma 26 bytes de overhead na cobrança.

- Logs: 44.640 execuções x 19.564 bytes = 0,87 GB
- Overhead: 44.640 x 43 x 26 bytes = 0,05 GB
- Ingestão: 0,92 GB x US$ 0,50 = US$ 0,46
- Armazenamento: 3 meses x 0,92 GB x US$ 0,03 = US$ 0,08
- **Total: US$ 0,54 por mês**

A reescrita pode mudar o volume de logs por execução. Preços obtidos de fontes de terceiros.

### Cálculo do custo total

| Item | Custo mensal (US$) |
|---|---|
| Task ECS Fargate | 43,35 |
| IPv4 público | 3,72 |
| Mensagens SQS | 0,13 |
| S3 | 0,28 |
| CloudWatch Logs | 0,54 |
| **Total** | **48,02** |

O banco de dados não está incluído, pois é compartilhado e ainda não foi decidido.

## Pontos em aberto

- Os detalhes deste pipeline serão revisitados depois, incluindo o backfill e o tratamento de falhas.
