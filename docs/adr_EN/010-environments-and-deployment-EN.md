# ADR-010: Environments and deployment

**Date:** 2026-12-28  
**Status:** Proposed

## Context

Today all development happens in `dags-dev/`, and a script promotes a pipeline to `airflow/dags/` after it passes lint, a security scan and tests ([legacy ADR-0008](../legacy/adr_EN/0008-pipeline-promotion-workflow-EN.md)). The microservices are redeployed by a script that builds and restarts them.

In AWS there is no `airflow/dags/`. The separation between development and production, and the way a version reaches production, have to be provided in another way.

Some resources are billed by the hour, such as the database and the load balancer, so a second environment can pay for them twice.

## Decision

### Separate accounts

Development and production run in **separate AWS accounts**, both defined by the same Terraform code.

- **Why separate accounts:** a mistake in development cannot touch the data or the permissions of production.
- **Why the same code:** development does not drift from production.

### Cost of the development environment

The resources billed by the hour run in development only when needed.

| # | Component | In development |
|---|---|---|
| 1 | Refined database | **Aurora Serverless v2**, with a minimum capacity of zero, so that it pauses when idle. Same engine as in production ([ADR-007](./007-refined-layer-storage-EN.md)) |
| 2 | Dashboard service and its application database ([ADR-008](./008-visualization-EN.md)) | Run only when needed |
| 3 | Load balancer of the dashboard service | The same as in production, created with Terraform only when needed. The certificate and the DNS zone are permanent, so the address does not change |

**Condition:** the refined database pauses only when nothing is connected to it, so the ingest, the pipelines and the dashboard service of development do not run all the time.

### Release

A version is **built once** and validated in development. **Terraform** then deploys to production that same image, with the configuration and the infrastructure that were tested with it.

Both accounts use a **common ECR**, so the image that runs in production is the one that ran in development, with no copy and no second build. What differs between development and production is the **version of the image** that each one runs, and promoting is pointing production to the version validated in development.

The changes to database tables and to dashboards are part of the release.

- **Why built once:** what runs in production is what was tested.
- **Why together:** a new image may expect a new configuration or a new resource, and updating only the image would fail in production after working in development.

### Deployment pipeline

An automated pipeline on **GitHub Actions** runs the release:

1. Lint, security scan and tests.
2. Build of the image.
3. Deployment to development with Terraform.
4. **Manual approval.**
5. Deployment to production with Terraform.

A version is validated, and can go to production, only when it has passed **all the phases** of the pipeline that come before. A failed phase stops the release.

The repository is **public**, so that the manual approval built into GitHub Actions is available without an Enterprise plan.

The pipeline reaches AWS with short-lived credentials, with no stored keys.

- **Why automated:** it keeps the quality gate of today.
- **Why manual approval:** nothing reaches production without a person's decision.
- **Why GitHub Actions:** it runs where the code is and needs little setup.

### Rollback

A release is rolled back by **pointing production back to the previous release**: a job of the pipeline applies, with Terraform, the last good version, without building or testing it again, and with manual approval. The image, the configuration and the infrastructure go back together.

- **Why:** that version has already passed every phase, so building it again only adds delay while production is failing.

**Conditions:**
- The previous images are kept in the common ECR.
- Database changes are compatible with the previous version, because going back to an older image does not undo a change to a table.

## Alternatives considered and discarded

- **A private repository, with the production deployment started by hand:** anyone with write access could start it, with no approval step.
- **Rolling back by reverting the code and running the whole pipeline again:** it takes a full run while production is failing.
- **No rollback, only fixing forward:** production stays broken while the fix is written.
- **One account, with the environments separated by names:** the separation would depend on every permission being written correctly.
- **AWS CodePipeline with CodeBuild:** it keeps permissions and approval inside AWS, but it is more infrastructure to define and maintain.
- **A provisioned database in development:** billed while idle.
- **Stopping the resources on a schedule:** AWS starts a stopped Aurora cluster again after seven days, and a load balancer cannot be stopped.
- **A tunnel to the dashboard service instead of a load balancer in development:** the load balancer and its rules would not be tested before production.

## Consequences

**Positive:**
- A mistake in development does not reach production.
- A release is reproducible: the same image, configuration and infrastructure.
- The hourly resources of development are paid only while in use.

**Negative / Tradeoffs:**
- A second account to set up and maintain.
- The sizing and the performance of the database are not tested in development.
- Someone has to remove the resources created on demand, or they keep being billed.
- The deployment depends on a service outside AWS, which holds permission to deploy to both accounts.
- The code, the pipeline and the history of the repository are visible to everyone, so no secret can be in any of them.

No cost estimate was made.

## Open points

This point will be addressed during the implementation.

- How the database and dashboard changes of a release are applied.

## References

- [Managing environments for deployment (GitHub)](https://docs.github.com/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [Scaling to zero capacity with automatic pause and resume (Aurora)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)
- [Stopping and starting an Aurora DB cluster (AWS)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-cluster-stop-start.html)
