# Case Study: Dynamic PII & OTP Masking for Campaign & Transactional Logs

## 1. Business & Regulatory Problem
Campaign logs and service message payloads across the CPaaS platform exposed sensitive Personally Identifiable Information (PII)—including subscriber mobile numbers, customer names, and live One-Time Passwords (OTPs)—in plain text across UI dashboards and operational logs. Unmasked visibility created severe data exposure risks, insider threat vulnerabilities, and non-compliance with global privacy mandates, while complete redaction blocked support engineers from performing root cause analysis (RCA) on failed deliveries.

## 2. Applicable Laws & Security Standards
- **GDPR Article 5(1)(c) (Data Minimization) & Article 32 (Security of Processing):** Mandates limiting personal data exposure strictly to what is necessary and applying pseudonymization safeguards.
- **India Digital Personal Data Protection (DPDP) Act 2023 (Section 8 — General Obligations of Data Fiduciary):** Requires reasonable security safeguards to prevent personal data breaches.
- **ISO/IEC 27001:2022 Annex A 8.11 (Data Masking):** Requires masking techniques to limit exposure of sensitive data in accordance with access control policies.
- **PCI-DSS & OWASP Top 10 (A02 — Cryptographic Failures / Sensitive Data Exposure):** Prohibits plaintext display and logging of authentication credentials and OTP tokens.

## 3. Approach & End-to-End SDLC Execution
- **Data Classification & Sensitivity Tiering:** I audited campaign and transactional message schemas to classify high-risk fields, separating authentication secrets (OTPs) from subscriber identifiers (MSISDNs, names, email addresses).
- **Partial Masking Specifications:** I defined deterministic partial masking requirements—retaining the country code and last four digits of mobile numbers (`+91-XXXXXX4821`) while redacting OTP values (`******`)—to enable engineering root cause analysis without exposing full PII.
- **Role-Based Unmasking Governance:** I designed RBAC visibility rules ensuring standard operations and support teams viewed masked data by default while restricting unmasked access to authorized compliance officers under logged justification.
- **Security UAT & Export Verification:** I executed end-to-end UAT across UI screens, downloadable CSV reports, and operational log outputs to confirm zero plaintext leakage across all channels.

## 4. Output & Business Importance
- **Deliverables:** Automated PII and OTP masking engine, data classification matrix, role-based visibility rules, and sanitized export templates.
- **Business Value:** Eliminated plaintext OTP interception and subscriber PII exposure, achieved compliance with GDPR Article 32 and India's DPDP Act, and preserved full Tier-2 debugging efficiency without compromising subscriber privacy.

## 5. Security & Control Architecture Flow
```mermaid
flowchart LR
    A["Raw Campaign / Transactional Payload<br>MSISDN: +919876544821 - OTP: 839201"] --> B["Data Classification & Masking Engine"]
    B --> C["Dynamic Masking Rules<br>MSISDN -> +91-XXXXXX4821<br>OTP -> ******"]
    C --> D["UI Dashboards & CSV Exports"]
    C --> E["Operational RCA Logs<br>Tail Digits & Correlation ID Preserved"]
    
    F["User Requests Unmasked View"] --> G{"RBAC Authorization Check"}
    G -->|"Standard Support / Ops"| H["Deny - Masked View Enforced"]
    G -->|"Authorized Compliance Officer"| I["Log Justification & Grant Audited View"]
```

