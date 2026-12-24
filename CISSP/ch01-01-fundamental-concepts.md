# Chapter 1 (Part 1): Fundamental Cybersecurity Concepts & Terms

> Source: *CISSP All-in-One Exam Guide* — Chapter 1: Cybersecurity Governance (pp. 4–8 notes).

## 1. Core Information System Pillars
Information systems combine **people, processes, and technologies** operating on information. Security objectives focus on:
- **CIA Triad:** Confidentiality, Integrity, Availability.
- **Supporting Objectives:** Authenticity, Nonrepudiation.

## 2. Security Objectives Breakdown
| Objective | Core Meaning | Threat / Failure Examples | Key Controls Mentioned |
| :--- | :--- | :--- | :--- |
| **Confidentiality** | Prevent unauthorized disclosure/access across storage, transit, and processing | Network monitoring, shoulder surfing, credential theft, breaking encryption, social engineering | Encryption (at rest & in transit), strict access control, data classification, awareness training |
| **Integrity** | Prevent unauthorized or erroneous modification of assets/data | Malware/backdoors, accidental deletion of config files, erroneous data entry/DB edits | Hashing, configuration management, change control, access controls, digital signing, CRC |
| **Availability** | Ensure timely, reliable access and fast recovery from disruptions | Outages, environmental/hardware failures, physical theft/attacks | RAID, clustering, load balancing, redundant power/data lines, backups, disk shadowing, failover, rollback |

## 3. Authenticity vs. Nonrepudiation
- **Authenticity:** Proves *who* an entity is at a given point in time (e.g., TLS + digital certificates, credential hash verification).
- **Nonrepudiation:** Provides historical/verifiable proof that an entity performed or agreed to an action so it cannot be denied later (commonly via digital signatures).

> **Exam Distinction:** Authenticity = identity at a moment in time; Nonrepudiation = accountability/proof of a past action.

## 4. Balanced Security
- Organizations often over-focus on **Confidentiality** and overlook Integrity or Availability until an incident occurs.
- Controls must match asset criticality (e.g., IP/trade secrets vs. transaction accuracy vs. e-commerce uptime).

## 5. Foundational Risk Terms
- **Vulnerability:** A weakness (software, hardware, procedural, or human) that can be exploited.
- **Threat:** Any potential danger associated with exploiting a vulnerability.
- **Threat Agent (Threat Actor):** The entity (insider, intruder, or process) that exploits a vulnerability.