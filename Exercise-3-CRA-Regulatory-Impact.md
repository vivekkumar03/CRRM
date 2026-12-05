# Group 2 — Exercise 3: Evaluation of Relevant Legal Requirements

**Assigned regulation:** EU Cyber Resilience Act (CRA), Regulation (EU) 2024/2847  
**Group:** B  
**Participants:** Pablo Ruano, Zakir Rehman, Hariharan Kumar, Vivek Kumar

## 3.1 What is the Cyber Resilience Act?

The CRA sets cybersecurity requirements throughout the lifecycle of hardware and software products with digital elements placed on the EU market. It covers secure design and development, vulnerability handling, security updates during the support period, technical documentation and conformity assessment, and reporting of actively exploited vulnerabilities and severe product-security incidents.

## 3.2 Does the CRA apply to Metal Forms?

**Conclusion: Yes—the CRA applies to Metal Forms’ production-control software when it is placed on the EU market.** The company develops and sells the software and operates in Austria and Germany. The product’s intended or reasonably foreseeable use must include a direct or indirect data connection to a device or network. If Metal Forms markets it under its name or trademark, the company is the manufacturer under Article 13.

**Scope boundary and action:** CRA duties attach to the product, not automatically to internal ERP, Active Directory, or OT systems. Confirm the software’s SaaS/remote data-processing boundary, product classification, and any sectoral exclusions before selecting the conformity-assessment route. The company’s revenue and size do not exempt it.

## 3.3 Three major mandatory obligations

| Obligation | What it means for Metal Forms |
|---|---|
| **1. Secure by design** | Assess product cybersecurity risks; use secure development and security testing; manage third-party software components. |
| **2. Vulnerability management** | Maintain a vulnerability-handling process, provide security updates, and support the product throughout its defined support period. |
| **3. Incident reporting** | Report actively exploited product vulnerabilities and severe product-related security incidents within the CRA deadlines. |

### Article 14 reporting deadlines

- **Within 24 hours:** Early warning after becoming aware of an actively exploited vulnerability or qualifying severe incident.
- **Within 72 hours:** Required notification through the CRA Single Reporting Platform to the relevant CSIRT and ENISA.
- **Final report:** For an actively exploited vulnerability, within 14 days after a corrective or mitigating measure is available. For a severe incident, within one month after the 72-hour notification.

Article 14 reporting requirements apply from **11 September 2026**.

## 3.4 Penalties and compliance verification

For specified serious non-compliance—including breaches of essential cybersecurity requirements and Articles 13 and 14—administrative fines may be up to **€15 million or 2.5% of worldwide annual turnover, whichever is higher**. At €1 billion turnover, 2.5% is **€25 million**. This is a maximum statutory exposure, not an automatic fine.

Compliance may be checked through:

1. Product cybersecurity risk assessments and technical documentation.
2. Vulnerability-management records and evidence of security updates.
3. The EU Declaration of Conformity and CE marking.
4. Applicable conformity-assessment procedures.
5. Checks and inspections by national market-surveillance authorities.

## 3.5 Important implementation dates

| Date | Milestone |
|---|---|
| **10 December 2024** | CRA entered into force. |
| **11 September 2026** | Article 14 vulnerability and incident-reporting obligations start applying. |
| **11 December 2027** | Main CRA obligations become applicable. |

**Recommendation:** Establish a CRA compliance programme for the production-control software now, covering secure software development, a software-component inventory, vulnerability management, security-update procedures, and incident reporting.

**Sources:** [CRA regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng), especially Articles 14 and 64; European Commission [CRA summary](https://digital-strategy.ec.europa.eu/en/policies/cra-summary) and [reporting guidance](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting); [EU enforcement summary](https://eur-lex.europa.eu/legal-content/EN/LSU/?uri=oj:L_202402847). The Commission summary is explanatory; refer to the Regulation for authoritative requirements.

## Presentation reminder

Be ready to explain why CRA applicability depends on the software’s market and deployment model.
