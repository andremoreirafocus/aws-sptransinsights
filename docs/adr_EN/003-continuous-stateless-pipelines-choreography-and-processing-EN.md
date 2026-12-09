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

### Retries and failures

Today the retries are defined in Airflow, not in the pipelines: `orchestratetransform` triggers a failed `transformlivedata` run again, `refinedtripfacts` has 3 task retries, and `updatelatestpositions` and `refinedfinishedtrips` have none. Each DAG also allows one run at a time. In the new architecture nothing does this unless it is designed, so the policy is defined per pipeline.

The deliverable is the trip information. A `transformlivedata` run that is not processed leaves a gap in the positions that make up a trip, and the raw position exists, otherwise ingest would not have sent the message. What decides is whether the error is recoverable, not how many times it was tried.

- **`transformlivedata`, recoverable error: wait.** For example, storage or catalog unavailable, a timeout or throttling. The message returns to the queue after its visibility timeout and is tried again until it succeeds. The order is kept, and the messages behind it wait.
- **`transformlivedata`, unrecoverable error: move on.** The raw data itself is invalid and cannot be captured again. The handler sends the message to the dead-letter queue itself, not by counting receives, and the flow continues. The raw file stays in S3, so what can be recovered is reprocessed later by backfill.
- **An error that is not classified waits by default:** skipping loses positions of a trip, while waiting only delays it.
- **No automatic limit on the wait:** moving on after some time would leave gaps in trips. An alarm on the age of the oldest message shows the blockage, and a person decides whether to fix the cause or to move the message to the dead-letter queue.
- **The pipeline has to say whether a failure is recoverable**, so the handler can apply this rule.
- **`updatelatestpositions`: no retry.** It only shows the current state, so the next message fixes it. A failed run is reported and the message is deleted, with no redelivery and no dead-letter queue.
- **`refinedtripfacts`: limited retries, then the dead-letter queue.** A lost run leaves trips without facts, and it is safe to repeat, as rows that already exist are skipped. The delay between attempts, times the number of attempts, has to cover the recovery time objective of the refined database (30 minutes); otherwise a database outage sends its messages to the dead-letter queue.
- **`refinedfinishedtrips`:** the same reasoning as `updatelatestpositions` is expected, and it is covered by [ADR-004](./004-stateful-pipeline-refinedfinishedtrips-EN.md).
- A problem in a following layer may have a solution, by fixing the code of the pipeline that produced the data and reprocessing.

#### While `transformlivedata` waits

Ingest keeps working, as positions cannot be captured again, so the queue grows. The raw files are the source of truth, and the queue only holds notifications. The messages are drained one at a time: with a run of about 20 seconds (assumed, not measured) and one message arriving per minute, the queue drains 2 messages a minute, so catching up takes about half the duration of the outage.

| Duration of the outage | Messages accumulated | Time to catch up |
|---|---|---|
| 30 minutes | 30 | about 15 minutes |
| 1 hour | 60 | about 30 minutes |
| 1 day | 1,440 | about 12 hours |

### Backfill

The processing details below were worked out on `transformlivedata`.

- **One AWS Step Functions state machine for the backfill of `transformlivedata`**, started by hand from the AWS console with the **window start and end timestamps** as input. The only permission needed is to start it, and the console shows the logs and the progress of each execution.
- **The steps:** it validates the window, lists the raw files of the window in S3, and runs the same pipeline code for each file, outside the live queues, with up to **5 runs of the Lambda at the same time** (an adjustable maximum concurrency). When it finishes, it publishes an event with the window to the downstream pipelines through SQS.
- **Why Step Functions:** it is a long batch, started by hand, that benefits from the logs and the view of each execution. Each step is the normal run of the pipeline, so there is no extra processing code to maintain.
- **The same code and the same image:** the pipeline is a **package** that does not depend on who calls it. A single **versioned container image**, pushed once to ECR, serves the live handler and the backfill, with a different entry point that does not publish to the live topic. Reason: both always run the same code, with a single build and deployment, and rollback is applying the previous version.
- **Cost of this simplicity:** every file repeats the work of a run, including loading `trip_details`, so it is slower per file than a task that works through many files in a loop. This is accepted, because the loop would be more code to maintain.
- **Safe to repeat:** reprocessing a file overwrites the same output.
- Data older than about 90 days is in a colder storage class, and its backfill is a manual process that may require a restore.
- `updatelatestpositions` needs no backfill, as it holds only the current state.

#### Time to backfill

With 5 runs at the same time and about 20 seconds a run (assumed, not measured), the backfill processes about 15 files a minute:

| Window | Files | Time |
|---|---|---|
| 1 day | 1,440 | about 1.6 hours |
| 1 month | 43,200 | about 2 days |
| 1 year | 525,600 | about 24 days |

The live Lambda and the backfill share the account's Lambda concurrency, so the live pipelines need reserved concurrency, so that a backfill cannot starve them.

#### Downstream pipelines

The backfill of `transformlivedata` starts the rebuild of the following layers through SQS.

- **Separate from the live queues:** live data is never delayed, which is why the backfill never publishes to them.
- **`updatelatestpositions` is not part of it:** it empties and reloads from the snapshot it receives, so an old snapshot would overwrite the current state, and it needs no backfill.
- **The event carries the window:** the window start and end timestamps.
- **`transformlivedata` has no backfill queue:** it is the head of the chain and is started only by hand.

#### Backfill of `refinedfinishedtrips` and `refinedtripfacts`

