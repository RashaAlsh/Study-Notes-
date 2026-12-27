# Chapter 1 (Part 3): Organizational Roles & Responsibilities

> Source: *CISSP All-in-One Exam Guide* — Chapter 1: Cybersecurity Governance (pp. 18–25 notes).

## 1. Management Layers & Accountability
- **Senior Management:** Understands vision and business goals; **always carries ultimate responsibility** for the organization.
- **Functional Management:** Understands department-level roles and how security impacts specific units.
- **Operational Managers & Staff:** Closest to daily operations, technical configurations, and productivity impact.

> **Exam Rule:** Executives can delegate *tasks*, never *ultimate responsibility*.

---

## 2. Executive Management (C-Suite)
| Role | Core Focus |
| :--- | :--- |
| **CEO** | Day-to-day leadership, strategy, budgets, partnerships; accountable for **due care** and **due diligence**. |
| **CFO** | Accounting, financial structure, forecasting, budgeting, and regulatory financial statements. |
| **CIO** | Strategic use and management of IT; bridges technology operations with business strategy. |
| **CPO** | Protecting customer/employee **PII**, privacy law compliance, policies, and third-party privacy reviews (often reports to CSO). |
| **CSO** | Business-wide risk mitigation (physical + IT **convergence**), legal/regulatory compliance, and business continuity. |
| **CISO** | Technology-focused information security leader (when both exist, **CISO typically reports to CSO**). |

### Executive Liability & Key Distinctions
- **Sarbanes-Oxley Act (SOX):** Enacted after Enron/WorldCom; holds CEO & CFO **personally liable** (fines/prison) for financial reporting failures.
- **Real-World Cases Mentioned:** Joseph Sullivan (Uber CISO, 2020), Facebook ($100M fine, 2019), Jun Ying (Equifax CIO, 2019).
- **Privacy vs. Security:**
  - *Privacy:* Level of control an individual expects over releasing their sensitive data (**PII**).
  - *Security:* The mechanisms/controls put in place to enforce that control.

---

## 3. Operational & Data-Centric Roles
| Role | Type | Key Responsibilities |
| :--- | :--- | :--- |
| **Data Owner** | Business | Determines data **classification**, security/backup requirements, and approves access requests. Delegates daily maintenance to Custodian. *(In outsourcing, contract must keep data ownership with the organization).* |
| **Data Custodian** | Technical (IT/Sec) | Day-to-day protection: implementing controls, regular backups, integrity checks, restorations, and retaining logs. |
| **System Owner** | System/App | Manages one or more systems holding data; integrates security into purchasing/development, patching, and vulnerability reporting. |
| **Security Administrator** | Technical | Configures/maintains firewalls, IDS/IPS, anti-malware, DLP, and provisions accounts per Data Owner directives. |
| **Supervisor (User Manager)** | Management | Accountable for staff activity; notifies Security Admin immediately on hires, transfers, suspensions, or terminations. |
| **Change Control Analyst** | Operational | Approves/rejects changes to networks, systems, or software to prevent introducing vulnerabilities. |
| **Data Analyst** | Data/Arch | Ensures logical data structures, separation (e.g., payroll vs. inventory), and standardized naming schemes. |
| **User** | End-User | Uses data for work tasks; follows operational security procedures to preserve CIA. |
| **Auditor** | Oversight | Periodically verifies compliance with policies, laws, and controls (internal or external/regulatory). |

---

## 4. Why So Many Roles?
Not every organization has a separate person for every title (smaller firms wear multiple hats). What matters is a **clear organizational structure** defining responsibilities, lines of authority, communication, and enforcement capabilities.