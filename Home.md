# Data Security

**Part of the Cyber Security Architecture series.**

This page explains the data security domain in simple terms: why data breaches matter, how organizations should plan and discover data, how to protect it and stay compliant, and how to detect and respond when something goes wrong.

> [!IMPORTANT]
> **Key numbers from the Cost of Data Breach survey**
>
> - **$4.35 million** — average global cost of a data breach
> - **$9.44 million** — average cost of a data breach in the US
> - **83%** — organizations that have experienced more than one data breach

## Why Data Security Matters

Data security is not just about encryption or firewalls. It is about managing the full lifecycle of sensitive information:

- deciding what data is sensitive
- discovering where that data lives
- protecting it while it is stored, used, and moving
- proving compliance
- detecting misuse
- responding when an incident happens

If the organization does not know **what data exists** and **where it is**, it is very hard to protect that data effectively.

## The Data Security Ecosystem

Data security works as an ecosystem. Each stage feeds the next one.

```mermaid
flowchart TD
  A["Policy and Governance"] --> B["Data Discovery"]
  B --> C["Data Protection"]
  C --> D["Compliance Checks"]
  D --> E["Detection and Monitoring"]
  E --> F["Incident Response"]
  F --> A
```

## What You Will Learn

| Page | What It Covers |
|---|---|
| [Series Overview](Series-Overview) | Where data security fits in the larger Cyber Security Architecture series |
| [Governance and Discovery](Governance-Discovery) | Policies, classification, data catalogs, structured and unstructured data, DLP |
| [Protection and Compliance](Protection-Compliance) | Encryption, key management, quantum-safe crypto, access control, backups, GDPR, HIPAA, retention |
| [Detection and Response](Detection-Response) | Monitoring, UBA, alerts, playbooks, orchestration, automation |
| [Top 5 Breach-Reduction Actions](Top-5-Breach-Reduction) | The top five actions that reduce breach cost according to the survey |
| [Sources](Sources) | References and background |

## Core Idea

Data security is not a single technology.

It is a combination of:

- **governance**
- **discovery**
- **protection**
- **compliance**
- **detection**
- **response**
- **continuous improvement**

The organization that understands its data, protects it properly, and can respond quickly will be in a much better position when a breach attempt occurs.

## Next

Continue to [Series Overview](Series-Overview) to see where data security fits in the full cybersecurity architecture.