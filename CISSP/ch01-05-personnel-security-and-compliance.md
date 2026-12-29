# Chapter 1 (Part 5): Personnel Security, Third Parties & Compliance

> Source: *CISSP All-in-One Exam Guide* — Chapter 1: Cybersecurity Governance (pp. 33–40 notes).

## 1. Preventive & Detective Personnel Controls
- **Separation of Duties (SoD):** Prevents a single individual from completing a critical task alone; fraud under SoD requires **collusion**.
- **Split Knowledge:** No single person holds all details/secrets needed to complete a task.
- **Dual Control:** Two authorized individuals must actively participate together to execute an action.
- **$m\text{ of }n$ / Quorum Authentication:** Requires $m$ out of $n$ authorized parties (avoiding $n$ too large to limit collusion, and avoiding $m = n$ to prevent single-point lockouts).
- **Job Rotation:** Detective administrative control that limits long-term concentration of power and uncovers anomalies.
- **Mandatory Vacations:** Periodic absence (typically two weeks) for sensitive roles—and administrative leave during investigations—to expose hidden fraud.

## 2. Employee Lifecycle
| Stage | Key Security Actions |
| :--- | :--- |
| **Screening & Hiring** | Role-proportional background checks (criminal, credit, education, employment, references, ID, immigration, licenses, drug tests) & cultural fit. |
| **Agreements** | Signed employment contract referencing policies, **probationary period**, and **NDAs** (establishes notice and legal enforceability). |
| **Onboarding** | Security awareness training, policy acknowledgment, badges/tokens, and account provisioning. |
| **Transfers & Role Changes** | Remove old/stale privileges on promotions or transfers (prevent privilege creep); enforce least privilege. |
| **Termination (Offboarding)** | Escorted exit, surrender badges/keys/assets, exit interview (if pre-agreed/tied to severance), immediate account disablement & password resets. |

## 3. Vendors, Consultants & Contractors
- Enforce service agreements with controls at least as stringent as internal standards (e.g., ISO 27001), verification mechanisms, and clear penalties.
- Alternatively, apply strict untrusted-party controls (escorts, VDI, restricting sensitive IP/PII).
- Coordinate with **Legal, HR, and Business Units** to manage **downstream liability** from third-party breaches.

## 4. Compliance & Privacy Policies
- Align internal controls with applicable regulations (e.g., **HIPAA**, **PCI DSS**, **GDPR**).
- Audit for **policy conflicts** (e.g., encryption inspection/network monitoring vs. employee privacy expectations) to prevent lawsuits.