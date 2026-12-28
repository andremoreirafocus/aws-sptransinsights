# ADR-009: Observability

**Date:** 2026-12-09  
**Status:** Proposed

> **Work in progress:** the decisions below are proposals with their trade-offs, to be discussed one at a time. The points not yet discussed are in the open points. Two options were compared for alarms, dashboards and alert delivery: **option A, the CloudWatch solution**, and **option B, the Managed Grafana solution**. Option A was chosen.

## Context

Today observability is a stack of **Grafana, Loki, Promtail and Alertmanager**, with the Loki ruler evaluating the alert rules. It is based on structured logs, and works like this:

| Layer | What exists today |
|---|---|
| Logging contract | One JSON line per event on stdout: `timestamp`, `level`, `service`, `component`, `event`, `message`, and optionally `execution_id`, `correlation_id` (the logical date of the data), `status`, `error_type`, `error_message` and a `metadata` object. About 230 distinct event names in 7 components. A bridge turns the logs of third-party libraries into the same format |
| Lifecycle | Each pipeline emits `execution_started`, then `execution_finished` or `execution_aborted`, an `execution_phase_metrics` event with the duration of each phase, and `quality_report_metrics` with the domain numbers (acceptance rate, loss rate, freshness lag, gaps, drift) |
| Collection | Promtail reads the Docker logs and the Airflow task log files. Only 3 labels are indexed; the rest is parsed at query time |
| Dashboards | 7 dashboards with 75 panels, refreshed every 30 s for the continuous pipelines. All the metrics are derived from log fields at query time: 80 numeric fields and 21 event counts |
| Alerts | 16 rules evaluated every minute: 5 on failure events, 6 on metric thresholds (including one ratio), 4 on the absence of an event, and 1 on drift |
| Delivery | Alertmanager: critical alerts immediate and repeated every 30 minutes; warnings grouped and repeated every 12 hours; resolved notifications; subjects as `[CRITICAL][service] name`; by email |
| Artifacts | Quality reports, with a lineage section, are written to the metadata storage, independent of the logs |

**Findings about today's stack**
- The alert service is deprecated and no pipeline sends to it, so its cumulative warning rules (consecutive warnings, failed items over 24 hours) are already gone.
- The alert rules cover 5 of the 7 components: `gtfs` and `refinedsynctripdetails` have dashboards and no alerts.
- The ingest service has no alert for the absence of executions, although a missed snapshot cannot be recovered.
- Loki has no retention configured.
- The failure alert of `transformlivedata` lists events that its code does not emit, and those it does emit fire only on bad results, not on exceptions.
- The quality status of a run, `PASS`, `WARN` or `FAIL`, is written to the report and the logs, and nothing alerts on it.
- The backlog of requests waiting to be processed is not monitored.

**Requirements**
- Resilience and simplicity of the design, which weigh more than keeping every feature of today.
- A managed service.
- A minimal rewrite of the pipelines.
- The operational dashboards are for the engineers and on-call people of the platform, who sign in to the AWS account.
- The new architecture creates signals that did not exist, such as the age of the oldest message in a queue, the depth of a dead-letter queue and failed workflow executions, and they have to be monitored.

## Decision

### Logs

Keep the logging contract, extended only by two optional fields for the new architecture: the identifier of the message and its receive count. Every component writes its JSON lines to stdout, and **Amazon CloudWatch Logs** collects them.

Trade-offs:
- The service no longer chooses its own labels: the unit of selection becomes the log group of each component.
- The format of the logs of each compute service has to be checked, so that the JSON lines are kept as emitted and not wrapped.

This decision is common to both options. The cost of the logs is calculated in its own section, also common.

## Option A: CloudWatch solution

### Alarm signals

Obtain the metrics of the alarms from the **embedded metric format**: the log line carries the metric declaration, and CloudWatch creates the metric when the line arrives. Only the numbers that the alarms need are published, about 20 for the 16 rules.

