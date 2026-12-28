# ADR-005: GTFS ingest and processing pipelines

**Date:** 2026-12-07  
**Status:** Proposed

## Context

`gtfs` is a daily batch (`1 0 * * *`) with four dependent steps and 3 retries per step: extract and load, transformation, `trip_details` creation and quality report. When it creates `trip_details`, it publishes the Dataset `gtfs://trip_details_ready`, which triggers `refinedsynctripdetails` ([legacy ADR 0010](../legacy/adr_EN/0010-airflow-datasets-for-event-driven-orchestration-EN.md)).

The pipeline writes two layers. The **raw layer** keeps the original files as they are. The **trusted layer** has each raw table cleaned and processed, and `trip_details`, which the pipeline creates from them.

Today each daily run replaces the previous one in every layer: the raw files and the trusted tables are written to fixed paths, and the refined `trip_details` is emptied and reloaded, so no previous version survives. Two needs follow:
- Past trips and the backfill of old positions need the `trip_details` that was valid at the time.
- A bus line has to stay available to enrich positions while buses are running it, even after it leaves the feed. A position whose line is not in `trip_details` cannot be enriched.

A third problem is the completeness of the feed. The validations check the rows: a raw file needs at least two lines, and the trusted tables are checked for columns, types, nulls, uniqueness and ranges. Nothing checks that the set of lines is complete, or compares it with the previous day. A feed that is valid but incomplete replaces everything, and the lines it lacks disappear from the enrichment at once.

## Decision

Orchestrate both pipelines in a single **AWS Step Functions** workflow, started daily by **Amazon EventBridge Scheduler**. `refinedsynctripdetails` is a step of the workflow, run after `trip_details` is created.

- **Why an orchestrator rather than queues:** these are dependent steps that need per-step retries, run history and restart from the failed step.
- **Why Step Functions rather than MWAA:** cost.
- **Why `refinedsynctripdetails` in the same workflow:** it is a daily, one-to-one dependency.
- **Why Lambda:** both `gtfs` and `refinedsynctripdetails` run on Lambda. A daily batch uses compute only while it runs, and Step Functions invokes Lambda and receives each result directly.
- **Why several Lambdas for `gtfs`:** it is expected to be split into more than one Lambda, to take advantage of Step Functions, with retries, history and restart per step.
- **Why the Scheduler:** Step Functions has no schedule of its own, and start-time precision does not matter for a daily batch.

### Storage

The `gtfs` pipeline writes two layers:

- **Raw layer:** the original files, saved as they are.
- **Trusted layer:** each raw table, cleaned and processed, and `trip_details`, which the pipeline creates from them.

`trip_details` keeps its history with **SCD Type 2**, as Parquet, and **no line is ever deleted**. The other trusted tables are replaced on each run, as they only feed the creation of `trip_details`.

- **Why SCD Type 2:** today each run replaces the previous data. Keeping the old records preserves the history, which is needed to query past trips with the data valid at the time, and for backfill to process old positions with that data.
- **Why no line is deleted:** buses can still be running a line after it leaves the feed, and the history searches have to find the lines of past trips.
- **Why Parquet:** `trip_details` is small, about 50 KiB, so rewriting it whole on each run costs nothing, and the table needs neither a catalog nor a table engine to update rows.
- A reader of `trip_details` gets the whole file in one request. S3 then guarantees that it receives either the previous table or the new one, also while the table is being replaced, so no ACID table format is needed. There is a single writer, and concurrent writes are not supported.

### Recommended implementation

The details below are a recommended implementation, kept here for now. The open questions are listed in the open points and will be addressed during the implementation.

#### Control fields

| Field | Meaning |
|---|---|
| `created_at` | When this version was first seen, the time of the run |
| `valid_until` | When the version stopped being current. Empty while it is current |
| `status` | `active`, `superseded` or `retired` |

The values of `status`:
- `active`: the current version of a line that is in the feed.
- `superseded`: replaced by a newer version with different values.
- `retired`: the line left the feed, and no newer version exists.

#### How each run updates the table

Each run has two steps:

1. **Build the snapshot.** Every table is recreated from scratch from the new files, and a new `trip_details` is built from them, as today. This is the **snapshot**: the lines that are in the feed on that day. It is validated before anything else happens.
2. **Merge the snapshot into `trip_details`.** The snapshot is compared with the stored table by the rules below, and the result replaces the stored table. The merge runs only after the snapshot has passed its validations, so a failed run leaves the history untouched.

