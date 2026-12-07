# ADR-001: AWS as the platform and Terraform for infrastructure as code

**Date:** 2026-12-07  
**Status:** Accepted

## Context

Today the platform runs on Docker Compose, and the project itself operates every component (orchestrator, object storage, database, BI and observability). The legacy ADRs already anticipated an evolution to AWS.

## Decision

Migrate the platform to **AWS**, with all infrastructure defined in **Terraform**.

- **Why AWS:** it offers managed services for the components we operate today, which reduces maintenance work.
- **Why Terraform:** infrastructure is declarative, versioned with the code and reviewable before being applied (`plan`), with modules reused across environments.

Guidelines for the other migration decisions:

- Prefer managed services.
- Consider cost in every choice.
- Minimize software rewrite in the first release.
- Do not reduce any current guarantee against data loss.

Region: **`us-east-1`**, for cost.

## Alternatives considered and discarded

- **Staying self-hosted:** keeps all the operating work with us.
- **Another cloud provider:** not evaluated in detail; the legacy ADRs already pointed to AWS.
- **CloudFormation:** specific to AWS and more verbose.
- **AWS CDK:** adds a programming layer to generate CloudFormation.
- **Manual creation in the console:** neither reproducible nor reviewable.
- **Region `sa-east-1`:** lower latency to SPTrans, but higher prices.

## Consequences

**Positive:**
- Fewer components to operate and upgrade.
- Reproducible environments.

**Negative / Tradeoffs:**
- Dependency on AWS-specific services.
- Recurring monthly cost.
- Higher latency to the SPTrans API than from `sa-east-1`.
- Terraform state has to be stored and protected.