Requirements:
- The pipelines publish their numbers by name, value and a neutral unit, and never know the format the platform uses to turn them into metrics. Only the logger knows that format, so a change of platform changes the logger and not the pipelines.
- The numbers are declared in a mapping, kept outside the code of the logger, that lists for each event the path of the value, the name of the metric, its unit and, when the metric must alarm, the alarm with its threshold and severity.

Condition: this decision holds only if the metrics can be produced without changing the existing log calls. The recommended way is an adapter in the logger that reads the mapping. If that cannot be done, the cost of the migration changes, and the decision has to be reviewed.

Trade-offs:
- The alarms read metrics instead of scanning the logs.
- A test can check every path in the mapping against a real event, so a renamed field is caught before release.
- The logger is a shared module, so its change reaches every pipeline.
- Some numbers, such as the acceptance rate, are not in the events today and have to be added.
- A metric is published only when its event is logged, so the absence rules still depend on how the alarm treats missing data.
- Moving to another platform replaces the adapter and leaves the pipelines as they are.

### Sources of the alarms

No component orchestrates the pipelines, so nothing knows by itself whether a run happened. The alarms therefore take their signals from two sources:
- **Failure and silence of a component** are detected from the signals that AWS publishes about it, such as the errors of a function, failed workflow executions, the age of the oldest message in a queue, the depth of a dead-letter queue and the absence of invocations. They do not depend on the code reporting its own failure.
- **The quality of the data** is detected from the numbers that the pipelines publish, because only the pipeline knows its acceptance and loss rates. A quality report that ends as `FAIL` raises an alert at once, and a `WARN` that repeats raises an alert for a sustained degradation.

A component that handles its own failure and reports success to the platform also publishes an event for that failure, because the platform cannot see it.

A snapshot can be saved and never processed without any component failing or going silent, and no orchestrator records that its run is missing. To handle this limitation, **processing anomalies** will be signalled by an alarm when, over a period, the snapshots processed fall short of the snapshots saved by more than a tolerance for the processing delay. The alarm does not establish that a snapshot was lost, so a person has to check. It adds no component.

### Reminders

An alarm that stays firing is notified again at regular intervals, because a pipeline that runs every minute builds up work for as long as it is down, and a missed notification for the ingest means positions that cannot be recovered. CloudWatch notifies only when an alarm changes state, so a small scheduled function sends, at each interval, **one summary notification** that lists every alarm still firing, to the same topic as the original alerts. One summary, and not one message per alarm, keeps a single failure that fires several alarms from producing several emails. The interval is an open point.

### Monitoring the alerting

The reminder function publishes a heartbeat metric each time it runs, and an alarm fires when the heartbeat is missing for longer than expected. That alarm is a native alarm, so it does not depend on the function it watches. The same treatment of missing data is what detects the silence of a component that stops writing metrics.

### Governance of the alarms

Each pipeline has a mapping of its metrics, kept as configuration, and every metric that must alarm says so in it. Three consumers read the same mapping: the logger, to publish the metrics; the provisioning of the infrastructure, to create the alarms; and an automation, to check that the alarms exist. The automation compares the metrics declared to alarm, and the components that exist, with the alarms that exist, and reports every gap: a declared alarm that is missing, an alarm that watches a metric that is not declared, and a component without its failure and silence alarms. The mapping is therefore the single place where it can be read which metrics exist and which of them alarm.

### Dashboards

Provide the dashboards as **CloudWatch dashboards over Logs Insights queries**, provisioned from Terraform, with no custom metric per panel.

Trade-offs:
- No extra service, licence or sign-in.
- Less flexible than the panels of Grafana, and with coarser refresh options.
- The queries have to be rewritten, from LogQL to the Logs Insights language.

### Alert delivery

Send the alarms to **notification topics by severity**, with email subscriptions. The change of state of an alarm replaces the resolved notification.

Trade-offs:
- The repeat of the notification is not native to the alarms, and is provided by a scheduled function that sends one summary of the alarms still firing.
- The grouping and the deduplication of Alertmanager are only partly replaced, by composite alarms.
- The subject `[CRITICAL][service] name` is only partly kept, through the name of the alarm.

