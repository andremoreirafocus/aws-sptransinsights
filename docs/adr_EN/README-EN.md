# Architectural Decision Records (ADRs)

An ADR documents a significant architectural decision: the context that motivated it, what was decided, the alternatives that were rejected, and the resulting consequences, both positive and negative.

The goal is not to justify choices after the fact, but to record the reasoning at the moment of the decision so future collaborators understand *why* the code is the way it is, not just *what* it does.

## How to use

- Each ADR is immutable after it is accepted. If a decision is revised, a new ADR supersedes the previous one and the older ADR should be marked as `Superseded by ADR-XXX`.
- To propose a new decision, create a file following the pattern `NNN-title-in-kebab-case-EN.md` with status `Proposed`, following the structure of the existing ADRs.
- Number sequentially from the next available identifier.

---

## Decision index

| ADR | Title | Status |
|-----|-------|--------|
| [ADR-001](./001-aws-as-platform-and-terraform-EN.md) | AWS as the platform and Terraform for infrastructure as code | Proposed |
| [ADR-002](./002-ingest-service-on-ecs-fargate-with-buffer-on-efs-EN.md) | Ingest service on ECS Fargate with buffer on EFS | Proposed |
| [ADR-003](./003-continuous-stateless-pipelines-choreography-and-processing-EN.md) | Continuous stateless pipelines choreography and processing | Proposed |
| [ADR-004](./004-stateful-pipeline-refinedfinishedtrips-EN.md) | Stateful pipeline `refinedfinishedtrips` on ECS with SQS as input and output | Proposed |
| [ADR-005](./005-gtfs-ingest-and-processing-EN.md) | GTFS ingest and processing pipelines | Proposed |
| [ADR-006](./006-trusted-layer-storage-for-the-bus-positions-EN.md) | Trusted layer storage for the bus positions | Proposed |
| [ADR-007](./007-refined-layer-storage-EN.md) | Refined layer storage | Proposed |
| [ADR-008](./008-visualization-EN.md) | Visualization | Proposed |
| [ADR-009](./009-observability-EN.md) | Observability | Proposed |
| [ADR-010](./010-environments-and-deployment-EN.md) | Environments and deployment | Proposed |