Nothing is decided for these two pipelines. The mechanism above is initially assumed as the suggested approach for these two pipelines until a deeper analysis and review is performed.

- `refinedfinishedtrips` will be redesigned ([ADR-004](./004-stateful-pipeline-refinedfinishedtrips-EN.md)), so no statement is made here on how its backfill will work.
- `refinedtripfacts` receives a logic date as input, which is fed to a SQL query, so its backfill may work the same way, or it may be better to create one that runs for a range of dates. Today it skips the rows that already exist, which a rebuild after a change in the data model has to take into account.
- For both, this mechanism may not be the best approach, and an ECS task may be an option. It will be decided after an architectural review of these specific pipelines.

## Alternatives considered and discarded

- **S3 event notifications as the producer:** an event cannot be requested again; if it never reaches the queue, nothing records that a file is waiting.
- **An event delivered directly to the consumer:** the processing is lost if the consumer fails.
- **Standard queue:** does not keep the processing order.
- **Retrying every error forever:** a file whose data can never be processed would loop without being resolved. Only recoverable errors wait.
- **Limited retries, then moving on, for every error:** a recoverable error, such as an outage, would send positions to the dead-letter queue and leave gaps in trips.
- **Step Functions for the continuous pipelines:** workable, but with more lock-in and more work.
- **MWAA, provisioned or serverless:** does not fit the 1-minute interval. Running Airflow at 1 or even 2-minute intervals is not good practice, as it is made for batch scheduling. Also against it are cost (about US$ 350 and US$ 240 a month respectively, estimated) and Airflow scheduling delay.
- **Self-run Airflow on ECS:** running Airflow in containers only makes sense on EKS, which is not part of the current proposal.
- **Kinesis:** a stream can only be rewound to a starting point, within its retention, and backfill must be able to use all the history.
- **Backfill through the live queue:** current data would wait behind the old data, and `updatelatestpositions` would overwrite the current state with an old snapshot.
- **An SNS topic for the backfill:** each backfill message has one consumer, so a topic would add resources and permissions with no benefit.
- **Running the backfill of each pipeline by hand, in order:** no new resources, but the coordination is manual and nothing controls the flow.
- **A backfill queue for `transformlivedata`, only to start every stage in the same way:** it is the head of the chain, so the queue would be artificial.
- **One state machine for the backfill of all the pipelines:** it would couple the pipelines, which are otherwise chained only by events.
- **An ECS task for the backfill of `transformlivedata`:** it would run faster, as it would load `trip_details` once, but a bare task is harder to monitor, and one that optimizes the flow of many runs is more code to maintain.
- **A separate implementation for backfill:** two versions of the same pipeline to keep.

## Consequences

**Positive:**
- The business logic of the pipelines stays.
- Retries, dead-letter queue and message-age alarms are managed.
- Live processing and backfill use the same code.
- The backfill of `transformlivedata` can start the rebuild of the following layers through messages.
- Recoverable failures resolve themselves without losing positions.
- The pipelines that only show the current state recover without a backlog.

**Negative / Tradeoffs:**
- The backfill adds queues for the following pipelines, to be defined in their reviews.
- The backfill of `transformlivedata` has its own state machine, and shares the Lambda concurrency with the live pipelines.
- A message that fails with a recoverable error holds back the ones behind it until it succeeds, and the queue grows while ingest keeps working. With a run of about 20 seconds, catching up takes about half the duration of the outage.
- Files moved to the dead-letter queue fall out of order, and their recovery is manual.
- SQS keeps a message for at most 14 days, including in the dead-letter queue. The raw file remains in S3.
- Each consumer must usually finish in under 60 seconds so the queue does not build up. About 20 seconds is assumed for `transformlivedata`; not yet measured.
- Code changes: `mark_request_as_processed` and the database connection required by the `transformlivedata` configuration go away, `update_latest_positions_table` has to move out of the DAG file, every handler must raise on failure, `pipeline_configurator` needs an AWS loader, and the image must include the shared modules and `awslambdaric`.

## Open points

- Classification of the errors of `transformlivedata` into recoverable and unrecoverable, and how the pipeline signals it.
- Number of attempts and their spacing for `refinedtripfacts`, covering the recovery time objective of the refined database.
- Thresholds of the alarm on the age of the oldest message.
- Duration of the `transformlivedata` run, to confirm the catch-up time, and whether several messages are processed per invocation while catching up.
- Whether, after catching up, the consumers that only show the current state process only the newest message of a batch.
- How failed runs that are not retried are counted and alerted.
- How to handle failures in the consumers of the following layers.
- The message contract of the backfill: the format of the window.
- Whether the end of the window is inclusive, and the timezone of the timestamps.
- The backfill mechanism of `refinedfinishedtrips` and `refinedtripfacts`, to be decided after an architectural review of each pipeline; the one above is assumed meanwhile, and an ECS task is an option.
- Reserved Lambda concurrency for the live pipelines, and the duration of a `transformlivedata` run, to confirm the time to backfill.
- Concurrency limits of the backfill consumers.
- How the stateful `refinedfinishedtrips` handles a period in the backfill, in [ADR-004](./004-stateful-pipeline-refinedfinishedtrips-EN.md).
- Whether `transformlivedata` fits in Lambda, which depends on duration and memory not yet measured.
- Where `updatelatestpositions` and `refinedtripfacts` run, and whether the processing details apply to them.
- How to detect work that expires in a dead-letter queue.