### New alarms

Add the alarms that follow from the new architecture: absence of executions of the ingest service, age of the oldest message in the queues, depth of the dead-letter queues, failed workflow executions and processing behind the snapshots saved. The thresholds are open points.

### What stays

The quality reports and the lineage stay in the metadata storage as they are.

### Feature mapping

| Feature of today | Replacement | Gap |
|---|---|---|
| Failure and threshold rules | Metrics of the embedded metric format, and alarms | None |
| Ratio rule, the acceptance rate | The acceptance rate is published as a metric | None |
| Absence rules | Alarm that treats missing data as breaching | To be verified |
| Repeat of notifications | A scheduled function sends one summary of the alarms still firing | Not native, provided by a function |
| Grouping and deduplication | Composite alarms | Partial |
| Subject with severity and service | Name of the alarm | Partial |
| Refresh of 30 s | Refresh options of the dashboards | Minor, to be verified |
| Log stream and recent failures panels | Logs Insights table widgets | None |
| Trace by `execution_id` across pipelines | Logs Insights over several log groups | None |
| Docker and Airflow log collection | Not needed | The components disappear |

### Consequences of option A

**Positive:**
- The pipelines keep their log calls, and the logger gains an adapter that publishes the metrics.
- The alarms and the dashboards are code, versioned in Terraform.
- Nothing to run: no Loki, no Promtail, no Alertmanager.
- The alert coverage grows, as the new alarms cover the gaps found in today's stack.

**Negative / Tradeoffs:**
- The repeat is not native, so a function is built, and the grouping and the subject are partial in the alert delivery.
- The 75 panels and the 16 rules have to be rewritten.
- The dashboards are less flexible than the ones of Grafana.

### Cost of option A

Month of 30 days. The free tiers are shared and are not deducted. Prices to be confirmed on the AWS pricing pages.

| Item | Calculation | US$ a month |
|---|---|---|
| Custom metrics of the embedded metric format | 20 x US$ 0.30 | 6.00 |
| Alarms | 30 x US$ 0.10 | 3.00 |
| Dashboards | 7 x US$ 3.00 | 21.00 |
| Logs Insights queries of the dashboards | 7 dashboards x 8 queries x 1.6 MB x 60 refreshes an hour x 1 hour a day x 30 days = 161 GB x US$ 0.005 | 0.81 |
| Notifications by email | Within the free allowance | 0.00 |
| **Total of option A** | | **30.81** |

With the logs, common to both options, the total is **US$ 31.91 a month**.

The reminder function, its schedule and the heartbeat alarm are not in the estimate.

## Option B: Managed Grafana solution

Provide the dashboards and the alerts with **Amazon Managed Grafana**, over the same CloudWatch Logs of the Logs decision. Nothing changes in the pipelines or in the logging contract.

### Dashboards

Provide the dashboards in Grafana, with the CloudWatch data source, for the Logs Insights queries and the metrics. The panel types of today's dashboards, time series, stat and logs, exist in Grafana, so the 75 panels keep their layout, their units and the refresh of 30 s. Only the queries are rewritten, from LogQL to the Logs Insights language.

Trade-offs:
- A workspace to set up, a licence per user, and a sign-in method.
- The queries have to be rewritten.

### Alerts

Provide the alert rules in Grafana, evaluated every minute **directly on Logs Insights queries**, with no metric filters. AWS documents that CloudWatch Logs queries that return numeric data, for example with the stats command, support alerting. Notification policies route the alerts by severity to contact points of type Amazon SNS, which AWS documents, with email subscriptions. Email is not listed as a type of contact point, so it goes through the subscriptions of SNS. The policies provide nested routing, grouping settings (group wait, 30 seconds by default, and group interval, 5 minutes by default) and a repeat interval, 4 hours by default. AWS documents these defaults on the pages of version 12 of Grafana only, so the workspace has to use that version.

