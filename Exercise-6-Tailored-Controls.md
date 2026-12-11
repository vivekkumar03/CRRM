# Group 2 — Exercise 6: Tailored Security Controls

**Group:** B  
**Participants:** Pablo Ruano, Zakir Rehman, Hariharan Kumar, Vivek Kumar

## 6.1 Ten measurable controls

| ID | Control & measurable target | Category | Why practical for 1 CISO / 90 IT staff |
|---|---|---|---|
| **C1** | Complete MFA for AD, VPN and Microsoft 365; ≥95% users in 60 days and 100% privileged accounts immediately. | Preventative | Central policy and conditional access reduce manual review. |
| **C2** | Patch critical vulnerabilities within 14 days; OT patches require vendor approval and production-window testing. | Preventative | Risk-ranked queues focus one CISO-led team. |
| **C3** | Segment IT, OT, ERP and supplier zones; deny by default; review firewall rules quarterly. | Preventative | One architecture standard limits lateral movement. |
| **C4** | Issue named, MFA-protected, time-limited vendor accounts; require approval for 90 support staff. | Preventative | PAM can automate expiry and session logging. |
| **C5** | Deploy SIEM-centralised logging for AD, Exchange, VPN, ERP and critical OT gateways; alert within 15 minutes. | Detective | Central triage scales alert handling across IT staff. |
| **C6** | Deploy managed EDR to ≥95% endpoints and servers; isolate confirmed high-risk hosts automatically. | Detective / Corrective | Vendor automation reduces analyst workload. |
| **C7** | Test immutable offline/isolated backups for ERP and AD quarterly; restore within the 8 h / 4 h RTO. | Corrective | Quarterly tests protect critical services with limited operational effort. |
| **C8** | Quarterly privileged-access review; remove inactive or conflicting accounts within 5 working days. | Preventative | Small, scheduled reviews prevent uncontrolled privilege growth. |
| **C9** | Run phishing simulation and training quarterly; ≥95% reporting or passing score within 30 days. | Preventative | Low-cost training complements technical controls. |
| **C10** | Maintain and test an OT/IT ransomware playbook twice yearly; 30-minute executive notification. | Detective / Corrective | Reusable runbooks improve a small team’s response speed. |

## 6.2 Rejected / deferred controls

| Status | Control | Brief cost-benefit decision |
|---|---|---|
| **Deferred** | 24×7 in-house Security Operations Centre | Outsourced monitoring/SIEM MDR offers coverage now; 1 CISO cannot sustainably staff a full SOC. |
| **Rejected** | Complete OT isolation with full hardware redesign | The cost and production risk exceed near-term benefit; controlled segmentation and PAM are safer initial measures. |
