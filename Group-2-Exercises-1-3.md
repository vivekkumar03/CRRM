# Group 2 — Exercises 1, 2, and 3

Based on the [FHSTP CRRM Exercises 2026 handout](./FHSTP-CRRM-Exercises-2026.pdf). Each draft is designed to fit the 250-word deliverable limit; source notes are separate.

## Exercise 1 — Threat Brief

| Attack path | Evidence and Metal Forms exposure | Protection |
|---|---|---|
| **Exploit known vulnerabilities** | The 2026 DBIR reports vulnerability exploitation as the initial access vector in **38% of manufacturing breaches**. Metal Forms has VPN, Exchange, and hundreds of servers to keep patched. | Maintain an asset inventory; prioritize internet-facing and actively exploited flaws; verify remediation. |
| **Stolen credentials** | Stolen credentials contributed to **41% of manufacturing breaches**. MFA is incomplete, and staff and suppliers use remote access. | Enforce MFA for all VPN, admin, and cloud accounts; remove shared accounts; apply least privilege. |
| **Supplier / third-party access** | Third parties were involved in **61% of manufacturing breaches**. Metal Forms has 40 IT suppliers and about 90 frequent external support personnel. | Broker vendor access through named, time-limited accounts; approve and log sessions; block direct vendor access to OT by default. |

**Business impact:** A foothold could enable ransomware, disrupt production and shipments, expose customer or product data, and spread from IT toward plant operations. Keep IT/OT segmentation and tested recovery plans central to response.

**Sources:** [Verizon 2026 DBIR Manufacturing Snapshot](https://www.verizon.com/business/resources/reports/2026-dbir-manufacturing-snapshot.pdf), manufacturing findings and initial-access breakdown (pp. 9–14); company details from the handout.

## Exercise 2 — NIST CSF 2.0 Scorecard

**Why it fits:** CSF 2.0 gives Metal Forms a common, risk-based structure for governing cybersecurity across its global business, software product, suppliers, IT, and OT. Its six functions—**Govern, Identify, Protect, Detect, Respond, Recover**—help a one-person CISO prioritize work with the 90-person IT team. Current and Target Profiles can expose gaps and guide investment.

**Limitation / ISO comparison:** CSF is flexible, high-level guidance; it does not prescribe a control implementation or offer certification. ISO/IEC 27001 provides auditable requirements for a certifiable Information Security Management System (ISMS). CSF is a useful starting structure; ISO 27001 offers formal assurance but requires a defined ISMS and audit effort.

**Operational control — Patching and vulnerability management (5 lines):**
1. Maintain an owner-assigned inventory of IT and OT assets, software, firmware, exposure, and end-of-life status; review weekly.
2. Scan IT assets weekly; use passive OT monitoring monthly and after significant changes; track findings against CISA KEV.
3. Patch internet-facing, actively exploited critical IT flaws within **7 days**; other critical IT flaws within **14 days**.
4. Test OT patches with the vendor and apply in an approved shutdown window within **30 days**; if unsafe, apply documented compensating controls within **48 hours**.
5. Verify fixes by rescanning; report overdue items monthly to the CIO, with named risk owners and expiry dates for exceptions.

**Sources:** [NIST CSF 2.0](https://www.nist.gov/cyberframework); [NIST CSF 2.0 publication](https://doi.org/10.6028/NIST.CSWP.29).

## Exercise 3 — CRA Regulatory Impact Summary

**Applicability:** The CRA is relevant if Metal Forms makes its production-control application available on the EU market as a product with digital elements. Confirm the application’s product and deployment model, especially if it is SaaS or includes a remote data-processing service. The company’s Austrian and German presence makes EU-market exposure plausible; its non-EU offices do not remove obligations for products placed on the EU market. The company is not an SME by the handout’s stated size, but CRA scope is not limited to large firms.

**Top obligations:**
1. **Secure product lifecycle:** assess product cybersecurity risks; meet applicable secure-by-design/default requirements; handle vulnerabilities and provide updates during the stated support period.
2. **Conformity and market access:** maintain technical documentation and a declaration of conformity; apply CE marking. Product classification determines whether self-assessment or a notified-body assessment is required.
3. **Report from 11 September 2026:** notify actively exploited product vulnerabilities and severe product-security incidents through the CRA Single Reporting Platform—early warning within 24 hours and notification within 72 hours.

**Exposure and verification:** For serious non-compliance, Member State maximum fines must be at least **€15 million or 2.5% of worldwide annual turnover, whichever is higher**; at €1 billion turnover, 2.5% is approximately €25 million. Authorities verify through technical documentation, conformity assessment, and market surveillance. Main CRA obligations apply from **11 December 2027**.

**Sources:** [CRA regulation](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng); European Commission pages on [manufacturers](https://digital-strategy.ec.europa.eu/en/policies/cra-manufacturers), [reporting](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting), and the [CRA](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act).

## Presentation reminder

Be ready to explain what each DBIR percentage measures, why CRA applicability depends on the software’s market and deployment model, and why the proposed OT patch window includes vendor testing and compensating controls.
