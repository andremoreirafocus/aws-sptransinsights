# ADR-006: Trusted layer storage

**Date:** 2026-12-07  
**Status:** Proposed

## Context

Today the trusted layer is made of Parquet files. Positions are written by `transformlivedata`, partitioned by year, month, day and hour; with ingest every 1 minute, that is at least 1,440 small files a day. Queries by time match this layout, but looking up trips is better by vehicle. The GTFS tables move to Apache Iceberg with SCD Type 2 ([ADR-005](./005-gtfs-ingest-and-processing-EN.md)).

## Decision

- Keep the trusted layer, GTFS tables and positions, in **Apache Iceberg** tables on Amazon S3.
- Use the **AWS Glue Data Catalog** as the Iceberg catalog.
- Use **DuckDB** to read and write the tables.
- Partition positions **by day** and sort them **by vehicle** at compaction.
- Compact with **our own daily DuckDB job**.

Reasons:

- **Why Iceberg:** the small files have to be solved in any format. Iceberg compacts them in an atomic step, replaces a period atomically during backfill, lets readers filter by time or vehicle without knowing the file layout, and allows the layout to change later. It also gives the layer a single format.
- **Why day partitions sorted by vehicle:** queries by time and by vehicle both benefit, without partitioning by vehicle.
- **Why the Glue Data Catalog:** a managed catalog, which DuckDB connects to.
- **Why DuckDB:** it is already the engine of the pipelines.
- **Why our own compaction:** cost.

## Alternatives considered and discarded

- **Parquet files for positions, with our own compaction:** a query could see duplicates during compaction, reprocessing would be restricted to whole periods, and readers depend on the folder layout.
- **Partitioning by vehicle:** with thousands of vehicles, it would multiply the small files.
- **Glue Data Catalog managed optimizer:** it sorts, but costs more (about US$ 6 to US$ 32 a month, estimated).
- **Athena `OPTIMIZE`:** according to third-party sources, it merges files but does not sort.
- **S3 Tables:** no published price for sorted compaction was found.
- **Our own Spark job:** adds another engine to run and maintain.

## Consequences

**Positive:**
- A single table format for the trusted layer.
- Compaction and period replacement do not expose duplicates.

**Negative / Tradeoffs:**
- DuckDB has to be upgraded from 1.5.2 to 2.0.
- One more job to schedule and monitor.
- Reprocessing a snapshot no longer overwrites a file: it has to replace that snapshot's rows to remain idempotent.
- Writing in `transformlivedata` and every reading of positions have to change, including `updatelatestpositions`, which today looks for the newest file.
- Estimated cost in `us-east-1`: about US$ 1.21 a month for compaction and S3 requests, storage not included (calculations below).

### Requirements for the estimate

The figures below are an estimate. This is the data it requires, to be obtained so that it can be reviewed:

| Required data | Value assumed | Origin |
|---|---|---|
| Duration of the daily compaction | 10 minutes | Assumed; not measured |
| Size of the compaction task | 1 vCPU and 4 GB | Assumed; not measured |
| Files written per commit | 4 | Assumed |
| Commits per month | 44,640 | One per minute |
| Catalog requests per read and per write | 1 and 2 | Assumed; not verified |
| Size of a day of positions | not included | Not measured |
| Retention of data and old table versions | not included | Not defined |

### Compaction cost calculation

Assumption: one ECS Fargate task a day, 1 vCPU and 4 GB, for 10 minutes, in a 31-day month.

- 31 x 10 min = 5.17 h x (US$ 0.04048 + 4 x US$ 0.004445)
- **Total: US$ 0.30 a month**

On Lambda, with 4 GB for 10 minutes, it would be about US$ 1.24.

### S3 request cost calculation

- PUT: 44,640 commits x 4 files x US$ 0.005 per 1,000 = US$ 0.89
- GET during compaction: 44,640 x US$ 0.0004 per 1,000 = US$ 0.02
- **Total: US$ 0.91 a month**

With Parquet files, the writes would be about US$ 0.22.

### Catalog cost calculation

Assumptions: one catalog request per read and two per write. The first million objects and the first million requests a month are free; above that, US$ 1.00 per 100,000 objects and US$ 1.00 per million requests.

- `transformlivedata`, reading `trip_details` and writing positions: 3 x 44,640 = 133,920 requests
- `updatelatestpositions` and `refinedfinishedtrips`, reading positions: 2 x 44,640 = 89,280 requests
- Objects: a few tables
- **Total: 223,200 requests a month, within the free allowance: US$ 0.00**

### Total cost calculation

| Item | Monthly cost (US$) |
|---|---|
| Compaction | 0.30 |
| S3 requests | 0.91 |
| Glue Data Catalog | 0.00 |
| **Total** | **1.21** |

Storage and the reads by the pipelines are not included. Prices to be confirmed on the official AWS pages.

## Open points

- Condition for the sorting: confirm that DuckDB 2.0 can define a sort order, write to the sorted table every minute and keep the order at compaction. In version 1.5.5 it could not; a maintainer states it is fixed in 2.0, without documentation found.
- Whether DuckDB can clean up old table versions and orphan files.
- Where the compaction job runs (ECS or Lambda).
- Retention of the trusted layer.
- Storage of the quarantined data.