Trade-offs:
- Each evaluation runs a query on the logs, so it has a scan cost and depends on the query service.
- Alert rules support only fixed relative time ranges, according to AWS.
- A workspace allows 100 alert rules, according to AWS, and the quota cannot be adjusted. AWS does not say whether it counts the rules or their instances, so the 20 rules and the new ones may or may not fit.
- The absence rules use the no-data setting of the rule, which AWS documents with the options No Data, Alerting and OK. That a no-data state sends a notification is implied by the documentation and not stated.
- AWS does not state the minimum evaluation interval of a rule, nor the units of the repeat interval.

### Provisioning as code

Provision the dashboards and the rules through the Grafana API, from Terraform with the Grafana provider and a service account token. AWS documents the service account tokens, and one AWS example sets the token to expire after 2 hours, so the pipeline has to create tokens at run time.

Trade-offs:
- The dashboards and the rules are not native AWS resources in Terraform.
- Today's provisioning from mounted files does not exist.

### New alarms

The same new alarms of option A, as Grafana alert rules over the native metrics of the queues and the workflows, which the CloudWatch data source reads.

### What stays

The quality reports and the lineage stay in the metadata storage as they are.

### Feature mapping

| Feature of today | Replacement | Gap |
|---|---|---|
| Failure and threshold rules | Alert rules on Logs Insights queries | None |
| Ratio rule, the acceptance rate | Math expression on two queries | None |
| Absence rules | Rule with the no-data state set to Alerting | None; that it notifies is implied by the documentation |
| Repeat of notifications | Repeat interval of the notification policy, 4 hours by default, in version 12 | None; the units of the interval are not stated |
| Grouping and deduplication | Grouping of the notification policies, in version 12 | None |
| Subject with severity and service | Notification templates change the title, the message and the format | Not documented for the contact point of type SNS; to be tested |
| Resolved notifications | Resolved messages of the contact points, which can be disabled | None, documented for version 12 |
| Refresh of 30 s | Refresh of the dashboard | None |
| Log stream and recent failures panels | Logs panels with Logs Insights | None |
| Trace by `execution_id` across pipelines | Logs Insights over several log groups | None |
| Docker and Airflow log collection | Not needed | The components disappear |

### Reasons Managed Grafana could be better

- **It closes the gaps of the alert delivery of option A:** repeat interval, grouping and nested routing by severity are what Alertmanager does today, and AWS documents them for the notification policies of version 12.
- **It removes the metrics and the adapter:** the rules query the logs directly, so there are no custom metrics and no change to the logger. The paths of the fields remain a contract.
- **It keeps the presentation of the dashboards:** it is the tool of today, so the 75 panels are not redrawn, only their queries are rewritten, with richer panels and a refresh of 30 s.
- **One place for dashboards and alerts:** the same tool shows the logs and the metrics of the other services, through the CloudWatch data source.
- **A lower cost in the estimate:** the licences of a few operators cost less than the dashboards beyond the free ones.

### Reasons it could be worse

- **A licence and a sign-in per user**, and a workspace to set up and keep.
- **The alert evaluation depends on the workspace and on the query service**, while CloudWatch alarms are native to the metrics.
- **Terraform through a short-lived token**, and not with native AWS resources.
- **Limits:** fixed relative time ranges in the rules and 100 rules per workspace.
- **The documentation of the alerting defaults is of version 12 only**, so the workspace has to use that version, and the subject of the SNS notification and the evaluation interval are not documented.

### Consequences of option B

**Positive:**
- The pipelines and the logging contract do not change.
- The delivery of the alerts keeps the repeat, the grouping and the routing of today.
- The panels of the dashboards are reused, with new queries.
- Nothing to run: no Loki, no Promtail, no Alertmanager.

**Negative / Tradeoffs:**
- A licence per user, a workspace and a sign-in to set up.
- The 75 panels and the 16 rules have to get new queries.
- The provisioning as code goes through an API and a token.

