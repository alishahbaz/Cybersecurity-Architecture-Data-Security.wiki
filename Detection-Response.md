# 3. Detection and Response

[Home](./Home.md) | [Series Overview](./Series-Overview.md) | [Governance and Discovery](./Governance-Discovery.md) | [Protection and Compliance](./Protection-Compliance.md) | [Detection and Response](./Detection-Response.md) | [Top 5 Actions](./Top-5-Breach-Reduction.md)

Prevention is important, but security also depends on:

- **detection**
- **response**

Even with strong controls, something bad can still happen. The organization needs to notice it and act on it.

## Security Is Prevention, Detection, and Response

```mermaid
flowchart LR
  A["Prevention"] --> B["Detection"]
  B --> C["Response"]
  C --> D["Improve prevention"]
```

## Detection

Detection means monitoring systems and data to find abnormal or risky behavior.

### What Should Be Monitored?

- how data is being used
- who is accessing it
- where it is moving
- when unusual access occurs
- whether behavior differs from normal patterns

## User Behavior Analytics (UBA)

**UBA** looks for suspicious patterns in how people use data.

Examples:

| Normal Behavior | Suspicious Behavior |
|---|---|
| Downloading 1,000 files per day | Downloading 1,000,000 files in one day |
| Accessing only job-related data | Suddenly accessing highly sensitive data |
| Behaving like the rest of the team | Acting very differently from peer group |

## Detection Pipeline

```mermaid
flowchart LR
  A["Data access and movement events"] --> B["Monitoring"]
  B --> C["UBA and analytics"]
  C --> D["Alerts"]
  D --> E["Security console"]
  E --> F["Investigation"]
```

## Response

Response is what happens after detection.

A typical response workflow includes:

1. receive an alert
2. open a case
3. assign the case to the right owner
4. investigate
5. contain the issue
6. recover or remediate
7. document lessons learned

## Dynamic Playbooks

A **dynamic playbook** guides responders through incident handling.

It is more flexible than a fixed script.

For example:

- If condition A is true, do step 1.
- If step 1 reveals condition B, do step 2.
- If condition C appears, escalate or automate containment.

This helps teams respond faster and more consistently.

## Orchestration vs Automation

These two terms are related, but not identical.

| Term | Meaning |
|---|---|
| Automation | Do a known task automatically |
| Orchestration | Coordinate multiple actions, systems, and people in a connected workflow |

### Simple Analogy

Think of an orchestra:

- the conductor does not play every instrument
- the conductor coordinates when each section comes in
- that is similar to orchestration in incident response

In security response:

- **automation** handles known repetitive actions
- **orchestration** coordinates people, tools, and systems together

## Response Workflow Example

```mermaid
sequenceDiagram
  participant U as User
  participant M as Monitoring
  participant A as UBA / Analytics
  participant C as Console / Case System
  participant R as Response Team
  U->>M: Uses or moves data
  M->>A: Sends events
  A->>C: Alert
  C->>R: Create case
  R->>C: Follow dynamic playbook
  R->>M: Contain / recover / remediate
  R->>C: Close case and improve policy
```

## Why Response Feeds Back into Policy

Detection and response are not the end of the process.

What the organization learns from incidents should improve:

- policy
- classification
- monitoring
- controls
- training
- playbooks

That is what makes the whole data security model a continuous ecosystem.

## Key Takeaways

- Prevention alone is not enough.
- Detection requires monitoring and analytics.
- UBA helps find abnormal user behavior.
- Alerts must lead to action.
- Dynamic playbooks improve response consistency.
- Orchestration coordinates many moving parts.
- Automation handles known repetitive tasks.
- Response should feed back into policy and controls.

## Next

Continue to [Top 5 Breach-Reduction Actions](./Top-5-Breach-Reduction.md).
