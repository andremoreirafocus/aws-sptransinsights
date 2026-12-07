# ADR-005: GTFS ingest and processing pipelines

**Date:** 2026-12-07  
**Status:** Proposed

## Context

`gtfs` is a daily batch (`1 0 * * *`) with four dependent steps and 3 retries per step: extract and load, transformation, `trip_details` creation and quality report. When it creates `trip_details`, it publishes the Dataset `gtfs://trip_details_ready`, which triggers `refinedsynctripdetails` ([legacy ADR 0010](../legacy/adr_EN/0010-airflow-datasets-for-event-driven-orchestration-EN.md)).

## Decision

Orchestrate both pipelines in a single **AWS Step Functions** workflow, started daily by **Amazon EventBridge Scheduler**. `refinedsynctripdetails` is a step of the workflow, run after `trip_details` is created.

- **Why an orchestrator rather than queues:** these are dependent steps that need per-step retries, run history and restart from the failed step.
- **Why Step Functions rather than MWAA:** cost.
- **Why `refinedsynctripdetails` in the same workflow:** it is a daily, one-to-one dependency.
- **Why Lambda:** both `gtfs` and `refinedsynctripdetails` run on Lambda. A daily batch uses compute only while it runs, and Step Functions invokes Lambda and receives each result directly.
- **Why several Lambdas for `gtfs`:** it is expected to be split into more than one Lambda, to take advantage of Step Functions, with retries, history and restart per step.
- **Why the Scheduler:** Step Functions has no schedule of its own, and start-time precision does not matter for a daily batch.

### Storage

The `gtfs` pipeline saves its tables in **Apache Iceberg** instead of Parquet files, and implements **SCD Type 2** to keep old records.

- **Why SCD Type 2:** today each run replaces the previous data. Keeping the old records preserves the history, which is needed to query past trips with the data valid at the time, and for backfill to process old positions with that data.
- **Why Iceberg:** SCD Type 2 requires updating existing records, which Iceberg supports on object storage and plain Parquet files do not.

## Alternatives considered and discarded

- **One SQS queue per step:** we would have to build the orchestration and the history ourselves.
- **Provisioned MWAA:** about US$ 350 a month for a daily batch.
- **MWAA Serverless:** it would cost little for a daily batch, but requires rewriting the DAG in YAML, and its Python tasks, according to the sources consulted, cannot reach external endpoints such as the SPTrans download. Not verified against AWS documentation.
- **Keeping Parquet files replaced on each run:** the old records are lost.

## Consequences

**Positive:**
- Managed per-step retries and run history.
- The dependency between the two pipelines is explicit in the workflow.

**Negative / Tradeoffs:**
- The workflow definition is specific to AWS and replaces the DAGs.
- Data that travels between steps through XCom today will travel through state input and output.
- `transformlivedata` and `refinedsynctripdetails`, which read `trip_details` as a Parquet file today, have to read the Iceberg table and select the valid version.
- `refinedsynctripdetails` will need to be updated to reflect this change: today it empties and reloads the refined table, keeping only the current version, while past trips have to be queried with the data valid at the time. How the history reaches the refined layer will be addressed with the storage of that layer.
- The Iceberg catalog becomes a runtime dependency: `gtfs` cannot publish, and `transformlivedata` and `refinedsynctripdetails` cannot read `trip_details`, without it. Since `transformlivedata` reads it on every run, a catalog outage stops live position processing.
- Estimated cost in `us-east-1`: about US$ 0.35 a month (calculations below).

### Requirements for the estimate

The figures below are an estimate. This is the data it requires, to be obtained so that it can be reviewed:

| Required data | Value assumed | Origin |
|---|---|---|
| Lambdas executed per run | 5 | Assumed; depends on how `gtfs` is split |
| Duration of each Lambda | 60 s | Assumed; local runs took 11 to 13 s (`gtfs`, whole run) and 1 s (`refinedsynctripdetails`, a single run) |
| Memory of each Lambda | 2 GB | Assumed; not measured |
| Retries per run | none | Assumed |
| State transitions per run | 6 | Assumed; depends on the workflow design |
| S3 requests per run | up to 200 | Assumed; not measured |
| Size of the six tables processed | 9.2 MB in CSV, 2.3 MB in Parquet; the largest, `stop_times`, has 5.1 MB and 98,804 rows | Local logs, last run |
| Size of the whole download and file retention | not included | Not measured |
| Log volume per run | 38,000 bytes | Local logs |
| Iceberg storage, history growth and catalog | not included | Not estimated |

### Compute cost calculation

Assumptions: the steps run on Lambda, with 5 steps a day (4 of `gtfs` and 1 of `refinedsynctripdetails`), 2 GB of memory and 60 seconds each, in a 31-day month.

- Usage: 5 steps x 60 s x 2 GB x 31 days = 18,600 GB-seconds
- **Total: 18,600 x US$ 0.0000166667 = US$ 0.31 a month**

If the steps ran as ECS tasks (1 vCPU, 2 GB, about 2 minutes each including start-up), it would be about US$ 0.26. The free tier is not deducted. Prices to be confirmed on the official AWS page.

### Step Functions cost calculation

Assumptions: Standard workflow, about 6 state transitions per run, no retries, US$ 0.025 per 1,000 transitions.

- 6 x 31 = 186 transitions
- **Total: less than US$ 0.01 a month**

### EventBridge Scheduler cost calculation

- 31 invocations a month, at US$ 1.00 per million: **practically zero**

### S3 cost calculation

Assumption: up to 200 requests per run, all priced as PUT (US$ 0.005 per 1,000).

- **Total: 6,200 requests = US$ 0.03 a month**

Storage of the GTFS files is not included, as their size was not measured.

### CloudWatch Logs cost calculation

Assumptions: about 38,000 bytes per run for the two pipelines, from the local logs.

- 31 x 38,000 bytes = 0.001 GB: **practically zero**

### Total cost calculation

| Item | Monthly cost (US$) |
|---|---|
| Lambda | 0.31 |
| S3 requests | 0.03 |
| Step Functions | 0.01 |
| EventBridge Scheduler | 0.00 |
| CloudWatch Logs | 0.00 |
| **Total** | **0.35** |

The database and S3 storage are not included.