### Cost of option B

Month of 30 days. Prices to be confirmed on the AWS pricing pages.

| Item | Calculation | US$ a month |
|---|---|---|
| Licences, 1 editor | 1 x US$ 9 | 9.00 |
| Licences, 1 editor and 2 viewers | 9 + 2 x US$ 5 | 19.00 |
| Logs Insights queries of the dashboards | 7 dashboards x 8 queries x 1.6 MB x 120 refreshes an hour x 1 hour a day x 30 days = 323 GB x US$ 0.005 | 1.61 |
| Logs Insights queries of the alert rules | 30 rules x 43,200 evaluations x 0.4 MB = 518 GB x US$ 0.005 | 2.59 |
| Notifications by email | Within the free allowance | 0.00 |
| **Total of option B** | 1 editor, or 1 editor and 2 viewers | **13.20 or 23.20** |

With the logs, common to both options, the total is **US$ 14.30 or US$ 24.30 a month**.

## Comparison of the options

| | Option A: CloudWatch solution | Option B: Managed Grafana solution |
|---|---|---|
| Layers between the logs and the alert | Metrics published by the logger, and alarms | The rule queries the logs directly |
| Custom metrics | About 20 | None |
| Change to the code | An adapter in the shared logger and a few numbers added to the events | None |
| Repeat of notifications | A scheduled function that sends one summary | Repeat interval of the policies, 4 hours by default, in version 12 |
| Grouping and deduplication | Partial, with composite alarms | Grouping of the policies, in version 12 |
| Subject of the notification | Partial, through the name of the alarm | Templates; not documented for the SNS contact point |
| Silencing during maintenance | Alarm mute rules: one-time or recurring, up to 100 alarms per rule; the alarms keep being evaluated, and the muted actions are triggered again at the end if the alarm is still firing | Silences matched by label, and mute timings in the notification policies |
| Seeing what is firing now | The list of alarms filtered by state | The view of the alert rules and their instances |
| Rules in one place | An alarm for each metric, declared with it in the metrics declaration | One rule that queries the logs |
| Dashboards | Less flexible, coarser refresh | Richer panels, refresh of 30 s |
| Rework of the dashboards | Redrawn as widgets, with new queries | Same panel types, new queries |
| As code | Native Terraform resources | Terraform with the Grafana provider and a short-lived token |
| Sign-in of the viewers | AWS credentials with CloudWatch permissions | IAM Identity Center or a SAML provider, into the workspace |
| What a viewer can reach | What the AWS permissions allow, so the policy has to be kept narrow; limiting it to one dashboard is not verified | Only the workspace, with the roles Admin, Editor and Viewer and permissions by dashboard and folder |
| Cost for each viewer | None | A licence per user |
| Sharing outside the team | Up to five people by email for each dashboard, single sign-on for all dashboards, or a public link | Public snapshots with the queries removed; anonymous access not confirmed |
| Failure domain of the alerts | Native alarms on metrics | Evaluation in the workspace, over the query service |
| Limits | Not checked | 100 rules per workspace and fixed relative time ranges |
| Cost without the logs, in the estimate | US$ 30.81 a month | US$ 13.20 or US$ 23.20 a month |
| Cost with the logs, in the estimate | US$ 31.91 a month | US$ 14.30 or US$ 24.30 a month |
| What has to be verified | Missing data as breaching, refresh options | The subject of the SNS notification, the evaluation interval, the meaning of the quota of 100 |

How the comparison reads:
- Option A is the more native: everything is an AWS resource with AWS permissions, and nothing is added to run, but it has no native repeat and only part of the grouping and the subject of the alerts, and its dashboards cost per dashboard. Since February 2026 it has alarm mute rules, which give it an equivalent of the silencing of option B.
- On access, option A is the stronger for the audience of the operational dashboards, who already sign in to the AWS account: option B would add a licence per person, a sign-in method and the assignment of roles, with no benefit for this audience.
- Option B keeps the alert delivery of today and the look of the dashboards, and costs less in the estimate, but adds a workspace, a licence per user, a sign-in and a token for the provisioning, and its alert rules depend on a query for each evaluation.
- The estimate of the dashboards, in both options, rests on assumptions not yet measured, and the free tiers of CloudWatch are not deducted.

