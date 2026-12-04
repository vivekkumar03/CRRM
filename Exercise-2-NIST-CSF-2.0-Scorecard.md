# Exercise 2 — NIST CSF 2.0 Scorecard

**Company fit:** CSF 2.0 provides a common risk-management roadmap across Metal Forms' IT, OT, cloud, suppliers, and production-control software.

| Function | Company-specific priority | Known status |
|---|---|---|
| **Govern** | Assign IT, OT, and supplier risk owners. | Unknown |
| **Identify** | Inventory servers, notebooks, OT assets, and suppliers. | Unknown |
| **Protect** | Complete MFA; prioritize vulnerability remediation. | MFA rollout incomplete |
| **Detect** | Centralize security logs and monitor alerts. | No SIEM |
| **Respond** | Plan IT/OT incident containment. | Unknown |
| **Recover** | Test restoration of production and ERP. | Unknown |

**Comparison and limitation:** CSF defines flexible cybersecurity outcomes but does not prescribe a complete implementation or provide organizational certification. ISO/IEC 27001 defines auditable ISMS requirements and supports independent certification; Annex A is a reference set of controls selected according to risk. Use CSF to prioritize improvements and ISO 27001 for management and assurance.

## VM-01 — Patching and vulnerability management

1. **Inventory (IDENTIFY):** Assign owners to IT and OT assets; maintain a centralized inventory.
2. **Discover (IDENTIFY / PROTECT):** Scan IT weekly; assess OT passively or using vendor-approved methods; monitor known exploited vulnerabilities.
3. **Prioritize (GOVERN / IDENTIFY):** Rank findings by exploitability, exposure, asset criticality, and production impact.
4. **Remediate (PROTECT):** Patch critical IT findings within 14 days of discovery; test OT patches with vendors and deploy in approved production windows.
5. **Verify (PROTECT / IDENTIFY; GOVERN):** Confirm fixes safely; document exceptions, compensating controls, and review dates; report overdue critical findings monthly to the CISO. Ongoing monitoring also supports **DETECT**.

**Policy note:** Frequencies and deadlines are proposed company targets, not NIST requirements.

**Sources:** [NIST CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) · [Detailed presentation notes](./Exercise-2-NIST-CSF-2.0.md)
