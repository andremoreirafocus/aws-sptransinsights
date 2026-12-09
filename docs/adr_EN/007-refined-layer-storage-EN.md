# ADR-007: Refined layer storage

**Date:** 2026-12-08  
**Status:** Proposed

## Context

Today the refined layer is a PostgreSQL 16 database read by the dashboards. It is written continuously: `latest_positions`, with about 11,000 vehicles, is emptied and reloaded after every snapshot, and finished trips are added through the day. The pipelines and dashboard queries are written for PostgreSQL.

`trip_facts` is partitioned by day and keeps 90 days: older partitions are dropped, so that history is lost.

Keeping data older than 90 days is an important new feature to be implemented post migration, to allow the analysis of long-term trends. It does not exist in production today but the new proposed architecture will support this as a requirement.

## Decision

### PostgreSQL for the refined layer

Keep **PostgreSQL** as the database of the refined layer.

- **Why:** low latency for the dashboards and for the per-minute writes.
- **Why:** compatibility with what exists today (tables, partitioning, pipeline code and SQL), which reduces migration friction.

### Recovery objective

The refined layer has a recovery time objective (RTO) of **30 minutes**, which is a requirement. No recovery point objective (RPO) has been defined.

The dashboards read directly from the database, so while it is unavailable there are no dashboards: the RTO is the longest accepted time without them. During an outage, the pipelines that write to the database fail on every run, including `refinedfinishedtrips`. [ADR-003](./003-continuous-stateless-pipelines-choreography-and-processing-EN.md) defines how the stateless pipelines are retried, and [ADR-004](./004-stateful-pipeline-refinedfinishedtrips-EN.md) will define it for `refinedfinishedtrips`.

The options are assessed against two failures: a **failed instance**, the common case, and the **loss of the storage volume**, which is rare, as AWS documents an annual failure rate of no more than 0.2% for gp3 volumes. Zone failures are not a criterion. AWS gives typical recovery times, not guarantees.

### Amazon Aurora PostgreSQL

Use **Amazon Aurora PostgreSQL**, provisioned, starting with `db.t4g.medium`. It is the smallest class and not a sizing: whether 4 GB is enough has not been measured.

- **Why Aurora:** it meets the RTO. A failed instance is recovered in the same zone, typically in less than 10 minutes, with no data lost. The cluster volume keeps copies of the data across three zones, independent of the number of instances, so the loss of a storage volume needs no restore, whatever the size of the database.
- **Why not RDS single-AZ:** the loss of the storage volume requires a point-in-time recovery into a new instance, which AWS describes as taking from minutes to hours depending on the size of the database. The history makes the database grow, and the restore time grows with it. A failed instance is recovered typically in under 30 minutes, which leaves no margin on the RTO.
- **Why not RDS Multi-AZ:** a standby takes over typically in 60 to 120 seconds, according to AWS, but it costs about twice as much as single-AZ, for the instance and for the storage. In the estimate it costs more than Aurora at every database size.
- **Why provisioned:** the database is busy all the time.
- **Redundant storage:** it is a benefit, not a requirement of the project: a second instance is not needed to keep the data safe from storage failures.

#### Aurora I/O charges

Unlike RDS, Aurora in its Standard configuration charges for I/O requests apart from storage, which raises the cost, especially with the high write rate. Aurora I/O-Optimized has no I/O charges, with a higher price for the instance and the storage.

Start with **Standard**, measure the I/O, and change to **I/O-Optimized** if it goes above about 94 million requests a month, where both cost the same.

### The history stays in the database

Data older than 90 days stays in the database: the `trip_facts` partitions are kept beyond 90 days and not dropped. Reason: the volume. The history is estimated at about 0.55 GB a year (assumption); its size in the database, with the 6 indexes of `trip_facts`, has not been measured.

