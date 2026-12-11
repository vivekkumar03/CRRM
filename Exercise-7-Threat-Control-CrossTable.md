# Group 2 — Exercise 7: Threat / Control Cross-Table

**Group:** B  
**Participants:** Pablo Ruano, Zakir Rehman, Hariharan Kumar, Vivek Kumar

## 7.1 Heat-map matrix

| Threat | C1 MFA | C2 Patch | C3 Segment | C4 Vendor PAM | C5 SIEM | C6 EDR | C7 Backup | C8 Privileged | C9 Training | C10 Ransomware |
|---|---|---|---|---|---|---|---|---|---|---|
| **Ransomware / disruption** | 🟥 **High** | 🟥 **High** | 🟥 **High** | 🟧 **Medium** | 🟥 **High** | 🟥 **High** | 🟥 **High** | 🟧 **Medium** | 🟧 **Medium** | 🟥 **High** |
| **Vulnerability exploitation** | 🟧 **Medium** | 🟥 **High** | 🟥 **High** | 🟨 **Low** | 🟧 **Medium** | 🟥 **High** | 🟧 **Medium** | 🟨 **Low** | 🟨 **Low** | 🟧 **Medium** |
| **Phishing / credential abuse** | 🟥 **High** | ⬜ **None** | 🟨 **Low** | 🟧 **Medium** | 🟧 **Medium** | 🟧 **Medium** | 🟨 **Low** | 🟥 **High** | 🟥 **High** | 🟧 **Medium** |
| **Supplier / supply-chain compromise** | 🟥 **High** | 🟧 **Medium** | 🟥 **High** | 🟥 **High** | 🟥 **High** | 🟧 **Medium** | 🟨 **Low** | 🟧 **Medium** | 🟧 **Medium** | 🟧 **Medium** |
| **OT unauthorised access** | 🟥 **High** | 🟧 **Medium** | 🟥 **High** | 🟥 **High** | 🟥 **High** | 🟧 **Medium** | 🟧 **Medium** | 🟥 **High** | 🟨 **Low** | 🟥 **High** |
| **Insider misuse / sabotage** | 🟥 **High** | 🟨 **Low** | 🟧 **Medium** | 🟧 **Medium** | 🟥 **High** | 🟧 **Medium** | 🟨 **Low** | 🟥 **High** | 🟧 **Medium** | 🟧 **Medium** |

**Colour key:** 🟥 **High** = direct and substantial risk reduction; 🟧 **Medium** = meaningful supporting or detection coverage; 🟨 **Low** = limited or indirect coverage; ⬜ **None** = not expected to address the threat.

## 7.2 Coverage gaps

- **Supplier compromise** is strongly covered by MFA, segmentation, vendor PAM and SIEM, but update-integrity and supplier-risk due diligence remain important.
- **OT unauthorised access** needs disciplined access review and continuous monitoring because EDR coverage may be incomplete on legacy equipment.
- **Insider misuse** depends heavily on privileged-access review, MFA and SIEM; investigate anomalous administrator changes and ERP/OT configuration drift.
- **Vulnerability exploitation** retains residual risk for vulnerable systems that cannot be patched promptly; use isolated OT networks and compensating monitoring.
- **Ransomware** has broad coverage, but operational recovery depends on rehearsed, isolated backups and rapid containment.

**Priority remaining gaps:** OT asset visibility and compensating controls, secure software and update supply-chain assurance, tested recovery for ERP/AD/OT, and privileged-behaviour monitoring.
