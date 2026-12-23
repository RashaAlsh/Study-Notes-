# CISSP Domain 1: Security and Risk Management 

> Study notes structured for quick revision, interview framing, and reference.

## 1. Core Security Concepts

### CIA Triad & Extensions
- **Confidentiality:** Preventing unauthorized disclosure (controls: encryption, ACLs, IAM/RBAC).
- **Integrity:** Ensuring data accuracy, completeness, and authorized modification (controls: hashing, digital signatures, version control).
- **Availability:** Ensuring timely and reliable access to systems and data (controls: redundancy, failover, patching, DDoS mitigation).
- **Authenticity:** Verifying the claimed identity of a user, process, or device.
- **Non-repudiation:** Cryptographic or audit proof that an action occurred and cannot be denied.

### Governance vs. Management
| Dimension | Governance | Management |
| :--- | :--- | :--- |
| **Owner** | Board / Executive leadership | Security & IT managers |
| **Focus** | Direction, alignment, accountability, risk appetite | Execution, operations, resource allocation, metrics |
| **Artifact** | Charters, enterprise policies, compliance mandates | Plans, SOPs, KPIs/KRIs, remediation tracking |

---

## 2. Document Hierarchy
1. **Policy (Mandatory):** High-level management intent ("what" and "why").
2. **Standards (Mandatory):** Specific rules/technologies to enforce policy.
3. **Baselines (Mandatory/Target):** Minimum security configuration floor.
4. **Guidelines (Advisory):** Recommended best practices ("how" with flexibility).
5. **Procedures (Mandatory for ops):** Step-by-step operational runbooks.

---

## 3. Risk Management Lifecycle
1. **Identify Assets & Valuation:** Business impact drives protection priority.
2. **Identify Threats & Vulnerabilities:** Threat = potential cause; Vulnerability = weakness.
3. **Assess Risk:** Likelihood × Impact (Qualitative matrices or Quantitative formulas).
4. **Treat Risk:**
   - **Mitigate / Reduce:** Apply controls (technical, administrative, physical).
   - **Transfer:** Insurance, outsourcing, SLAs (residual risk still remains).
   - **Accept:** Formal sign-off when cost exceeds impact or within risk appetite.
   - **Avoid:** Eliminate the activity/system generating the risk.
5. **Monitor & Review:** Continuous updates as threat landscape and architecture change.

### Quantitative Risk Formulas (Exam Essentials)
- **AV:** Asset Value
- **EF:** Exposure Factor (% of asset lost in an incident)
- **SLE:** `AV × EF` (Single Loss Expectancy)
- **ARO:** Annualized Rate of Occurrence (expected frequency per year)
- **ALE:** `SLE × ARO` (Annualized Loss Expectancy)

---

## 4. Personnel Security & Ethics
- **Hiring & Onboarding:** Background checks (proportional to role/clearance), NDA, least privilege from day one.
- **Operations:** Separation of Duties (SoD), mandatory vacations, job rotation (fraud detection).
- **Offboarding:** Immediate revoking of IAM/SSO access, token invalidation, asset return.
- **ISC2 Code of Ethics Canons (Priority Order):**
  1. Protect society, the common good, necessary public trust and confidence, and the infrastructure.
  2. Act honorably, honestly, justly, responsibly, and legally.
  3. Provide diligent and competent service to principals.
  4. Advance and protect the profession.

---

## 5. Quick Exam Mindset Checks
- Prefer **business alignment** over purely technical fixes.
- Distinguish **risk treatment** from **residual risk** (accountability never disappears via transfer).
- Map IAM controls (MFA, PAM, lifecycle provisioning) back to **CIA + Non-repudiation**.