Moving the history to **Apache Iceberg** tables on S3 would lower the storage price, but adds an archive process, a Glue endpoint and historical queries. On storage price alone it pays for itself from about **107 GB** of archived history with Aurora Standard (about 41 GB with I/O-Optimized), far above the estimated size, so it is deferred. If the history approaches that size, the archive process can be added: Aurora PostgreSQL queries Iceberg tables in the AWS Glue Data Catalog directly, as read-only foreign tables (available from Aurora PostgreSQL 17.11 and 18.6), so the engine and the SQL do not change.

## Alternatives considered and discarded

- **RDS single-AZ:** the cheapest, but it cannot be relied on to meet the RTO, as the restore time after the loss of the storage volume grows with the history.
- **RDS Multi-AZ:** it meets the RTO, but costs about twice as much as single-AZ and more than Aurora at every size in the estimate.
- **Aurora with the history in Iceberg from the start:** the volume does not justify the archive process, the Glue endpoint and the historical queries yet. It is a possible later step.
- **RDS with Iceberg queried by an outside engine, such as Athena or DuckDB:** besides the archive process, that engine has to query Iceberg and also query RDS, to join the history with recent data and with `dim_time` and `trip_details`, and the dashboards have to be written against it, or against two sources. It is a second query component to build, run and secure, duplicating work.
- **Aurora Serverless v2:** the database is busy all the time, so it would pay for elasticity it does not use.
- **Redshift Serverless and Snowflake:** practically always on with per-minute writes, at a far higher cost.
- **ClickHouse Cloud:** about US$ 160 to US$ 190 a month, and the reload and duplicate handling would have to be redesigned.
- **Iceberg for the whole refined layer:** it does not give the latency needed, nor does it suit the constant rewriting of the live tables.

## Consequences

**Positive:**
- The RTO of 30 minutes is met without a second instance.
- The loss of a storage volume needs no restore.
- The history is in the same engine and the same SQL as the recent data, with no archive process to build.
- Current code and SQL are largely kept.

**Negative / Tradeoffs:**
- Aurora costs more than single-AZ RDS: about US$ 14.58 a month more with Standard, with 20 GB.
- Aurora Standard charges for I/O, which is not measured yet.
- The database grows with the history, and with it the storage cost, which is US$ 0.10 per GB-month on Aurora Standard.
- When the history is moved to Iceberg later, an archive process has to be built, and the data has to be written and validated **before** the partitions are dropped. A dashboard panel that reads the history must then not refresh automatically, as each execution costs S3 requests and CPU.

### Requirements for the estimate

The figures below are an estimate. This is the data it requires, to be obtained so that it can be reviewed:

| Required data | Value assumed | Origin |
|---|---|---|
| Instance | `db.t4g.medium`, 1 instance, single zone | To be confirmed |
| Write I/O requests per minute | 1,000 | Assumed; not measured |
| Read I/O requests | not included | Assumed served from memory; not measured |
| Database sizes compared | 20, 100 and 250 GB | Scenarios; the real size is not measured |
| Storage price per GB-month (US$) | 0.115 on RDS, 0.23 on RDS Multi-AZ, 0.10 on Aurora Standard, 0.225 on Aurora I/O-Optimized, 0.023 on S3 | To be confirmed on the official AWS pages; Multi-AZ assumed as twice single-AZ |
| RDS Multi-AZ instance price per hour (US$) | 0.130 | Assumed as twice the single-AZ price; to be confirmed |
| Size of the history | about 0.55 GB a year | 25,000 trips a day and 60 bytes per row, assumed |
| Historical queries per day, if moved to Iceberg | 20, each over one year of history | Assumed |
| S3 requests per historical query | 2,000 | Assumed: one file per day, a few reads each; not measured |
| CPU per historical query | 10 s on 2 vCPUs, all charged as extra credits | Assumed; not measured |
| Backups | not included | Not estimated |

### Cost calculation

Month of 744 hours. The Aurora instance prices are from the AWS pricing page for `us-east-1`; the other prices are to be confirmed on the official AWS pages. Database of 20 GB.

