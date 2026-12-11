# Group 2 — Exercise 4: BIA Process & Interview Sheet

**Group:** B  
**Participants:** Pablo Ruano, Zakir Rehman, Hariharan Kumar, Vivek Kumar

## 4.1 Protection-needs criteria

| Criterion | Definition | Score/target |
|---|---|---|
| **C — Confidentiality** | Restrict unauthorised disclosure of data and production information. | High / Medium / Low |
| **I — Integrity** | Prevent unauthorised or erroneous changes. | High / Medium / Low |
| **A — Availability** | Keep the service operational for business and production continuity. | High / Medium / Low |
| **MTPD** | Maximum tolerable period of disruption before unacceptable business harm. | Hours from incident |
| **RTO** | Target restoration time for a usable level of service. | Hours after incident |

## 4.2 BIA matrix

| Business service | C / I / A | MTPD | RTO | Criticality | Justification |
|---|---|---:|---:|---|---|
| **ERP / Finance, HR, Logistics** | H / H / H | **24 h** | **8 h** | Critical | Stops order, payroll, stock and delivery processes. |
| **IT Core / AD & Exchange** | H / H / H | **12 h** | **4 h** | Critical | Authentication and email underpin IT, VPN and applications. |
| **OT Production Networks** | M / H / H | **8 h** | **4 h** | Critical | Disruption can halt production and automotive deliveries. |

The figures are proposed interview targets and must be confirmed by the CISO and Plant Manager.

## 4.3 Top five interview questions

1. **MTPD:** At what point would the ERP, AD/Exchange or production outage cause irreversible financial, contractual or safety harm?
2. **Dependencies:** Which applications, identities, suppliers and OT segments depend on each service?
3. **Restoration:** Can ERP and OT recover independently, and which manual workarounds remain available during the RTO window?
4. **Data:** What is the latest tolerable data-loss point for ERP, customer records and production parameters?
5. **Minimum service:** What usable production level is required at the MTPD limit: partial line operation, manual control or full shutdown?

## Live interview record

**CISO / Plant Manager role:** Confirm MTPD, RTO, dependencies, data-loss tolerance and the minimum acceptable production service.
