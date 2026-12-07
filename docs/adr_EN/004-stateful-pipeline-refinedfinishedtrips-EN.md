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

## Open points

- The details of this pipeline will be revisited later, including its backfill and failure handling.
