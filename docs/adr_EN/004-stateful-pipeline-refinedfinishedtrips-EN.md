# ADR-004: Stateful pipeline `refinedfinishedtrips` on ECS with SQS as input and output

**Date:** 2026-12-07  
**Status:** Proposed

## Context

Today every run of `refinedfinishedtrips` reads again the positions of the last hours, so the same historic data is constantly reread. It is triggered by an Airflow Dataset and publishes another when it finishes.

## Decision

Run `refinedfinishedtrips` as a **stateful task on Amazon ECS**, with **SQS as input and output**: it reads from its own queue, fed by the SNS topic of `transformlivedata`, and sends a message to the queue of `refinedtripfacts` ([ADR-003](./003-continuous-stateless-pipelines-choreography-and-processing-EN.md)).

When it starts, it does what it does today. After that, it handles new data incrementally.

- **Why stateful:** to stop the constant reread of the same historic data.
- **Why this start-up:** it builds the state the incremental processing starts from.
- **Why SQS:** the same way of connecting pipelines as the other continuous ones.

## Alternatives considered and discarded

- **Keeping a stateless pipeline:** the same historic data would keep being reread.

## Consequences

**Positive:**
- The constant reread of historic data stops.

**Negative / Tradeoffs:**
- It is treated as a full rewrite of the pipeline, although it may turn out to be partial.
- Estimated cost in `us-east-1`: about US$ 48.02 a month, of which US$ 43.35 is the always-on task (calculations below).

### ECS Fargate task cost calculation

Assumptions: one Linux x86 task with 1 vCPU and 4 GB, running 24 hours a day in a 31-day month (744 hours).

Basis for the memory: at start-up the task does what the pipeline does today, loading the whole window. A test with 1 million synthetic records took about 1.15 GB beyond the 0.1 GB of the libraries. Local logs show up to 1.26 million records per run with a 2-minute interval; with 1 minute, about 2.5 million are expected, close to 3 GB.

Why 4 GB: it leaves about 1 GB spare over those 3 GB, for busier windows and for the trip extraction itself, which was not measured. With 3 GB the saving would be about US$ 3.30 a month, at the risk of the task being killed during start-up. Most of the memory comes from today's conversion of the whole table into a list of dictionaries (in the test, the table alone took about 0.2 GB per million records, and the conversion about 0.95 GB), so the rewrite may allow a smaller task. To be confirmed by measuring with real data.

- vCPU: 1 x 744 h x US$ 0.04048 = US$ 30.12
- Memory: 4 GB x 744 h x US$ 0.004445 = US$ 13.23
- **Total: US$ 43.35 a month**

The incremental processing does not exist yet, so its CPU and memory use has not been measured. With 0.5 vCPU and the same 4 GB, the cost would be US$ 28.29. Fargate prices taken from third-party sources, to be confirmed on the official AWS page.

### Public IPv4 cost calculation

Assumption: the task uses a public IP, like the ingest service. The networking of this pipeline has not been decided; a VPC endpoint for SQS would cost about US$ 15 a month instead.

- 1 address x 744 h x US$ 0.005 = **US$ 3.72 a month**

### SQS message cost calculation

Assumptions: FIFO queues, one input and one output message per minute, below 64 KB, no batching or retries, one long poll of 20 s, US$ 0.50 per million requests.

- Input receive and delete: 2 x 44,640 = 89,280 requests
- Polls of an empty queue (worst case): 3 x 44,640 = 133,920 requests
- Send to the `refinedtripfacts` queue: 44,640 requests
- **Total: 267,840 requests = US$ 0.13 a month**

SNS delivery to the input queue is not included. Prices taken from third-party sources.

### S3 cost calculation

Assumptions: one new trusted file per minute, read with about 3 GET requests, and one quality report written per run.

- GET: 133,920 x US$ 0.0004 per 1,000 = US$ 0.05
- PUT of reports: 44,640 x US$ 0.005 per 1,000 = US$ 0.22
- **Total: US$ 0.28 a month**

Storage of the trusted layer belongs to `transformlivedata`; storage of the reports and the start-up reads are not included. Prices taken from third-party sources.

### CloudWatch Logs cost calculation

Assumptions: Standard class, 90-day retention, and 19,564 bytes in 43 lines per run, the median of 24 complete runs in the local logs. Each event adds 26 bytes of billing overhead.

- Logs: 44,640 runs x 19,564 bytes = 0.87 GB
- Overhead: 44,640 x 43 x 26 bytes = 0.05 GB
- Ingestion: 0.92 GB x US$ 0.50 = US$ 0.46
- Storage: 3 months x 0.92 GB x US$ 0.03 = US$ 0.08
- **Total: US$ 0.54 a month**

The rewrite may change the log volume per run. Prices taken from third-party sources.

### Total cost calculation

| Item | Monthly cost (US$) |
|---|---|
| ECS Fargate task | 43.35 |
| Public IPv4 | 3.72 |
| SQS messages | 0.13 |
| S3 | 0.28 |
| CloudWatch Logs | 0.54 |
| **Total** | **48.02** |

The database is not included, as it is shared and not yet decided.

## Open points

- The details of this pipeline will be revisited later, including its backfill and failure handling.
