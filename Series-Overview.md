# Series Overview

[Home](./Home.md) | [Series Overview](./Series-Overview.md) | [Governance and Discovery](./Governance-Discovery.md) | [Protection and Compliance](./Protection-Compliance.md) | [Detection and Response](./Detection-Response.md) | [Top 5 Actions](./Top-5-Breach-Reduction.md)

This wiki is part of a broader **Cyber Security Architecture** series.

The earlier videos covered fundamentals and several security domains. The data security topic builds on those ideas and focuses specifically on protecting information.

## Where Data Security Fits

```mermaid
flowchart TD
  A["Principles and Fundamentals"] --> B["Identity and Access"]
  B --> C["Endpoint"]
  C --> D["Network"]
  D --> E["Applications"]
  E --> F["Data Security"]
  F --> G["Security Monitoring"]
  G --> H["Security Response"]
```

## Series Context

| Topic | Role |
|---|---|
| Principles and fundamentals | Foundation for security architecture |
| Identity and access | Controls who can access what |
| Endpoint | Protects devices and local systems |
| Network | Protects communication and traffic |
| Applications | Protects software and business logic |
| **Data security** | Protects the information itself |
| Security monitoring | Observes systems for suspicious behavior |
| Security response | Handles incidents when detected |

## Why Data Security Is Separate

Data is different from many other security domains because it can exist in many places at once.

For example:

- a database
- a spreadsheet
- an email attachment
- a shared file
- a backup
- a cloud service
- a laptop
- a network flow

Even if the application, endpoint, and network are secured, the data itself still needs its own protection model.

## Main Idea

Security is not only about stopping attackers.

It is also about:

- knowing what data you have
- knowing where it is
- knowing who can access it
- knowing when it is being misused
- being able to recover if it is lost or encrypted by ransomware

The next two videos in the series focus more deeply on:

- [Detection and Response](./Detection-Response.md)
- security monitoring
- security response
