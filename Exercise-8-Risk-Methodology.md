# Group 2 — Exercise 8: Lean Risk Assessment & Treatment Process

**Group:** B  
**Participants:** Pablo Ruano, Zakir Rehman, Hariharan Kumar, Vivek Kumar

## 8.1 Scope and roles

The assessment covers only the threats and controls identified in Exercises 5–7. It addresses ERP, IT Core systems, and OT networks.

| Role | Responsibility |
|---|---|
| **CISO** | Owns the cyber-risk methodology and confirms control gaps. |
| **CIO** | Confirms IT feasibility and recovery implementation. |
| **Business/Production Risk Owners** | Validate impact, MTPD, RTO, RPO, and operational minimum service. |
| **CISO Team** | Scores risks, records decisions, and reviews residual risk quarterly. |

## 8.2 5×5 likelihood × impact matrix

| Likelihood \ Impact | 1 — Minor | 2 — Moderate | 3 — Significant | 4 — Major | 5 — Severe |
|---|---:|---:|---:|---:|---:|
| **5 — Almost certain** | 🟨 5 | 🟧 10 | 🟧 15 | 🟥 20 | 🟥 25 |
| **4 — Likely** | 🟩 4 | 🟨 8 | 🟧 12 | 🟥 16 | 🟥 20 |
| **3 — Possible** | 🟩 3 | 🟨 6 | 🟨 9 | 🟧 12 | 🟧 15 |
| **2 — Unlikely** | 🟩 2 | 🟩 4 | 🟨 6 | 🟨 8 | 🟧 10 |
| **1 — Rare** | 🟩 1 | 🟩 2 | 🟩 3 | 🟩 4 | 🟨 5 |

**Colour key:** 🟩 **Low:** 1–4; 🟨 **Moderate:** 5–9; 🟧 **High:** 10–15; 🟥 **Critical:** 16–25.

- **Critical and High:** Mandatory treatment with an owner and due date.
- **Moderate:** May be formally accepted only by the CISO and relevant Business/Production Risk Owner.
- **Low:** Monitored and may be accepted by the CISO.

## 8.3 Lean assessment and treatment workflow

1. **Identify:** Select an Exercise 5 threat and affected ERP, IT Core, or OT asset.
2. **Check controls:** Compare Exercise 6 controls and Exercise 7 coverage against the live implementation.
3. **Score inherent risk:** Assess likelihood and impact before compensating controls.
4. **Decision:** Treat, avoid, transfer, or formally accept the risk.
5. **Act:** Define a concrete mitigation using the existing measurable controls.
6. **Validate:** Record residual risk, owner, due date, evidence, and CISO/Risk Owner approval.

Reviews occur quarterly, and immediately after a material incident, control failure, supplier change, or production-network change.
