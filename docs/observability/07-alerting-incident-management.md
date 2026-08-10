# Alerting and Incident Management

## Short Interview Answer

Alerting detects conditions that need human or automated action. Incident management coordinates the response when something affects users, revenue, security, or reliability.

PagerDuty, Opsgenie, Incident.io, FireHydrant, Squadcast, and similar tools help with on-call schedules, escalation policies, incident workflows, notifications, and post-incident learning.

## Alert vs Incident

An alert is a signal.

An incident is a managed event where service reliability, customer experience, security, or business operations are at risk.

Not every alert should become an incident. Not every incident starts from an alert.

## Good Alerts

A good alert is:

- Actionable
- Urgent
- Owned by a team
- Routed correctly
- Supported by a runbook
- Based on user impact or strong leading indicators
- Tuned to avoid noise

Poor alert:

> CPU is 80% for 1 minute.

Better alert:

> Checkout success rate has dropped below SLO for 10 minutes and error-budget burn is high.

## Symptoms vs Causes

Page on symptoms. Diagnose with causes.

Symptoms:

- High 5xx rate
- High checkout failure rate
- Login unavailable
- P99 latency above SLO
- Queue processing delayed beyond user promise

Causes:

- CPU high
- Disk nearly full
- Cache hit rate low
- Database connections exhausted
- Thread pool saturated

Cause-based alerts can be useful when they reliably predict impact, but too many cause alerts create noise.

## SLO-Based Alerting

SLO alerts focus on error-budget burn.

Example:

- Fast burn alert: serious issue, page immediately.
- Slow burn alert: gradual reliability problem, ticket or lower urgency.

Benefits:

- Tied to user impact.
- Reduces noise.
- Aligns reliability with business priorities.
- Helps decide whether to slow feature work.

## Alert Routing

Routing should answer:

- Which service owns this alert?
- Who is on call?
- Is this production, staging, or development?
- Is this customer-impacting?
- What severity is it?
- Which runbook should be used?

Common routing labels:

- service
- team
- environment
- severity
- region
- product_area

## PagerDuty

PagerDuty is a widely used incident response and on-call management platform.

Common features:

- On-call schedules
- Escalation policies
- Alert deduplication
- Incident creation
- Service ownership
- Notification rules
- Maintenance windows
- Integrations with monitoring tools
- Incident analytics

Typical flow:

```mermaid
flowchart LR
  Monitor[Monitoring_Tool] --> Alert[Alert]
  Alert --> PagerDuty[PagerDuty]
  PagerDuty --> Primary[Primary_On_Call]
  Primary -->|"No_Response"| Secondary[Secondary_On_Call]
  Primary --> Incident[Incident_Channel]
  Incident --> Runbook[Runbook]
  Runbook --> Mitigation[Mitigation]
  Mitigation --> Postmortem[Postmortem]
```

## Opsgenie, Incident.io, FireHydrant, Squadcast

These tools serve similar incident-management needs with different strengths.

- Opsgenie: strong Atlassian ecosystem integration.
- Incident.io: Slack-native incident workflows and modern collaboration.
- FireHydrant: incident process automation and service catalog workflows.
- Squadcast: on-call and incident response, often considered cost-effective by smaller teams.

Interview point: tool choice matters less than the operating model. A bad alerting culture remains bad even with an expensive tool.

## Severity Levels

Example severity model:

- SEV1: major customer impact, revenue impact, data loss, security risk.
- SEV2: significant degradation or partial outage.
- SEV3: limited impact, workaround available.
- SEV4: minor issue or internal degradation.

Each severity should define:

- Response time
- Communication expectations
- Escalation path
- Required postmortem or review

## Runbooks

A runbook is an operational guide for responding to a known issue.

Good runbook contents:

- Alert meaning
- Impact
- Dashboard links
- Log queries
- Common causes
- Immediate mitigation
- Escalation contacts
- Rollback steps
- Verification steps

Avoid runbooks that only say "investigate".

## On-Call Hygiene

Healthy on-call practices:

- Keep alerts actionable.
- Review noisy alerts weekly.
- Track pages per engineer.
- Protect sleep.
- Use escalation policies.
- Run game days.
- Improve runbooks after incidents.
- Automate repeatable mitigations.

Warning signs:

- Engineers ignore alerts.
- Same alert fires every day.
- Alerts have no owner.
- Most alerts self-resolve.
- Postmortems blame individuals.

## Incident Roles

Common roles:

- Incident commander: coordinates response and decisions.
- Technical lead: drives diagnosis and mitigation.
- Communications lead: updates stakeholders.
- Scribe: records timeline and actions.
- Subject matter experts: help with specific systems.

For small incidents, one person may hold multiple roles. For major incidents, separating roles reduces confusion.

## Postmortems

Good postmortems are blameless and action-oriented.

Include:

- Summary
- User impact
- Timeline
- Detection method
- Root causes and contributing factors
- What went well
- What went poorly
- Corrective actions
- Owners and deadlines

Senior-level point: the value of a postmortem is not the document. It is the learning and follow-through.

## Alert Fatigue

Alert fatigue happens when too many alerts are noisy, low-value, or unactionable.

Reduce it by:

- Removing non-actionable alerts.
- Increasing thresholds or windows.
- Using SLO-based alerting.
- Grouping related alerts.
- Adding inhibition rules.
- Routing to the right owner.
- Turning diagnostic alerts into dashboards or tickets.

## Automation

Automation can help with:

- Auto-remediation
- Rollbacks
- Scaling
- Restarting stuck workers
- Opening incident channels
- Attaching dashboards
- Collecting diagnostics

Be careful:

- Automation must be safe and observable.
- Avoid automated actions that hide recurring issues.
- Add rate limits and audit logs.

## Interview Questions

### What makes an alert good?

A good alert is actionable, urgent, owned, routed correctly, and tied to user impact or a reliable leading indicator.

### What is PagerDuty used for?

PagerDuty manages on-call schedules, escalation policies, incident notifications, alert deduplication, and response workflows.

### How do you reduce alert noise?

Review alerts regularly, remove non-actionable alerts, tune thresholds and windows, group related alerts, use SLO burn-rate alerts, and route alerts to clear owners.

### How do you handle a production incident?

First stabilize customer impact, assign roles, communicate clearly, use dashboards and logs to diagnose, mitigate or roll back, verify recovery, and write a blameless postmortem with follow-up actions.

### What is an escalation policy?

An escalation policy defines who gets notified first and who gets notified next if there is no acknowledgement or resolution.
