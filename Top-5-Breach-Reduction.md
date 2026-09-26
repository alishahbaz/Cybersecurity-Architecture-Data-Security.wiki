# Top 5 Breach-Reduction Actions

[Home](./Home.md) | [Series Overview](./Series-Overview.md) | [Governance and Discovery](./Governance-Discovery.md) | [Protection and Compliance](./Protection-Compliance.md) | [Detection and Response](./Detection-Response.md) | [Top 5 Actions](./Top-5-Breach-Reduction.md)

According to the Cost of Data Breach survey referenced in the transcript, the top five things that reduce the cost of a data breach are:

1. **Artificial intelligence**
2. **DevSecOps**
3. **Incident response**
4. **Cryptography**
5. **Employee training**

## Why These Five Matter

```mermaid
flowchart TD
  A["Reduce breach cost and likelihood"] --> B["Artificial Intelligence"]
  A --> C["DevSecOps"]
  A --> D["Incident Response"]
  A --> E["Cryptography"]
  A --> F["Employee Training"]
```

## 1. Artificial Intelligence

AI was at the top of the list.

AI can help across the data security ecosystem, especially in:

- detecting unusual behavior
- improving UBA
- speeding up analysis
- finding patterns in large data sets
- supporting response decisions

The transcript notes that AI is already useful in the detection phase and is expected to be used more widely.

## 2. DevSecOps

**DevSecOps** breaks down the wall between development, security, and operations.

It helps by:

- moving security left in the development lifecycle
- embedding security earlier
- reducing last-minute security friction
- improving collaboration between teams

This connects directly to application security, which was covered earlier in the series.

## 3. Incident Response

Incident response is the ability to act quickly and effectively after something goes wrong.

Good incident response helps with:

- containment
- investigation
- recovery
- communication
- reducing overall breach impact

This is a major part of the [Detection and Response](./Detection-Response.md) page.

## 4. Cryptography

Cryptography protects data when it is stored and when it is moving.

If data is encrypted and keys are managed properly, attackers have a much harder time using stolen data.

This ties directly to [Protection and Compliance](./Protection-Compliance.md).

## 5. Employee Training

The human is often the weakest link.

No matter how strong the technology is, people can still:

- click malicious links
- leak data by mistake
- use weak passwords
- mishandle sensitive files
- fall for social engineering

Training is not optional.

## Mapping the Top Five to the Data Security Ecosystem

```mermaid
flowchart LR
  AI["AI"] --> Detection["Detection and UBA"]
  DSO["DevSecOps"] --> AppSec["Application security"]
  IR["Incident Response"] --> Response["Response and recovery"]
  CRYPTO["Cryptography"] --> Protection["Data protection"]
  TRAIN["Employee Training"] --> HumanLayer["Human behavior"]
```

## Practical Action Checklist

Use this as a simple checklist:

- [ ] Use AI-supported monitoring and analytics where appropriate
- [ ] Bring security earlier into development with DevSecOps
- [ ] Build and test incident response playbooks
- [ ] Encrypt sensitive data at rest and in motion
- [ ] Manage keys properly across their lifecycle
- [ ] Train employees on data handling, phishing, and safe behavior
- [ ] Review policies after incidents

## Key Takeaway

These five actions reduce both:

- the **likelihood** of a breach
- the **cost** of a breach when one does happen

They are not standalone fixes. They work best when combined into a full data security program.

## Next

Continue to [Sources](./Sources.md).
