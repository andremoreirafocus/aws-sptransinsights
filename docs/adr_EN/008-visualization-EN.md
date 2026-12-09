# ADR-008: Visualization

**Date:** 2026-12-09  
**Status:** Proposed

## Context

Today the dashboards are served by a self-hosted Metabase, chosen in [legacy ADR 0012](../legacy/adr_EN/0012-power-bi-to-self-hosted-metabase-migration-EN.md). The `SPTrans Insights` dashboard has 14 cards and 5 filters, all written as SQL against the refined layer, and a live map of the fleet, which showed 11,197 vehicles in the documented screenshot. Metabase refreshes it every minute. The operational dashboards are in a separate Grafana, which reads Loki; they are outside this ADR.

In the new architecture the dashboards read from the refined database, which is private to the VPC.

**Requirements**
- An experience for business users: building and exploring without SQL, filtering and drilling into a dashboard.
- Live map of about 11,200 vehicles, refreshed every minute or two.
- Read the refined database over a private connection.
- The 14 cards and 5 filters of the current dashboard, with a minimal rewrite in the first release.

## Decision

Run **Metabase**, the tool used today, as a service on **Amazon ECS Fargate**, behind a load balancer.

This is an exception to the preference for managed services. Reasons:

- **Experience for business users:** it is the tool the users already know, and the managed alternatives that were compared do not match it for this audience.
- **Live map:** it already works with about 11,200 vehicles and a 1-minute refresh.
- **Minimal rewrite:** the cards, the filters, the 10 SQL files and the provisioning scripts carry over.
- **Cost and feasibility of the managed alternative:** its live map needs capacity pricing, which costs several times more, requires code of our own, and may not be available (see the comparison).

### Application database

Metabase keeps its own state, such as users, questions, dashboards and settings, in an application database. Today it is a separate PostgreSQL database, with its own user, in the same server as the analytical data.

Use a **separate managed PostgreSQL instance, `db.t4g.micro`**, for it. Reason: decoupling. The state of the visualization tool is independent of the data server, which makes life easier if the tool is migrated to another one, or even to Metabase Cloud, later.

| | Separate `db.t4g.micro` (chosen) | Same server as the refined database |
|---|---|---|
| Decoupling from the data | Independent: its own failures and upgrades | Shares the server, its failures and its upgrades |
| Migrating the visualization tool later, to another tool or to Metabase Cloud | The state is in its own instance, which can be kept, moved or removed without touching the data server | The state is inside the data server, and has to be extracted from it |
| Restoring the refined database | The state of Metabase is untouched | A restore to an earlier point also rolls back the dashboards and settings |
| Security | The administrative user of Metabase is on its own instance | A user with full rights on a database in the data server |
| Cost | About US$ 14 a month, estimated | None beyond its storage |
| Operation | A second managed instance | One server |

### Comparison of Metabase on ECS Fargate and Amazon Quick Sight

| | Metabase on ECS Fargate | Amazon Quick Sight |
|---|---|---|
| Managed service | No: we run it | Yes |
| Experience for business users | The tool in use today, with its dashboard, filters and map | Readers explore dashboards with drill-down and filtering; authors build their own analyses |
| Reading the private database | The service runs inside the VPC | Through a VPC connection, available only in the Enterprise Edition, with at least two subnets in different zones |
| Live map of about 11,200 vehicles | Works today with 11,197 vehicles | The AWS documentation states no limit on the points of a map; it has to be tested |
| Refresh every minute | Set once in the dashboard, as it is today | With direct query the data refreshes when a dashboard is opened. A timed refresh of an open dashboard is not documented, and AWS states that capacity pricing is required for programmatic refresh of dashboards. The Quick pricing FAQ says upgraded Reader licences do not include Reader capacity pricing, and does not say whether an account with them can still buy it |
| Rewrite | None | Datasets, cards, filters and the map |
| Operating work | An ECS service, a load balancer with a certificate, sign-in, upgrades and the backup of its application database | None |
| Application database | A separate managed PostgreSQL instance for its state | None to manage |
| Price model | Fixed, whatever the number of users | Per user: US$ 24 per author and US$ 3 per reader; capacity pricing for a live refresh, from US$ 250 a month; a possible account fee (see the notice) |
| Main risk | The operating work | The account fee after the waiver, capacity pricing for the live map, and no documented timed refresh |

> **Important notice:** Quick Sight may charge an account fee of US$ 250 a month, and even a proof of concept can incur it. On the Quick Sight pricing page it applies if the account has a Pro user, Q&A via topics or Dashboard Q&A enabled. The Quick plans page charges the fee to Essentials, Professional and Enterprise accounts, and says that Reader per-user licences are upgraded to Quick Essentials in regions where Quick is available; `us-east-1` is listed as supported. A post of October 26, 2026 on the AWS Quick Community, from the account `awsquick`, says that for accounts with only Author and Reader users the fee is waived through March 31, 2027, which implies that it may apply afterwards. The post is not documentation, and AWS does not state what happens after the waiver. This has to be confirmed with AWS before any account is created. The 30-day Enterprise trial waives the fee.

### Other candidates considered and discarded