## Decision between the options

Option A, the CloudWatch solution, is chosen. The criteria that weigh most are resilience and simplicity: the fewest parts to run, and alerts decided by AWS itself without depending on a workspace or on log queries.

What is gained:
- No extra service to run: no workspace, licences, sign-in method or token, only a small scheduled function.
- The alerts are alarms on metrics evaluated by AWS, independent of a workspace.
- The audience already signs in to the AWS account.
- The alarms and dashboards are native Terraform resources.
- The alarms read metrics and do not scan the logs.

What is lost, compared with option B:
- The grouping of notifications is partial, with composite alarms.
- The subject of the notification is partial, through the name of the alarm.
- The dashboard panels are less flexible, and the refresh options are to be verified.
- The repeat of notifications is not native, so a small scheduled function has to be built.
- The monthly cost is higher in the estimate.
- The shared logger changes, with an adapter and a mapping of the metrics.

## Alternatives considered and discarded

- **Loki, Promtail and Grafana run by us:** against the preference for managed services, and the logs of the managed compute services cannot be collected from Docker.

## Requirements for the estimate

The figures below are an estimate. This is the data it requires, to be obtained so that it can be reviewed:

| Required data | Value assumed | Origin |
|---|---|---|
| Log volume per run, `transformlivedata` | about 27 KB | Local logs, 25 runs |
| Log volume per run, `refinedtripfacts` | about 8.4 KB | Local logs, only 3 runs |
| Log volume per run, `updatelatestpositions` | about 6.5 KB of JSON events | Local logs, only 3 runs |
| Log volume per run, `gtfs` | about 41 KB | Local logs, 4 runs |
| Runs a month of the continuous pipelines | 44,640, one a minute | Assumed |
| Log volume, ingest and stateful pipelines | not repeated | Estimated in their own ADRs |
| Metrics of the embedded metric format, option A | about 20 | Count of the 16 rules and the new alarms |
| Alarms, option A | 30: about 20 of the rules, plus 10 new | Count of the rules; the new ones are assumed |
| Alert rules, option B | 30, evaluated every minute | The same count as the alarms |
| Dashboards | 7 | Count of the dashboards |
| Queries of a dashboard | 8 | Assumed, from the panels of today |
| Data scanned by a query of a dashboard | 1.6 MB, one hour of the busiest component | Derived from the 27 KB per run |
| Use of a dashboard | open 1 hour a day | Assumed |
| Refresh of a dashboard | 1 minute in option A, 30 seconds in option B | Assumed; the options of CloudWatch are to be verified |
| Data scanned by an alert evaluation | 0.4 MB | Assumed, for windows of 5 to 60 minutes of one component |
| Users of the Grafana workspace | 1 editor, or 1 editor and 2 viewers | Assumed; not defined |
| Prices of CloudWatch | US$ 0.50 per GB ingested, US$ 0.03 per GB-month stored, US$ 0.30 per metric, US$ 0.10 per alarm, US$ 3.00 per dashboard, US$ 0.005 per GB scanned | Assumed; to be confirmed on the AWS pricing pages |
| Prices of Managed Grafana | US$ 9 per editor and US$ 5 per viewer | AWS pricing page; the region is a selector that was not read, so to be confirmed for `us-east-1` |
| Retention of the logs | 3 months | Assumed |

The free tiers are shared and are not deducted.

### Cost of the logs, common to both options

- Volume a month: 44,640 x (27 KB + 8.4 KB + 6.5 KB) + 31 x 41 KB = 1.87 GB
- Ingestion: 1.87 GB x US$ 0.50 = US$ 0.94
- Storage: 3 months x 1.87 GB x US$ 0.03 = US$ 0.17
- **Total: US$ 1.10 a month**, for the four components with a measured volume.

