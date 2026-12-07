# ADR-003: Continuous stateless pipelines choreography and processing

**Date:** 2026-12-07  
**Status:** Proposed

## Context

Today `extractloadlivedata` records each file in the `to_be_processed.raw` table, which `orchestratetransform` polls to trigger `transformlivedata` ([legacy ADR 0002](../legacy/adr_EN/0002-extraction-microservice-with-apscheduler-EN.md)). The other continuous pipelines are chained by Airflow Datasets ([legacy ADR 0010](../legacy/adr_EN/0010-airflow-datasets-for-event-driven-orchestration-EN.md)).

The pipelines that run continuously were designed to be decoupled from Airflow: each DAG is a wrapper that calls a Python function, and only a `logical_date_string` travels between them. With ingest every 1 minute, there are 1,440 runs a day.

Today a failed `transformlivedata` file is retried forever, and the processing order holds only while runs succeed. Backfill must be able to pass all the historical data through the pipelines and rebuild every following layer, as it is needed whenever the data model or the processing changes.

**Scope:** the continuous stateless pipelines (`transformlivedata`, `updatelatestpositions` and `refinedtripfacts`). The stateful `refinedfinishedtrips` is covered by [ADR-004](./004-stateful-pipeline-refinedfinishedtrips-EN.md) and appears here only in the message flow.

## Decision

### Choreography

Replace the request table and Airflow Datasets with **Amazon SQS**, with one **FIFO** queue per consumer, and use **Amazon SNS** only where there is more than one consumer.

| From | To |
|---|---|
| `extractloadlivedata` | queue of `transformlivedata` |
| `transformlivedata` | SNS FIFO topic, which feeds the queues of `refinedfinishedtrips` and `updatelatestpositions` |
| `refinedfinishedtrips` | queue of `refinedtripfacts` |

- **Why SQS:** only the thin Airflow wrapper is replaced, by a handler that reads the message, calls the same function and publishes the same data. It is the closest match to the producer/consumer model of Datasets.
- **Why a queue rather than an event delivered directly:** if the service that gets a direct event fails, it does not do the processing when it is back. With SQS the message stays until it is processed successfully.
- **Why SNS only for fan-out:** each message in a queue is delivered to one consumer, and `transformed_positions_ready` has two. Elsewhere a topic would add resources and permissions with no benefit.
- **Why the ingest service is the producer:** it retries from disk until SQS accepts the message.

### Live processing

- The handler receives the message, calls the pipeline, publishes the next message on success and only then lets the message be deleted.
- **FIFO, with one message group per queue:** it keeps one run at a time and the creation order.
- **Limited and short retries, then a dead-letter queue (`transformlivedata`):** corrupt raw data will never be resolved, as it cannot be captured again, so processing has to move on.
- **Live processing never waits for a fix:** with a 1-minute interval it is not feasible to fix a problem in time. What can be recovered is reprocessed later by backfill.
- This reasoning applies to raw data: a problem in a following layer may have a solution, by fixing the code of the pipeline that produced the data and reprocessing.

### Backfill

The processing details below were worked out on `transformlivedata`.

- A **manual ECS task** that receives the period as parameters, through a command override.
- It takes the list of files from S3 and processes them outside the live queues, without publishing messages. Reason: publishing would put old data into the live queues, delaying current data.
- The pipeline is a **package** that does not depend on who calls it. A single **versioned container image**, pushed once to ECR, serves both the live Lambda and the backfill task. Reason: both always run the same code, with a single build and deployment, and rollback is applying the previous version.
- It can be repeated safely, as reprocessing a file overwrites the same output.
- Data older than about 90 days is in a colder storage class, and its backfill is a manual process that may require a restore.
- `updatelatestpositions` needs no backfill, as it holds only the current state.

## Alternatives considered and discarded

- **S3 event notifications as the producer:** an event cannot be requested again; if it never reaches the queue, nothing records that a file is waiting.
- **An event delivered directly to the consumer:** the processing is lost if the consumer fails.
- **Standard queue:** does not keep the processing order.
- **Retrying forever:** a file that can never be processed would loop without being resolved.
- **Step Functions for the continuous pipelines:** workable, but with more lock-in and more work.
- **MWAA, provisioned or serverless:** does not fit the 1-minute interval. Running Airflow at 1 or even 2-minute intervals is not good practice, as it is made for batch scheduling. Also against it are cost (about US$ 350 and US$ 240 a month respectively, estimated) and Airflow scheduling delay.
- **Self-run Airflow on ECS:** running Airflow in containers only makes sense on EKS, which is not part of the current proposal.
- **Kinesis:** a stream can only be rewound to a starting point, within its retention, and backfill must be able to use all the history.
- **Backfill through the live queue:** current data would wait behind the old data.
- **A separate implementation for backfill:** two versions of the same pipeline to keep.

## Consequences

**Positive:**
- The business logic of the pipelines stays.
- Retries, dead-letter queue and message-age alarms are managed.
- Live processing and backfill use the same code.

**Negative / Tradeoffs:**
- A failing message holds back the ones behind it until it succeeds or moves to the dead-letter queue.
- Files moved to the dead-letter queue fall out of order, and their recovery is manual.
- SQS keeps a message for at most 14 days, including in the dead-letter queue. The raw file remains in S3.
- Each consumer must usually finish in under 60 seconds so the queue does not build up. Not yet measured.
- Code changes: `mark_request_as_processed` and the database connection required by the `transformlivedata` configuration go away, `update_latest_positions_table` has to move out of the DAG file, every handler must raise on failure, `pipeline_configurator` needs an AWS loader, and the image must include the shared modules and `awslambdaric`.

## Open points

- Number of attempts and their spacing.
- How to handle failures in the consumers of the following layers.
- How backfill rebuilds the refined layers.
- Whether `transformlivedata` fits in Lambda, which depends on duration and memory not yet measured.
- Where `updatelatestpositions` and `refinedtripfacts` run, and whether the processing details apply to them.
- How to detect work that expires in a dead-letter queue.