- **Amazon Managed Grafana:** discarded due to possible issue related to the user experience for business users.
- **Power BI service:** the minimum refresh of a regular workspace is 30 minutes, which does not fit a live map.
- **Power BI Desktop:** the copies of the report file cannot be controlled, and every user would need access to the database.
- **Metabase Cloud:** the cost was judged too high.

## Consequences

**Positive:**
- The dashboard, the filters, the scripts and the live map carry over unchanged.
- Users keep the tool they know.
- The cost is fixed, with no per-user charge and no capacity pricing.
- The state of Metabase is decoupled from the data server, which eases a later migration of the visualization tool.

**Negative / Tradeoffs:**
- A second managed instance for the application database, about US$ 14 a month.
- It breaks the preference for managed services: we operate the service, the load balancer with its certificate, sign-in, upgrades and the backup of its application database.
- The provisioning scripts run on Docker today, and have to be adapted to the new environment.
- The refresh of the dashboard is a setting made once in its interface, not provisioned as code.

### Requirements for the estimate

The figures below are an estimate. This is the data it requires, to be obtained so that it can be reviewed:

| Required data | Value assumed | Origin |
|---|---|---|
| Task size | 1 vCPU and 2 GB, running 744 hours a month | Assumed; Metabase's real need is not measured |
| Fargate Linux/x86 price | US$ 0.000011244 per vCPU-second and US$ 0.000001235 per GB-second | AWS Fargate pricing page, example for US East (N. Virginia) |
| Load balancer price | US$ 0.0225 per hour and US$ 0.008 per LCU-hour | AWS load balancer pricing page, examples for US East (N. Virginia) |
| Load balancer capacity units | 1 LCU, all month | Assumed; not measured |
| Application database instance | `db.t4g.micro`, 744 hours a month, with 20 GB of storage | Assumed; not measured |
| Application database prices | US$ 0.016 per hour and US$ 0.115 per GB-month | Assumed; to be confirmed on the official AWS pages |
| Data transfer, logs and certificate | not included | Not estimated |
| Quick Sight authors and readers | 1 author and 4 readers | Assumed; not defined |
| Quick Sight prices | US$ 24 per author, US$ 3 per reader, US$ 250 for 500 sessions and US$ 0.50 for each additional one | AWS pricing pages; the region is a selector that was not read, so to be confirmed for `us-east-1` |
| Dashboard sessions with a live refresh | 1 screen open 8 hours a day, or around the clock | Assumed; a session is a 30-minute period |

### Cost calculation of Metabase on ECS Fargate

Month of 744 hours.

- Task vCPU: 1 x 744 h x US$ 0.04048 = US$ 30.12
- Task memory: 2 GB x 744 h x US$ 0.004446 = US$ 6.62
- Load balancer, hourly: 744 h x US$ 0.0225 = US$ 16.74
- Load balancer capacity: 1 LCU x 744 h x US$ 0.008 = US$ 5.95
- **Total: about US$ 59.4 a month**

### Cost calculation of the application database

- Instance: 744 h x US$ 0.016 = US$ 11.90
- Storage: 20 GB x US$ 0.115 = US$ 2.30
- **Total: about US$ 14.20 a month**

Metabase with its application database: about **US$ 73.6 a month**.

### Cost calculation of Quick Sight

| Case (US$ a month) | Calculation | Total |
|---|---|---|
| 1 author and 4 readers, without a live refresh | 24 + 4 x 3 | **36** |
| 1 author with capacity pricing, 1 screen open 8 hours a day | 24 + 250, as 16 sessions a day x 30 days = 480 sessions | **274** |
| 1 author with capacity pricing, 1 screen open around the clock | 24 + 250 + 940 x 0.50, as 48 x 30 = 1,440 sessions | **744** |

The readers are billed by session under capacity pricing, not per user. The US$ 250 account fee is not included, and it would be added if it applies.

## Open points

- Number of users, and whether any of them is the public.
- How users sign in to Metabase.
- Size of the task, to be measured with the real dashboard.
- The size of the application database, and its backup and restore.
- The domain and certificate of the load balancer.
- How the provisioning scripts are adapted, and how the dashboard refresh is set.
- The Metabase upgrade policy.
- Confirm the Quick Sight fee with AWS, if Quick Sight is reconsidered.

## References

- [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)
- [Elastic Load Balancing pricing (AWS)](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Quick Sight pricing (AWS)](https://aws.amazon.com/quick/quicksight/pricing/)
- [Quick pricing (AWS)](https://aws.amazon.com/quick/pricing/)
- [Quick Sight FAQs (AWS)](https://aws.amazon.com/quick/quicksight/faqs/)
- [Connecting Quick Sight to a VPC (AWS)](https://docs.aws.amazon.com/quick/latest/userguide/working-with-aws-vpc.html)
- [AWS Regions for Quick (AWS)](https://docs.aws.amazon.com/quick/latest/userguide/regions.html)
- [Amazon Quick introduces Quick Essentials (AWS)](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-quick-essentials/)
- [Every Reader Gets Professional Capabilities (AWS Quick Community, October 26, 2026)](https://community.amazonquick.com/t/every-reader-gets-professional-capabilities/53958)
- [Automatic page refresh in Power BI (Microsoft)](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-automatic-page-refresh)
