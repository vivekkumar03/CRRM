# Group 2 — Exercise 9: Final Risk Register & Interview Brief

**Group:** B  
**Participants:** Pablo Ruano, Zakir Rehman, Hariharan Kumar, Vivek Kumar

## 9.1 Interview questions

Confirm C1–C10 implementation, evidence, and remediation dates. Identify the largest ERP/IT/OT gap and any risk that the CISO and Risk Owners may formally accept.

**Status:** The scores below are proposed and require live interview evidence.

## 9.2 Preliminary top-six risk register

| Priority | Asset / risk | Threat & control gap | Inherent L × I | Risk level | Decision | Mitigation |
|---|---|---|---|---|---|---|
| 1 | OT ransomware | Weak recovery or segmentation can stop production. | 5 × 5 | 🟥 25 | 🟦 **Treat** | Test C7/C10; verify C3/C6. |
| 2 | IT credential abuse | Incomplete MFA and privileged review enable takeover. | 4 × 5 | 🟥 20 | 🟦 **Treat** | Complete C1; enforce C8; improve C5. |
| 3 | ERP outage/insider risk | Broad privilege and limited isolated recovery. | 4 × 5 | 🟥 20 | 🟦 **Treat** | Test C7; apply C8; monitor C5/C6. |
| 4 | OT unauthorised access | Supplier remote access crosses IT/OT boundaries. | 4 × 5 | 🟥 20 | 🟦 **Treat** | Enforce C4; review C3; add C5. |
| 5 | Vulnerability exploit | Delayed patching and weak asset visibility. | 4 × 5 | 🟥 20 | 🟦 **Treat** | Apply C2; use C3/C5 safeguards. |
| 6 | Supplier compromise | Stolen access or malicious updates affect IT/OT. | 4 × 4 | 🟥 16 | 🟦 **Treat** | Enforce C1/C3/C4; assure updates and monitor C5. |

**Scoring:** Likelihood reflects current exposure; impact reflects operational interruption, information compromise or unsafe OT conditions.

## 9.3 Top-six residual-risk follow-up

After the interview, record control status, owner, due date, residual score, evidence, and CISO/Risk Owner approval.

## 9.4 Five-minute board pitch

> Metal Forms faces critical ransomware and disruption risk across ERP and OT. Priorities are recovery, MFA, OT access, patching, suppliers and monitoring. The board should approve owners and funding, require implementation evidence, and review residual risk quarterly against the 5×5 criteria.
