# ADR-002: Ingest service on ECS Fargate with buffer on EFS

**Date:** 2026-12-07  
**Status:** Proposed

## Context

The system infers trip start and end from regularly spaced position snapshots, so the ingest interval must be precise. The SPTrans API exposes only current positions: a missed snapshot cannot be recovered.

Today `extractloadlivedata` is a container with APScheduler and a persistent buffer on local disk ([legacy ADR 0002](../legacy/adr_EN/0002-extraction-microservice-with-apscheduler-EN.md)). In the migration to AWS, current guarantees must not be reduced and rewrite in the first release must be minimal.

## Decision

Keep the service as it is and run it on **Amazon ECS Fargate**, with the persistent buffer on **Amazon EFS**.

- **Why ECS Fargate:** it is a long-running process that owns its clock, which a precise interval requires. An ECS service replaces `restart: always`, with no instances or cluster to run.
- **Why EFS:** Fargate task storage is ephemeral. EFS keeps the buffer when the task is replaced or an availability zone fails. Since the buffer exists for when S3 is unreachable, it must be independent of S3.

Resulting decisions:

- **Notification:** the notification code has to change from saving to a database queue to sending a message to Amazon SQS, because SQS replaces the database queue. The retry of pending requests is kept, so that none is lost while SQS is unreachable.
- **Pending-item cache:** `diskcache` (SQLite) is assumed unsuitable for EFS, because SQLite locking and its write-ahead log are not reliable on network file systems. It will be replaced behind `src/infra/cache.py`, so the services do not change. The implementation is chosen during development.
- **Deployments:** they must not lose snapshots, and only one extractor may be active, because two would write the same file names and drain the same buffer. ECS runs the old and new tasks side by side, and the service ensures only one of them works. The mechanism is defined during development.
- **Networking:** the task uses a public IP in a public subnet, with no NAT Gateway, because the SPTrans API has no IP whitelist.

- **Log retention:** 90 days, set on the CloudWatch log group through Terraform (`retention_in_days`). Reason: it allows error trends to be seen over a few months, matches the 90-day retention of `trip_facts` and costs very little. Without this setting, logs never expire.

## Alternatives considered and discarded

- **EventBridge Scheduler + Lambda:** the invocation is asynchronous, with no guaranteed start time, and the minimum interval is 1 minute.
- **EC2:** we would have to provision, patch and monitor the virtual machine running the container, which is the maintenance work the migration aims to remove.
- **EKS:** it would add a Kubernetes cluster to operate, with a control plane costing about US$ 74 a month, just to run a single container.
- **Ephemeral task storage:** would reduce an existing guarantee.
- **EBS:** limited to one availability zone and not reattached automatically to a replacement task.

## Consequences

**Positive:**
- The service code stays almost unchanged.
- The buffer survives task replacement.
- JSON logs on `stdout` go to CloudWatch Logs with no change to the contract.

**Negative / Tradeoffs:**
- Four code changes to the service: the object storage client (MinIO to S3, confined to the `infra/` layer, with an IAM task role instead of static keys), notification through SQS, the cache replacement and the single-active-extractor control.
- Snapshots not taken while a failed task is being replaced are lost.
- Estimated cost in `us-east-1`: about US$ 15.91 a month: ECS task US$ 9.18, public IPv4 US$ 3.72, EFS US$ 1.20, SQS messages US$ 0.40, S3 US$ 1.16 and CloudWatch Logs US$ 0.25 (calculations below).

### ECS Fargate task cost calculation

Assumptions: one Linux x86 task with 0.25 vCPU and 0.5 GB, running 24 hours a day in a 31-day month (744 hours).

- vCPU: 0.25 x 744 h x US$ 0.04048 = US$ 7.53
- Memory: 0.5 GB x 744 h x US$ 0.004445 = US$ 1.65
- **Total: US$ 9.18 a month**

The task size has not been measured yet. Fargate prices come from third-party sources and are to be confirmed on the official AWS page.

### Public IPv4 cost calculation

- 1 address x 744 h x US$ 0.005 = **US$ 3.72 a month**

### EFS cost calculation

Assumptions: compression enabled (`DATA_COMPRESSION_ON_SAVE="true"`), average file of 300 KB, one file per minute, each file written once and read once, Elastic Throughput mode.

- Volume: 1,440 x 31 = 44,640 files a month x 300 KB = 13.4 GB
- Writes: 13.4 GB x US$ 0.06 = US$ 0.80
- Reads: 13.4 GB x US$ 0.03 = US$ 0.40
- Storage: files are removed after upload, so it is negligible. A full day without S3 accumulates 0.43 GB (at most US$ 0.13)
- **Total: about US$ 1.20 a month**

Cache entries and directory listings are not included. Prices come from third-party sources and are to be confirmed on the official AWS page.

### SQS messages cost calculation

Assumptions: FIFO queue between ingest and `transformlivedata`, one message per minute, smaller than 64 KB (one request each), no batching and no retries, US$ 0.50 per million requests.

- Messages: 1,440 x 31 = 44,640 a month
- Send by the ingest service: 44,640 requests
- Receive and delete by the consumer: 2 x 44,640 = 89,280 requests
- Polls of an empty queue by the consumer (worst case, 5 concurrent 20 s long polls): 5 x 3 x 44,640 = 669,600 requests
- **Total: 803,520 requests = US$ 0.40 a month**

The total is below the free tier of 1 million requests a month, which is shared by all queues and is therefore not deducted. The number of long polls depends on the consumer and has not been verified. Prices come from third-party sources.

### S3 cost calculation

Assumptions: raw layer on S3 Standard, one compressed file of 300 KB per minute, one PUT by ingest and one GET by the transformation per file.

- PUT: 44,640 x US$ 0.005 per 1,000 = US$ 0.22
- GET: 44,640 x US$ 0.0004 per 1,000 = US$ 0.02
- Storage: 3 months x 13.4 GB = 40.2 GB x US$ 0.023 = US$ 0.92
- **Total: US$ 1.16 a month, with 3 months of data**

Raw data is kept and moves to a colder storage class after about 90 days, to lower cost without losing the history. Backfill of older data is a manual process until automating it pays off, which is not expected. The calculation considers the 3 months in S3 Standard; the cost of older data is not included, as the class has not been chosen. Prices come from third-party sources.

### CloudWatch Logs cost calculation

Assumptions: Standard class, INFO level logs kept for 90 days, and 8,593 bytes in 24 lines per run, measured on a single run recorded in `extractloadlivedata.log`. Each event adds 26 bytes of billed overhead.

- Logs: 44,640 runs x 8,593 bytes = 0.38 GB
- Overhead: 44,640 x 24 x 26 bytes = 0.03 GB
- Ingestion: 0.41 GB x US$ 0.50 = US$ 0.21
- Storage: 3 months x 0.41 GB x US$ 0.03 = US$ 0.04
- **Total: US$ 0.25 a month**

Runs with failures and retries produce more logs. The 5 GB free tier is shared and is not deducted. Prices come from third-party sources.

### Total cost calculation

| Item | Monthly cost (US$) |
|---|---|
| ECS Fargate task | 9.18 |
| Public IPv4 | 3.72 |
| EFS | 1.20 |
| SQS messages | 0.40 |
| S3 (with 3 months of data) | 1.16 |
| CloudWatch Logs (with 3 months of logs) | 0.25 |
| **Total** | **15.91** |
