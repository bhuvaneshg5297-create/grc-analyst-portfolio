# Case Study: SS7 Global Title (GT) Spoofing Detection & ClickHouse Security Assessment

## 1. Business & Regulatory Problem
International SS7 signaling interconnects faced Global Title (GT) spoofing attacks, where malicious actors forged sender network addresses to intercept subscriber traffic, bypass roaming billing, and conduct signaling fraud. Detecting spoofing required high-speed ingestion of massive signaling logs using ClickHouse—a high-performance columnar database outside the company's approved technology stack—introducing strict data confidentiality and technology onboarding risks over sensitive telecom signaling telemetry.

## 2. Applicable Laws & Security Standards
- **GSMA FS.11 (SS7 Interconnect Security Monitoring & Firewall Guidelines):** Mandates real-time detection and blocking of illegitimate Global Title spoofing and unauthorized signaling messages.
- **ISO/IEC 27001:2022 Annex A 5.19 (Information Security in Supplier Relationships) & A 8.9 (Configuration Management):** Requires formal security risk assessment, hardening, and data leakage prevention before deploying unapproved software technologies.
- **NIST CSF 2.0 (GV.SC — Cybersecurity Supply Chain Risk Management & DE.AE — Adverse Event Analysis):** Governs third-party software security evaluation and real-time threat detection.

## 3. Approach & End-to-End SDLC Execution
- **GT Spoofing Detection Logic:** I defined signaling correlation rules comparing incoming SS7 SCCP Global Title origination addresses against authorized roaming partner ranges and subscriber location states, flagging spoofed signaling packets in real time.
- **New Technology Security Risk Assessment (ClickHouse):** Because ClickHouse was outside the standard enterprise arsenal, I led a targeted security and data leakage review prior to production deployment to protect confidential subscriber IMSIs, MSISDNs, and carrier routing tables.
- **Data Egress & Hardening Controls:** I enforced strict network segmentation placing ClickHouse inside an isolated internal VPC subnet with zero public internet exposure, disabled external telemetry phoning-home features, mandated TLS encryption in transit, enforced encryption at rest, and restricted query access via RBAC and audit logging.
- **Fraud & Security Escalation Workflow:** I integrated automated GT spoofing alerts into the Security and Fraud Operations workflow so teams blocked malicious signaling titles immediately.

## 4. Output & Business Importance
- **Deliverables:** Real-time SS7 GT Spoofing detection engine, ClickHouse Technology Security Assessment & Hardening Checklist, network isolation architecture, and automated signaling fraud alerts.
- **Business Value:** Protected international roaming revenue and subscriber privacy against SS7 signaling fraud while safely onboarding ClickHouse with zero confidential data leakage.

## 5. Security & Control Architecture Flow
```mermaid
flowchart TD
    A["Incoming SS7 International Signaling Traffic"] --> B["Signaling Ingestion & Correlation Filter"]
    B --> C{"GT Spoofing Detection Check<br>Verify Originating GT vs. Authorized Roaming Range"}
    C -->|"Spoofed GT Detected"| D["Flag Signaling Fraud Alert<br>Block Malicious Global Title"]
    C -->|"Legitimate Signaling"| E["Forward to Core Network"]
    
    B -->|Encrypted TLS Stream| F["Hardened ClickHouse Analytics Cluster<br>Isolated Private Subnet - Zero External Egress"]
    F --> G["Security & Fraud Forensics<br>RBAC + Encryption at Rest + Query Audit Logs"]
```