| Item | RDS single-AZ | RDS Multi-AZ | Aurora Standard | Aurora I/O-Optimized |
|---|---|---|---|---|
| Instance per hour (US$) | 0.065 | 0.130 | 0.073 | 0.095 |
| Instance | 48.36 | 96.72 | 54.31 | 70.68 |
| Storage | 2.30 | 4.60 | 2.00 | 4.50 |
| I/O requests | 0.00 | 0.00 | 8.93 | 0.00 |
| **Total (US$ a month)** | **50.66** | **101.32** | **65.24** | **75.18** |

- I/O: 1,000 x 44,640 minutes = 44.64 million requests x US$ 0.20 per million = US$ 8.93

#### Cost by database size

| Database size | RDS single-AZ | RDS Multi-AZ | Aurora Standard | Aurora I/O-Optimized |
|---|---|---|---|---|
| 20 GB | 50.66 | 101.32 | 65.24 | 75.18 |
| 100 GB | 59.86 | 119.72 | 73.24 | 93.18 |
| 250 GB | 77.11 | 154.22 | 88.24 | 126.93 |

#### Sensitivity to the write rate

| Write I/O per minute | I/O on Standard (US$ a month) | Cheaper configuration |
|---|---|---|
| 1,000 | 8.93 | Standard |
| about 2,100 | about 18.87 | Both equal |
| 5,000 | 44.64 | I/O-Optimized |

#### Break-even of moving the history to Iceberg

If the history moves to Iceberg, Aurora is already the base, so the extra fixed cost is only the Glue interface endpoint, needed from a private subnet (744 h x US$ 0.01 = US$ 7.44 a month, in one zone), and the historical queries (20 a day: US$ 0.50 of S3 requests at US$ 0.0004 per 1,000 and US$ 0.31 of extra CPU at US$ 0.09 per vCPU-hour, US$ 0.81 in total): about **US$ 8.25 a month**. Glue Data Catalog requests are within the free allowance. The saving is the storage price per GB: US$ 0.10 on Aurora Standard, US$ 0.225 on I/O-Optimized, against US$ 0.023 on S3.

| Size of the history archived | Storage saved on Aurora Standard (US$ a month) | Iceberg minus staying in the database (US$ a month) |
|---|---|---|
| 10 GB | 0.77 | +7.48 |
| 50 GB | 3.85 | +4.40 |
| 100 GB | 7.70 | +0.55 |
| 250 GB | 19.25 | -11.00 |
| 500 GB | 38.50 | -30.25 |

Break-even: 8.25 / 0.077 = about 107 GB with Standard, and 8.25 / 0.202 = about 41 GB with I/O-Optimized. The size in Iceberg is expected to be smaller than in the database, where `trip_facts` has 6 indexes, which would lower the break-even; the ratio has not been measured. The effort to build the archive process is not included.

## Open points

- Size of `trip_facts` per day, with its indexes, and its growth, to know when the break-even for Iceberg is near.
- Measure the write I/O, to choose between Aurora Standard and I/O-Optimized.
- Confirm the prices not yet confirmed: RDS, RDS Multi-AZ, storage and S3.
- Rebuilds of periods older than 90 days: the raw data they read may be in a colder S3 storage class and need a restore first, which depends on the class chosen in ADR-002.
- Whether a second Aurora instance is wanted, for a faster recovery after the failure of an instance.

## References

- [Aurora storage reliability (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)
- [Aurora high availability (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)
- [Failing over a Multi-AZ DB instance (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)
- [Amazon RDS Under the Hood: Single-AZ instance recovery (AWS Database Blog)](https://aws.amazon.com/blogs/database/amazon-rds-under-the-hood-single-az-instance-recovery/)
- [Amazon EBS General Purpose SSD volumes (AWS)](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)
- [Amazon Aurora pricing (AWS)](https://aws.amazon.com/pt/rds/aurora/pricing/)
- [Amazon RDS for PostgreSQL pricing (AWS)](https://aws.amazon.com/rds/postgresql/pricing/)
- [Querying Iceberg and Parquet data from Aurora PostgreSQL (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/query-iceberg-and-parquet-data.html)
