# Exercise 2 — Relevant Security Standard / Framework

**Assigned framework:** NIST Cybersecurity Framework (CSF) 2.0

## Assignment

- Explain why NIST CSF 2.0 matters to this company.
- Briefly compare it with ISO/IEC 27001.
- Define a five-line operational control for patching and vulnerability management.

## 2.1 What is NIST CSF 2.0?

NIST CSF 2.0 was published on 26 February 2024. It provides an outcome-based framework for managing cybersecurity risk.

| Function | Application to Metal Forms |
|---|---|
| **Govern** | Define cybersecurity policies, accountability, and risk ownership. |
| **Identify** | Inventory IT, OT, cloud systems, and suppliers. |
| **Protect** | Apply MFA, access control, patching, and network segmentation. |
| **Detect** | Centralize logging, monitoring, and incident detection. |
| **Respond** | Prepare incident response and ransomware containment. |
| **Recover** | Restore production, ERP, and IT services using tested backups. |

CSF 2.0 provides sector-agnostic outcomes that can be applied across IT, OT, cloud, and IoT environments. This makes it relevant to Metal Forms' hybrid manufacturing environment.

## 2.2 NIST CSF 2.0 vs. ISO/IEC 27001

| Criteria | NIST CSF 2.0 | ISO/IEC 27001 |
|---|---|---|
| **Purpose** | Cybersecurity risk-management framework | Information Security Management System (ISMS) standard |
| **Structure** | Six functions | Clauses 4–10 and Annex A controls |
| **Approach** | Flexible and outcome-based | Formal management-system requirements |
| **Certification** | No formal NIST CSF certification | Independent certification is available |
| **Best use** | Identify and prioritize cybersecurity improvements | Establish and demonstrate an ISMS |

**Recommendation:** Use NIST CSF 2.0 as the operational cybersecurity roadmap and ISO/IEC 27001 as the management and assurance foundation. NIST helps identify the cybersecurity outcomes to achieve; ISO 27001 provides a formal system for managing, reviewing, and continually improving information security.

**Limitation:** NIST CSF does not prescribe a complete implementation solution or provide an equivalent organizational certification. Metal Forms must define measurable controls and maintain evidence itself.

## 2.3 Five-line operational control: Patching & Vulnerability Management

**Control ID:** VM-01  
**Type:** Preventative  
**Objective:** Reduce the risk of exploitation across hybrid IT/OT infrastructure.

1. **Inventory:** Maintain a centralized inventory of all 12 physical servers, 250 virtual machines, 2,500 notebooks, and OT assets.
2. **Discover:** Perform monthly IT vulnerability scans and passive or vendor-approved OT assessments.
3. **Prioritize:** Classify vulnerabilities using severity, exploit availability, asset criticality, and business impact.
4. **Remediate:** Patch critical IT vulnerabilities within 14 days; deploy OT patches only after vendor validation and production-window testing.
5. **Verify:** Rescan, document exceptions, apply compensating controls, and report overdue critical vulnerabilities monthly to the CISO.

The 14-day target is a proposed company policy, not a mandatory NIST deadline.

### Why this control is practical

The company has one CISO and 90 IT employees. A risk-based, partly automated vulnerability-management process is more realistic than manually reviewing every asset.

OT patching must be handled differently from normal IT patching: an untested patch could disrupt production machinery.

## 5-minute presentation structure

- **1 minute:** Introduce NIST CSF 2.0.
- **1 minute:** Explain the six functions and their manufacturing relevance.
- **1 minute:** Compare NIST CSF 2.0 with ISO/IEC 27001.
- **1 minute:** Explain the five-line patching control.
- **1 minute:** Present the recommendation and limitation.

## Sources

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST CSF 2.0 publication](https://doi.org/10.6028/NIST.CSWP.29)
- [FHSTP CRRM Exercises 2026 handout](./FHSTP-CRRM-Exercises-2026.pdf)