The `trip_id` identifies a line and its direction. Each record of the snapshot is compared with the latest version of the same `trip_id`, and a record that is equal adds nothing.

| Event | Existing record | New record |
|---|---|---|
| A new `trip_id` | None | `status = active`, `created_at` = now, `valid_until` empty |
| The values of a line change | `status = superseded`, `valid_until` = now | `status = active`, `created_at` = now, `valid_until` empty |
| A line is absent from the feed | `status = retired`, `valid_until` = now | None |
| A retired line returns | `status = superseded`, `valid_until` unchanged | `status = active`, `created_at` = now, `valid_until` empty |

A retired line that returns always gets a new record, even with equal values, so the gap stays visible.

**Guard on the completeness of the snapshot.** It answers the completeness problem of the Context: the validations check the rows, not whether the set of lines is complete, and a feed with missing lines would retire them. The guard compares the number of active lines in the stored table with the number of lines in the snapshot. If the snapshot has fewer lines than the active ones by more than a limit, the merge is not applied and the situation is reported. The limit is an open point.

The table is one object, rewritten whole on each run, so a reader sees the previous state or the new one, never a mix. A rerun with the same feed changes nothing. On every run, at most one record per `trip_id` is not `superseded`.

#### How the table is read

- **Live enrichment:** the records with status `active` or `retired`, one per `trip_id`, so a line that left the feed still enriches the buses that are running it.
- **Backfill and past trips:** the record valid at the date, where `created_at` is not after it and `valid_until` is empty or after it. For positions after a line was retired, the retired record is used.
- **Range search:** a record was valid in a range when `created_at` is not after the end of the range and `valid_until` is empty or not before its start. The gap of a line that left and returned matches nothing.

## Alternatives considered and discarded

- **One SQS queue per step:** we would have to build the orchestration and the history ourselves.
- **Provisioned MWAA:** cost, for a daily batch.
- **MWAA Serverless:** it would cost little for a daily batch, but requires rewriting the DAG in YAML, and its Python tasks, according to the sources consulted, cannot reach external endpoints such as the SPTrans download. Not verified against AWS documentation.
- **Keeping Parquet files replaced on each run:** the old records are lost.
- **Apache Iceberg for `trip_details`:** it would add a catalog that every pipeline reading the table depends on, for a table of about 50 KiB. What it would offer is not needed here: row updates, as the table is rewritten whole; history, as SCD Type 2 keeps it in the rows; and ACID transactions, as there is a single writer and a reader gets the whole file in one request. Its remaining advantage, schema evolution, would count for little in a table that is rewritten whole. It would also bring table upkeep, such as removing old snapshots and running compactions, and every writer and reader would have to work through Iceberg. An advantage this small does not pay for those costs.
- **Deleting the lines that leave the feed:** buses can still be running them, and the history searches need them.

## Consequences

**Positive:**
- Managed per-step retries and run history.
- The dependency between the two pipelines is explicit in the workflow.
- The history of `trip_details` is kept, and no line is lost.
- No catalog and no table engine for `trip_details`.

**Negative / Tradeoffs:**
- The workflow definition is specific to AWS and replaces the DAGs.
- Data that travels between steps through XCom today will travel through state input and output.
- `transformlivedata` and `refinedsynctripdetails`, which read `trip_details` as one record per line today, have to read it by status, and by date for backfill.
- `refinedsynctripdetails` has to load all the versions with their control fields, as today it empties and reloads the refined table with the current version only.
- The table only grows, as no line is deleted. At this size the growth is negligible.
- The dates are the times the changes were seen, up to a day after they happened, as the pipeline runs daily.
- A new line only appears with the daily run, so buses running it before that cannot be enriched.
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
| Size of `trip_details` and growth of its history | about 50 KiB, 2,627 rows | Size reported by the project owner, not in the repository; the rows come from the local logs. The growth is not estimated |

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

## Open points

These points will be addressed during the implementation.

- Which columns are compared to decide that a line changed, and how the coordinates are compared.
- The type and the time zone of `created_at` and `valid_until`.
- How often the values of a line change.
- Whether the raw layer keeps one copy of the files per day or replaces them.
- Whether the other trusted tables need history, as they are replaced on each run.
- How long after buses start running a new line the feed publishes it, and whether the pipeline has to run more often than daily.
- The limit on the drop in the number of lines, between the active lines of the stored table and the snapshot, that stops the merge, and how a stopped merge is resolved.
