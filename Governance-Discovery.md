# 1. Governance and Discovery

[Home](./Home.md) | [Series Overview](./Series-Overview.md) | [Governance and Discovery](./Governance-Discovery.md) | [Protection and Compliance](./Protection-Compliance.md) | [Detection and Response](./Detection-Response.md) | [Top 5 Actions](./Top-5-Breach-Reduction.md)

Governance and discovery are the starting points for data security.

Before you can protect data, you need to answer two questions:

1. **What data matters?**
2. **Where is that data located?**

## Why This Matters

If an organization does not define what is sensitive, users cannot know how to protect it.

> [!WARNING]
> You cannot expect users to protect data if the organization has not clearly defined what the data is and how it should be handled.

## Data Security Governance

Governance is the plan. It defines the rules before protection is applied.

A data security governance program usually includes:

| Governance Item | What It Means |
|---|---|
| Data security policy | The overall rules for handling data |
| Classification criteria | How to label data by sensitivity |
| Protection requirements | What controls are needed for each sensitivity level |
| Data catalog | A map of where sensitive data lives |
| Resilience plan | How the organization recovers if data is lost or destroyed |

## Classification Example

Organizations often separate data into levels such as:

| Level | Example |
|---|---|
| Public | Marketing material, public documentation |
| Internal | General company information |
| Confidential | Customer data, internal reports |
| Highly confidential / restricted | Payment data, health data, credentials, secrets |

The exact names do not matter as much as the fact that the organization is explicit about them.

## Why Classification Is Important

Classification helps answer:

- Which data needs strong protection?
- Which data can be handled more casually?
- Who can access what?
- What happens if that data is leaked?

## Data Discovery

Once the policy exists, the organization needs to find the data.

Data is not only in databases. It is also in:

- files
- emails
- spreadsheets
- chat tools
- cloud storage
- backups
- developer repositories
- shared drives
- application logs

## Structured vs Unstructured Data

| Type | Examples | Why It Matters |
|---|---|---|
| Structured data | Databases, data warehouses, APIs | Often where core business data lives |
| Unstructured data | Files, emails, spreadsheets, documents | Often where copies and sensitive excerpts quietly appear |

> [!IMPORTANT]
> Do not overlook unstructured data.  
> A copy of sensitive database content can easily become a spreadsheet, email attachment, or shared file.

## Data Discovery Flow

```mermaid
flowchart TD
  A["Policy and classification rules"] --> B["Scan structured data"]
  A --> C["Scan unstructured data"]
  B --> D["Databases"]
  C --> E["Files, emails, spreadsheets"]
  D --> F["Data catalog and inventory"]
  E --> F
  F --> G["Continuous monitoring"]
```

## DLP: Data Loss Prevention

**DLP** is a key technology for discovering and controlling sensitive data in real time.

DLP helps with:

- discovering sensitive data on systems
- monitoring data moving across networks
- detecting risky data transfers
- preventing unauthorized sharing

```mermaid
flowchart LR
  A["Structured data"] --> D["DLP and discovery tools"]
  B["Unstructured data"] --> D
  C["Network traffic"] --> D
  D --> E["Detect risky data movement"]
  E --> F["Block, alert, or log"]
```

## Resilience Planning

Governance is not only about prevention.

It also includes thinking about what happens if data is lost, corrupted, or encrypted by ransomware.

A resilience plan should answer:

- What data is critical to the business?
- Where are copies stored?
- How often is data backed up?
- How long does recovery take?
- Who is responsible for restoring data?

## Key Takeaways

- Governance comes first.
- Classification makes protection practical.
- Data exists in both structured and unstructured forms.
- Discovery must include files, email, spreadsheets, and network movement.
- DLP helps detect and control sensitive data in real time.
- Resilience planning prepares the organization for recovery.

## Next

Continue to [Protection and Compliance](./Protection-Compliance.md).
