# Chapter 1 (Part 2): Security Governance, Alignment & Organizational Processes

> Source: *CISSP All-in-One Exam Guide* — Chapter 1: Cybersecurity Governance (pp. 10–18 notes).

## 1. Risk Relationship Model (Figure 1-1)
- **Threat Agent** → gives rise to a **Threat**
- **Threat** → exploits a **Vulnerability**
- **Vulnerability** → leads to a **Risk**
- **Risk** → can damage an **Asset** and cause an **Exposure**
- **Safeguard** → countermeasures **Exposure** and directly affects the **Threat**

---

## 2. Security Governance Principles
**Security governance** is the framework that ensures security goals are:
1. Set and expressed by **senior management**.
2. Communicated across all organizational levels.
3. Consistently applied, enforced, and measured (via oversight, standardized reporting, and metrics).

### Effective vs. Ineffective Governance (Table 1-1)
| Dimension | Company A (Effective) | Company B (Ineffective) |
| :--- | :--- | :--- |
| **Board Role** | Understands security is critical; demands quarterly updates | Sees security outside corporate governance & profit |
| **Executive Involvement** | CEO, CFO, CIO, CISO & BU managers meet monthly in risk committee | Treated as an IT/CISO-only responsibility |
| **Policies & Risk** | Acceptable risk level drives policies & activities | Boilerplate copied policies; signed without real alignment |
| **Structure** | Business unit managers own unit-level risk | Security operates in an isolated **silo** |
| **Accountability & ROI** | Enforced accountability; ROI & effectiveness reviewed continuously | No enforcement, no metrics, repeated mistakes |

### Complete Security Program (ISMS) Layers (Figure 1-2)
- **Strategic Management:** Governance model, regulations, laws, risk analysis & management, organizational security.
- **Tactical Management:** Policy development, auditing, vulnerability & threat management, metrics development, process management, data classification, business continuity.
- **Operational Management:** Policy compliance, physical/network/communication security, incident response, system life cycle security, use of metrics.

---

## 3. Aligning Security to Business Strategy
An **Enterprise Security Architecture** structures solutions, processes, and procedures across strategic, tactical, and operational layers to eliminate silos, redundant tools, and ad-hoc "one-off" fixes.

### SABSA Framework (High-Level Concept)
Layered framework mapping security from business context down to technical execution:
- **6 Layers:** Contextual → Conceptual → Logical → Physical → Component → Operational.
- **6 Questions at every layer:** What (Assets), Why (Motivation), How (Process), Who (People), Where (Location), When (Time).

> **Exam Tip:** Do not memorize SABSA cell-by-cell; understand *how* security aligns with business strategy.

### Core Alignment Outcomes
- **Strategic Alignment:** Meeting business drivers, legal, and regulatory needs. (IT = circulatory system; Security = immune system protecting the whole body).
- **Business Enablement:** Security allows the business to *"do new stuff safely"* (e.g., enabling remote work via VPNs or online banking via strong auth).
- **Process Enhancement:** Reviewing processes through a security lens to *"do stuff better"* — automating manual steps and removing duplication (**process reengineering**).

---

## 4. Major Organizational Processes
| Process | Security Implication & Key Action |
| :--- | :--- |
| **Mergers & Acquisitions (M&A)** | Acquiring a company means inheriting its security baggage (e.g., Verizon/Yahoo 2017 breach impact). Conduct **compromise assessments** and **ISMS audits**. |
| **Divestitures** | Selling an asset puts security on the receiving end of buyer audits. Remediate critical vulnerabilities, **segment** the ISMS for the divested unit, and involve **Legal**. |
| **Governance Committees** | Standing body reviewing security structures/practices and reporting directly to the Board. Acts as an ally to escalate issues needing executive backing. |