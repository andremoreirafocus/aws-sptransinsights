# Implementation draft plan

**Date:** 2026-12-28  
**Status:** Draft, high level

The order follows the data dependencies. The legacy platform keeps running until the last phase. The decisions behind each phase are in the [ADRs](./adr_EN/README-EN.md).

## Phases

| # | Phase | Scope | Done when |
|---|---|---|---|
| 1 | **Foundation** | Dev and prod accounts, Terraform, common ECR, GitHub Actions pipeline, public repository after the secret check | A trivial release reaches prod with approval, and can be rolled back |
| 2 | **GTFS** | GTFS workflow with history, up to `trip_details` in trusted | `trip_details` matches legacy |
| 3 | **Ingest** | Ingest service on ECS with its buffer, raw layer on S3, first alarms | AWS captures the same snapshots as legacy over several days |
| 4 | **Positions** | Queues, `transformlivedata`, trusted layer, daily compaction of the position Parquet files | Counts and samples reconcile with legacy, and backfill works |
| 5 | **Refined** | Refined database, `refinedsynctripdetails` added to the GTFS workflow, `updatelatestpositions` | Refined trip details and latest positions match legacy |
| 6 | **Trips** | `refinedfinishedtrips`, then `refinedtripfacts` | Trips and facts reconcile with legacy |
| 7 | **Dashboards** | Metabase and its provisioning | Users see the same answers as today |
| 8 | **Cutover** | Historical data moved, parallel run, switch, legacy kept for a while, then removed | Agreed results over an agreed period, with a way back |

Observability is not a phase of its own: each phase ships with its alarms and dashboards.

The compaction blocks nothing in phase 4, so it can move later, but it has to be in place before the cutover.

## To be settled along the way

| # | What | Before which phase |
|---|---|---|
| 1 | ADR for data migration and cutover, at least in outline | Phase 2, the first phase compared with legacy |
| 2 | Revisit of the `refinedfinishedtrips` algorithm ([ADR-004](./adr_EN/004-stateful-pipeline-refinedfinishedtrips-EN.md)) | Phase 6 |
