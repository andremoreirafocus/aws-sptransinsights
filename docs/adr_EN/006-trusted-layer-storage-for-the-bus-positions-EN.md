# ADR-006: Trusted layer storage for the bus positions

**Date:** 2026-12-07  
**Status:** Proposed

## Context

Today the trusted layer for the positions is made of Parquet files. They are written by `transformlivedata`, one file per snapshot, partitioned by year, month, day and hour. With ingest every minute, about 10,000 records a minute, or about 14 million a day, are written as 1,440 files a day of about 200 KiB each. That is about 280 MiB a day and about 100 GiB a year.

How the positions are used:
- `updatelatestpositions` reads the newest file, right after it is written.
- `refinedfinishedtrips` reads the positions as they arrive, and a window of recent hours when it starts.
- Nobody is expected to read old positions.

The data is written once, read soon after by the real-time pipelines, and not read again.

The partitioning by hour speeds up the reads of a window of hours, which `refinedfinishedtrips` repeats on every run today. The redesigned pipeline reads each new file as it arrives, so that speed-up is no longer needed.

## Decision

Keep the positions of the trusted layer as **Parquet files** on Amazon S3, one file per snapshot, partitioned by day with the hour partition dropped, and run a **daily compaction of the days whose files are all older than 2 days** into one Parquet file per day. No table format and no catalog.

The compaction writes the compacted file first, checks that it holds the same number of records as the files it replaces, and only then deletes them.

Reasons:

- **Why compact:** it reduces about 525,600 objects a year to about 365, one per day, each of about 280 MiB, which is within the size AWS recommends for query engines such as Athena, about 128 MB. Fewer objects are cheaper to list and to move to a colder storage class.
- **Why only files older than 2 days:** the real-time pipelines read the newest files, and a window of recent hours when they start, so no reader touches files older than 2 days. The compaction never competes with a reader, and it does not need an atomic replacement.
- **Why the hour partition is dropped:** it existed to speed up the reads of a window of hours, which the redesigned `refinedfinishedtrips` no longer repeats, as it reads each new file as it arrives. With the same layout for live and compacted files, no query depends on whether a day has been compacted.
- **Why no table format:** the benefit it would add here is an atomic compaction, which is not needed, as no reader touches the files being compacted. It would also put a catalog in the write path of every run, require an upgrade of DuckDB, and require the cleanup of 1,440 table snapshots a day.
- **Why no concurrency control:** the downstream pipelines are triggered by the upstream ones, so a file is read only after its write has completed, and an update to a single S3 object is atomic, so no reader sees an incomplete file. The workflow has one writer at a time, so there are no concurrent writes either. The isolation that a table format provides is therefore not needed.
- **Why one file per snapshot:** while a day is not compacted, reprocessing a snapshot overwrites the same object, and AWS documents that an update to a single key is atomic. A repeated run is safe, and no rows have to be replaced.

### Schema evolution

The schema of the positions is the contract kept in configuration: the expectation suite that the written data must satisfy, which lists the columns and their types. Changes follow these rules:

- **Only additive changes are made in place.** A new column is nullable and appended. Readers read by column name, so files written before the change give NULL for the new column.
- **Breaking changes are not made in place.** Removing or renaming a column, or changing its type, is done by rebuilding the affected days from the raw layer.
- **Mixed schemas are expected.** Files written before and after a change coexist, and the compaction reads them by name and writes one file with all the columns.

Why only additive changes: without a table format, nothing in the files tracks a schema change, so the changes made in place are limited to those that keep the old files readable.

### Partition evolution

A change of the partition layout applies from a date, to the files written from then on. The days already written keep their layout until they expire with the retention, or are rebuilt from the raw layer if someone needs them in the new layout. Nobody is expected to read old positions, so the cost of leaving them as they are is low.

Why from a date: without a table format, changing the partitioning does not rewrite the existing data, so a change cannot be retroactive without a rebuild. A rebuild is possible because the raw layer is the source of truth, and doing it on demand costs less than rewriting everything.

**When to revisit the choice of Apache Iceberg:** if more than one writer to the positions appears, if breaking schema changes become frequent, or if a reader of old positions appears.

## Alternatives considered and discarded

