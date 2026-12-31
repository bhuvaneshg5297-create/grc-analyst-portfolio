# Case Study: Privileged Access Governance & Customer-Approved MFA for Support Impersonation (PAM)

## 1. Business & Regulatory Problem
The Indian instance of the CPaaS platform included a user-impersonation feature ("Sniff Login") allowing support engineers to enter customer accounts directly to troubleshoot failed campaigns. Carrying this unauthenticated capability into the European instance created a severe GDPR unauthorized access violation, allowing internal staff to view EU personal data and message logs without explicit customer consent.

## 2. Applicable Laws & Security Standards
- **GDPR Article 32 (Security of Processing):** Mandates strict technical access controls and confidentiality safeguards over personal data.
- **GDPR Article 28(3)(a) (Processor Obligations):** Prohibits a Data Processor from accessing customer personal data without documented instructions from the Data Controller.
- **ISO/IEC 27001:2022 Annex A 8.2 (Privileged Access Rights) & A 8.15 (Logging):** Requires strict privilege restriction, approval workflows, and tamper-evident audit trails.
- **Zero Trust & Just-in-Time (JIT) Access:** Mandates time-bound, explicitly approved privileged sessions.

## 3. Approach & End-to-End SDLC Execution
- **Proactive Risk Identification:** Identified the unauthenticated impersonation functionality during the EU deployment review as a critical privacy and compliance blocker prior to go-live.
- **Cross-Functional Risk Alignment:** Aligned Legal, Engineering, and Support Leadership to eliminate unauthorized data exposure while preserving Tier-2 live campaign debugging capabilities.
- **Privileged RBAC Hardening:** Revoked impersonation permissions from the general support pool and restricted execution rights strictly to a vetted group of senior support specialists.
- **Customer-Approved Step-Up Authentication:** Redesigned the workflow to require explicit customer authorization. When a senior specialist requests access, the system dispatches an approval prompt and time-sensitive OTP to the customer account owner. The system grants scoped session access only after customer verification, automatically terminates the session after a fixed timeout, and logs the agent ID, tenant ID, timestamp, and customer approval reference.

## 4. Output & Business Importance
- **Deliverables:** Hardened Privileged Access RBAC matrix, Customer-Approved Step-Up MFA workflow, time-bound JIT session controls, and immutable privileged access audit logs.
- **Business Value:** Prevented a critical GDPR Article 28 and Article 32 breach across the EU instance, protected live troubleshooting operations, and strengthened enterprise customer trust during security due diligence.

## 5. Security & Control Architecture Flow
```mermaid
sequenceDiagram
    actor Agent as Senior Support Specialist
    participant CPaaS as CPaaS Admin Module
    participant Owner as EU Customer Account Owner
    participant Audit as Immutable PAM Audit Log

    Agent->>CPaaS: Requests Impersonation (Sniff Login)
    CPaaS->>CPaaS: Verifies Restricted Senior Support RBAC Role
    CPaaS->>Owner: Dispatches Approval Prompt + Time-Bound OTP
    Owner-->>CPaaS: Approves Request & Submits OTP
    CPaaS->>Audit: Logs Agent ID, Tenant ID, Timestamp & Approval ID
    CPaaS-->>Agent: Grants Scoped, Time-Limited JIT Session
    Note over Agent,CPaaS: Session Auto-Terminates at Timeout Expiry
```