The costs of each option are in their own sections.

## Open points

- The interval of the summary notification, and whether it differs by severity: today the critical alerts repeat every 30 minutes and the warnings every 12 hours.
- The thresholds of the new alarms.
- The observability of the local development environment, which runs on Docker today.
- How an alarm treats the absence of data, and how the subject of the notification is built. Both to be verified in the AWS documentation.
- The format of the logs of each compute service, so that the JSON lines are not wrapped.
- The refresh options of the dashboards.
- Who receives the notifications, and the retention of the logs.
- The two optional fields added to the contract, the message identifier and the receive count.
- Option B: the use of version 12 of Grafana in the workspace, the units of the repeat interval, the subject of the SNS notification, the evaluation interval of one minute and the meaning of the quota of 100 rules.
- Option B: the ratio rule, as the documentation shows comparisons with Math expressions and not a division.
- Silencing alerts, for example during maintenance, and seeing the alerts currently firing: provided by Alertmanager today, and both options offer an equivalent, shown in the comparison; the details of each are to be verified.
- The history of changes to the alert rules in each option, and how long CloudWatch keeps the history of the states of an alarm: the only figure found, 14 days, comes from older sources, and nothing was found for Grafana.
- Alerts that carry an explanation of their impact, as the rules of today do: whether it is kept in each option.
- The read-only permissions of the on-call people for the dashboards, so that viewing them does not give more access than the work requires.
- Option B: how users sign in to the workspace, and who is an editor or a viewer.
- Option B: the creation of the service account token in the pipeline of Terraform.

## References

- [CloudWatch embedded metric format specification (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html)
- [CloudWatch Logs: supported logs and discovered fields (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_AnalyzeLogData-discoverable-fields.html)
- [Available CloudWatch metrics for Amazon SQS (AWS)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [Creating alarms for dead-letter queues (AWS)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html)
- [Monitoring Step Functions with CloudWatch metrics (AWS)](https://docs.aws.amazon.com/step-functions/latest/dg/procedure-cw-metrics.html)
- [Amazon Managed Grafana pricing (AWS)](https://aws.amazon.com/grafana/pricing/)
- [Amazon Managed Grafana quotas (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/AMG_quotas.html)
- [Contact points of Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v10-alerting-explore-contacts.html)
- [Notification policies of Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-configure-notification-policies.html)
- [CloudWatch Logs query editor in Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/CloudWatch-using-the-logs-query-editor.html)
- [Grafana managed alert rules in Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v10-alerting-configure-grafanamanaged.html)
- [Notifications and templates of Amazon Managed Grafana, version 12 (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-manage-notifications.html)
- [Contact points of Amazon Managed Grafana, version 12 (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-configure-contactpoints.html)
- [Grafana managed alert rules, version 12 (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-configure-grafanamanaged.html)
- [Service accounts in Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v10-service-accounts.html)
- [Grafana provider for Terraform](https://registry.terraform.io/providers/grafana/grafana/latest/docs)
- [Alarm mute rules of Amazon CloudWatch (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-mute-rules.html)
- [Announcement of the alarm mute rules of Amazon CloudWatch (AWS)](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-cloudwatch-alarm-muting-rules)
- [Silences of Amazon Managed Grafana, version 12 (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/v12-alerting-silences.html)
- [DescribeAlarmHistory of Amazon CloudWatch (AWS)](https://docs.aws.amazon.com/goto/WebAPI/monitoring/DescribeAlarmHistory)
- [Sharing CloudWatch dashboards (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-dashboard-sharing.html)
- [User roles of Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/Grafana-user-roles.html)
- [SAML authentication in Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/authentication-in-AMG-SAML.html)
- [Dashboard and folder permissions of Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/dashboard-and-folder-permissions.html)
- [Sharing a dashboard in Amazon Managed Grafana (AWS)](https://docs.aws.amazon.com/grafana/latest/userguide/share-a-dashboard.html)
