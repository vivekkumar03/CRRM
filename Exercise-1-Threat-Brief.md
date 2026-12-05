# Group 2 — Exercise 1: Current Threat Landscape

**Assigned report:** Verizon 2026 Data Breach Investigations Report (DBIR)  
**Group:** B  
**Participants:** Pablo Ruano, Zakir Rehman, Hariharan Kumar, Vivek Kumar

## 1.1 What does the report tell us?

Use the 2026 edition as the latest available as of December 2026. Its manufacturing-industry analysis (p. 88) reports:

| Finding | Reported share | What it measures |
|---|---:|---|
| Vulnerability exploitation | **38%** | Initial access in manufacturing breaches |
| Third-party involvement | **61%** | Manufacturing breaches involving a third party |
| Phishing | **13%** | Initial access in manufacturing breaches |
| Ransomware | **61%** | Reported action variety in manufacturing breaches |

These percentages have different denominators and measure different things; do not add them together. In particular, ransomware is an attack outcome/action, not a separate initial-access vector.

## 1.2 Proposed one-page threat brief

The table below is the proposed deliverable; the findings and rationale above and below support the presentation.

| Attack vector | Company-specific vulnerability | Protection measure |
|---|---|---|
| **1. Exploitation of vulnerabilities** | 250 VMs, 12 physical servers, VPN, and internet-facing systems; delayed patching could expose IT and OT. | Maintain a central vulnerability inventory; prioritize risk-based patching and scanning; use controlled OT patch windows. |
| **2. Phishing / credential abuse** | Incomplete MFA across AD, VPN, and Microsoft 365; 2,500 notebooks and a remote workforce create a large attack surface. | Enforce MFA everywhere, phishing-resistant authentication for privileged users, email protection, and awareness training. |
| **3. Third-party / supply-chain compromise** | 40 IT suppliers and about 90 external support personnel have frequent on-premises access. | Use individual vendor accounts, time-limited access, MFA, privileged access management, and strict IT/OT segmentation. |

**Business impact:** Ransomware or intrusion can interrupt production, compromise ERP and customer data, and delay automotive deliveries. **Priority:** Protect production availability while maintaining confidentiality and integrity.

## 1.3 Why these three?

Vulnerability exploitation fits the large on-premises and remote-access environment. Credential compromise is serious because Active Directory controls access to critical systems. Third-party compromise is relevant because suppliers and external technicians interact with the company environment. Ransomware is treated as an outcome or payload that can turn these weaknesses into a production crisis, not as an initial-access vector.

**Sources:** [Verizon 2026 DBIR full report](https://www.verizon.com/business/resources/reports/2026-dbir-data-breach-investigations-report.pdf), manufacturing industry analysis (p. 88); company profile and asset counts from the [FHSTP CRRM Exercises 2026 handout](./FHSTP-CRRM-Exercises-2026.pdf).

## Presentation reminder

Be ready to explain what each DBIR percentage measures and why the denominators differ.
