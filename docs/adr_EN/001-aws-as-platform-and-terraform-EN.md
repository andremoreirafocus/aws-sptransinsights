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

Terraform backend: **Amazon S3**, with state locking. Reason: remote, durable and managed state, and locking prevents two simultaneous applies.

Cross-cutting services, used by all components:

| Service | Use | Reason |
|---|---|---|
| SSM Parameter Store | Non-sensitive configuration, including schemas and expectation suites | Central, managed configuration that can change without redeployment |
| Secrets Manager | Credentials and tokens | Secrets kept out of files and images, with rotation support |
| IAM roles | Permissions of each task and function | No long-lived keys to store or rotate |
| CloudWatch Logs | Logs of all components, kept for 90 days | Managed collection of the JSON logs on `stdout` |
| ECR | Container images | Managed registry with access controlled by IAM |

## Alternatives considered and discarded

- **Staying self-hosted:** keeps all the operating work with us.
- **Another cloud provider:** not evaluated in detail; the legacy ADRs already pointed to AWS.
- **CloudFormation:** specific to AWS and more verbose.
- **AWS CDK:** adds a programming layer to generate CloudFormation.
- **Manual creation in the console:** neither reproducible nor reviewable.
- **Local Terraform state:** tied to one machine, with no locking, and can be lost.
- **Region `sa-east-1`:** lower latency to SPTrans, but higher prices.
- **`.env` files and Airflow Variables and Connections for configuration:** the former spread secrets across files; the latter no longer exist without Airflow.

## Consequences

**Positive:**
- Fewer components to operate and upgrade.
- Reproducible environments.

**Negative / Tradeoffs:**
- Dependency on AWS-specific services.
- Recurring monthly cost.
- Higher latency to the SPTrans API than from `sa-east-1`.
- Terraform state can contain sensitive data, so access to the bucket must be restricted. The bucket must exist before the backend is first used.
- `pipeline_configurator` needs a new loader for Parameter Store and Secrets Manager.
- A standard parameter holds up to 4 KB. The two largest `transformlivedata` files fit only when minified (2.0 KB and 3.4 KB).
