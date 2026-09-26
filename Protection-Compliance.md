# 2. Protection and Compliance

[Home](./Home.md) | [Series Overview](./Series-Overview.md) | [Governance and Discovery](./Governance-Discovery.md) | [Protection and Compliance](./Protection-Compliance.md) | [Detection and Response](./Detection-Response.md) | [Top 5 Actions](./Top-5-Breach-Reduction.md)

Once the organization knows what data exists and where it is located, the next step is to protect it.

Protection includes:

- encryption
- key management
- access control
- backups
- resilience
- compliance controls

## Protection Overview

```mermaid
flowchart TD
  A["Known sensitive data"] --> B["Encryption at rest"]
  A --> C["Encryption in motion"]
  B --> D["Key management"]
  C --> D
  D --> E["Access control"]
  E --> F["Backups and recovery"]
  F --> G["Compliance and reporting"]
```

## Encryption

Encryption makes data unreadable to anyone without the proper key.

The transcript makes a strong point:

> If you cannot encrypt the data, you cannot truly protect it.

Encryption is needed in at least two states:

| State | Meaning | Example |
|---|---|---|
| Data at rest | Data stored somewhere | Database files, disks, backups |
| Data in motion | Data being transmitted | Web traffic, API calls, email, internal transfers |

## Key Management

Encryption is only as strong as the key management behind it.

If the keys are weak, predictable, or lost, encryption is not enough.

### Key Management Requirements

- Generate keys randomly
- Store keys securely
- Control who can access keys
- Track key lifecycle
- Rotate keys
- Re-encrypt when needed
- Plan for future cryptographic changes

```mermaid
stateDiagram-v2
  [*] --> Generated
  Generated --> Stored
  Stored --> Active
  Active --> Rotated
  Rotated --> Active
  Active --> Retired
  Retired --> [*]
```

### Encryption Is Not “Encrypt and Forget”

A common mistake is thinking that encrypting data once is enough.

In reality, organizations need to manage keys over time:

- rotate keys
- retire old keys
- re-encrypt data when required
- update cryptographic controls as threats evolve

## Quantum-Safe Crypto

The transcript also mentions the need to watch for **quantum-safe cryptography**.

Quantum computers may eventually break some existing encryption methods.

That does not mean everything must change today, but it does mean organizations should:

- track new cryptographic standards
- understand which systems are most exposed
- plan migration to quantum-resistant algorithms where needed

## Access Control

Strong encryption does not help if an authorized user can still access the data and misuse it.

Access control is still part of data security even though it also belongs to identity and access management.

Good access control means:

- only the right people can access data
- access is reviewed
- credentials are strong
- privileges are limited
- authentication and authorization are solid

> [!WARNING]
> If a user has access and uses a weak password, strong encryption alone may not stop misuse.

## Backups and Recovery

Backups are a major protection control.

They help in disaster recovery and ransomware scenarios.

If an attacker encrypts or holds data hostage, the best answer is often:

> We have a trusted copy and we can restore from it.

Backups help with:

- accidental deletion
- corruption
- ransomware
- disasters
- failed migrations

## Compliance

Compliance is the process of showing that the organization is meeting legal, regulatory, or industry requirements.

Common examples include:

| Regulation / Framework | Area |
|---|---|
| GDPR | European data protection |
| HIPAA | US health care information |
| Industry regulations | Financial services, payment data, public sector, and more |

## Why Compliance Matters

Compliance is not just paperwork.

It matters because organizations need to be able to report:

- where sensitive data is
- who can access it
- what protections are in place
- where gaps exist
- what remediation is needed

> [!IMPORTANT]
> Just as important as reporting compliance is reporting **non-compliance**.  
> If you do not know where you are not compliant, you may face fines and increased breach impact.

## GDPR Note

GDPR can apply even if an organization does not operate inside the EU.

If the organization holds data about European citizens, it may still be in scope.

That is why legal review and data mapping matter.

## Record Retention

Organizations should not keep data forever “just in case.”

Retention policy should answer:

- How long must this data be kept by law or regulation?
- How long does the business actually need it?
- What happens when it expires?
- Can it be securely deleted?

Keeping data longer than necessary increases:

- storage cost
- breach exposure
- compliance burden
- liability risk

## Key Takeaways

- Protect data at rest and in motion.
- Manage keys carefully; do not treat encryption as a one-time task.
- Prepare for the move toward quantum-safe cryptography.
- Access control is still essential.
- Backups provide resilience.
- Compliance requires both reporting and remediation.
- Retain data only as long as necessary.

## Next

Continue to [Detection and Response](./Detection-Response.md).
