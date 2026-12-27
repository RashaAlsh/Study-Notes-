# Chapter 1 (Part 4): Security Policies, Standards, Baselines, Guidelines & Procedures

> Source: *CISSP All-in-One Exam Guide* — Chapter 1: Cybersecurity Governance (pp. 25–33 notes).

## 1. ISMS vs. Enterprise Security Architecture
- **ISMS (e.g., ISO/IEC 27000 series):** Outlines *what* controls are required (risk mgmt, BCP, data protection, auditing) and how to manage them across their lifecycle.
- **Enterprise Security Architecture:** Illustrates *how* those components are integrated across business layers (infrastructure, application, component, business) instead of existing in silos.

---

## 2. Documentation Hierarchy (Figure 1-3)
| Document | Nature | Purpose | Example |
| :--- | :--- | :--- | :--- |
| **Policy** | Mandatory (Strategic) | High-level management intent; **technology-independent** | "All confidential customer data must be protected." |
| **Standard** | Mandatory (Tactical) | Specific, measurable rules/technologies to enforce policy | "Encrypt DBs with AES-256 at rest and use IPSec in transit." |
| **Baseline** | Mandatory / Reference | Minimum required security floor or point-in-time comparison | "All accounting systems must meet EAL4; staff must wear ID badges." |
| **Procedure** | Mandatory (Operational) | Detailed **step-by-step** tasks (lowest level in the chain) | "How to configure AES-256 and IPSec step-by-step." |
| **Guideline** | Optional / Recommended | Flexible best practices when no specific standard applies | "How to handle accidentally corrupted data during transit." |

---

## 3. Policy Levels & Categories
### Hierarchy of Policies
1. **Organizational (Master) Policy:** Top-level scope, goals, risk appetite, roles, and enforcement.
2. **Issue-Specific (Functional) Policy:** Detailed rules for a specific topic (e.g., Email policy, Acceptable Use, Access Control, Data Protection).
3. **System-Specific Policy:** Decisions tied to specific computers, networks, or applications (e.g., database lockdown or laptop security).

### Types of Policies
- **Regulatory:** Detailed rules required by industry laws/standards (HIPAA, GLBA, SOX, PCI DSS).
- **Advisory:** Strongly advises expected behaviors and outlines consequences of noncompliance.
- **Informative:** Educational/informational only (not enforceable).

---

## 4. Key Characteristics & Legal Considerations
- **Business-Driven:** Business objectives must drive security policies—not the other way around.
- **Lifecycle:** Written clearly, placed under **version control**, easily accessible (e.g., intranet portal), and reviewed regularly or after major changes (M&A, new business models).
- **HR & Legal Involvement:** Crucial for enforcement and handling noncompliance.
- **Liability & Due Care:** Policies that exist only on paper create legal risk. Employees must be informed of expectations and consequences (via awareness training, banners, manuals) so enforcement holds up in court.