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

## Pontos em aberto

- Os detalhes deste pipeline serão revisitados depois, incluindo o backfill e o tratamento de falhas.