- **Apache Iceberg tables with a daily compaction sorted by vehicle:** the atomic compaction it provides is not needed, as no reader touches the files being compacted. It adds a catalog in the write path, a DuckDB upgrade and the cleanup of table snapshots.
- **Leaving the files as written, with no compaction:** about 525,600 objects a year to list, to move to a colder storage class and eventually to delete, which grows with the retention.
- **Compaction by a managed service, such as the Glue Data Catalog optimizer, Athena `OPTIMIZE` or S3 Tables, or by our own Spark job:** they need a catalog or another engine, for a job that the existing engine, DuckDB, can do.
- **Partitioning by vehicle:** with thousands of vehicles, it would multiply the files.

## Consequences

**Positive:**
- No catalog and no table format: the write path of the real-time pipelines does not depend on a catalog, and DuckDB does not need an upgrade.
- The layout is the same for live and compacted files, so no query depends on whether a day has been compacted.
- Additive schema changes do not break the readers or the files already written.
- The number of objects stays low: about 365 a year, plus the last days not yet compacted.

**Negative / Tradeoffs:**
- A daily compaction job to schedule and monitor.
- Reprocessing a snapshot of a day that was already compacted cannot overwrite its file, as the file no longer exists. It has to replace the compacted file of that day.
- **Limitation:** concurrent writes to the same files are not supported. S3 has no locking for concurrent writers, and the last writer wins. A backfill and the compaction must not work on the data for the same day at the same time, and a table format would have provided this control.
- The last 2 days stay as 1,440 small files each.
- The writer partitions by day only, and the real-time readers find the files by name: `updatelatestpositions` the newest one, and `refinedfinishedtrips` the files of its window, instead of using the hour partition. The effect on read time has not been measured.
- After a layout change, the days already written keep the previous layout until they expire or are rebuilt from the raw layer, so a reader of old days has to know the layout of each period.
- A breaking schema change means rebuilding the affected days from the raw layer.
- Estimated cost in `us-east-1`: about US$ 0.54 a month, US$ 0.22 for the writes and US$ 0.32 for the compaction, storage not included (calculations below).

### Requirements for the estimate

The figures below are an estimate. This is the data it requires, to be obtained so that it can be reviewed:

| Required data | Value assumed | Origin |
|---|---|---|
| Records per snapshot | about 10,000, or about 14 million a day | Reported by the project owner |
| Size of a snapshot file | about 200 KiB | Reported by the project owner |
| Files per day | 1,440 | One per minute |
| Files written per month | 44,640 | One per minute, in a 31-day month |
| Size of the compaction task | 1 vCPU and 4 GB | Assumed; not measured |
| Duration of the daily compaction | 10 minutes | Assumed; not measured |
| Fargate prices | US$ 0.04048 per vCPU-hour and US$ 0.004446 per GB-hour | Assumed; to be confirmed on the official AWS page |
| Price of a PUT | US$ 0.005 per 1,000 | Assumed; to be confirmed on the official AWS page |
| Price of a GET | US$ 0.0004 per 1,000 | Assumed; to be confirmed on the official AWS page |
| Price of S3 Standard storage | US$ 0.023 per GB-month | Assumed; to be confirmed on the official AWS page |
| Reads by the real-time pipelines | not included | They belong to the readers |
| Retention of the data | not defined | Open point |

### Write cost calculation

- PUT: 44,640 files x US$ 0.005 per 1,000 = **US$ 0.22 a month**

### Compaction cost calculation

Assumption: one task a day, 1 vCPU and 4 GB, for 10 minutes, in a 31-day month.

- Compute: 31 x 10 min = 5.17 h x (US$ 0.04048 + 4 x US$ 0.004446) = US$ 0.30
- Reads: 44,640 GET x US$ 0.0004 per 1,000 = US$ 0.02
- The 31 compacted files a month and the deletions are negligible.
- **Total: US$ 0.32 a month**

### Storage cost calculation

- A day: 1,440 x 200 KiB = 281 MiB. A month of data: about 8.2 GiB x US$ 0.023 = US$ 0.19 a month for each month retained.
- A year of data: about 100 GiB x US$ 0.023 = about US$ 2.31 a month.

The retention is not defined, and the size after compaction was not estimated, so the storage is not included in the total.

## Open points

- How a backfill of a day that was already compacted replaces its snapshots.
- Whether the compacted file is sorted, by time or by vehicle, and how well DuckDB prunes with that order.
- How the real-time readers find the files of a window without the hour partition, and its read time, to be measured.
- Where the compaction runs, a scheduled ECS task or a Lambda, and its size and duration, to be measured.
- The path and the layout of the compacted file.
- Retention of the trusted layer for the positions, and whether older days move to a colder storage class.
- Storage of the quarantined data.

## References

- [Amazon S3 data consistency model (AWS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Optimize data, Amazon Athena (AWS)](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)
