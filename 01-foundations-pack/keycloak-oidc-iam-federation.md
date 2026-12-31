# Case Study: Enterprise Identity Federation & RBAC Governance via Keycloak (IAM Security)

## 1. Business & Regulatory Problem
Enterprise customers accessing multiple products within our ecosystem maintained separate local credentials and authenticated repeatedly across portals. Fragmented identity management created credential fatigue, password reuse, delayed access revocation during customer employee offboarding, and inconsistent session security policies.

## 2. Applicable Security Frameworks & Standards
- **ISO/IEC 27001:2022 Annex A 5.15 (Access Control) & A 5.17 (Authentication Information):** Requires centralized authentication governance and secure credential handling.
- **NIST CSF 2.0 (PR.AA — Identity Management, Authentication, and Access Control):** Mandates centralized identity verification and token-based session enforcement.
- **OWASP ASVS (V2 — Authentication & V3 — Session Management):** Governs OpenID Connect (OIDC) token security, PKCE flows, and Single Logout propagation.

## 3. Approach & End-to-End SDLC Execution
- **OIDC Federation Requirements:** I authored functional and security requirements to onboard the CPaaS portal as an OpenID Connect (OIDC) client with the Keycloak engineering team, eliminating local password storage on the application.
- **Realm, Claim & Token Specifications:** I defined Keycloak token claim requirements—specifying verified `tenant_id` and `role` attributes—to enforce multi-tenant isolation during SSO handshakes.
- **Granular RBAC & Least Privilege:** I designed the Role-Based Access Control (RBAC) matrix mapping Keycloak roles to CPaaS application permissions (Tenant Admin, Campaign Manager, Billing Viewer), enforcing strict separation of duties.
- **Session & Single Logout (SLO) Controls:** I established session timeout rules and back-channel Single Logout (SLO) requirements so revoking a user in the primary portal immediately terminates active CPaaS sessions.
- **Security UAT & Assurance Validation:** I authored and executed end-to-end UAT test cases verifying cross-tenant isolation, expired session handling, and Just-in-Time (JIT) user provisioning prior to production release.


## 4. Output & Business Importance
- **Deliverables:** Production Keycloak OIDC SSO integration, standardized RBAC role-mapping matrix, automated user provisioning and deprovisioning workflows, and centralized IAM audit logs.
- **Business Value:** Eliminated duplicate credential attack surfaces, guaranteed instant access revocation when customer staff departed, and accelerated multi-product enterprise adoption.

## 5. Security & Control Architecture Flow
```mermaid
sequenceDiagram
    actor User as Enterprise Customer
    participant PortalA as Primary Product Portal
    participant KC as Keycloak IAM (IdP)
    participant CPaaS as CPaaS Portal (OIDC Client)

    User->>PortalA: Authenticates via Keycloak SSO
    PortalA->>KC: Validates Credentials & Issues Session
    User->>CPaaS: Switches to CPaaS Portal
    CPaaS->>KC: OIDC Authorization Request (PKCE)
    KC-->>CPaaS: Returns Signed JWT (tenant_id + RBAC roles)
    CPaaS->>CPaaS: Validates JWT Signature & Maps Tenant Permissions
    CPaaS-->>User: Grants Least-Privilege Access (Zero Local Passwords)
    
    Note over PortalA,CPaaS: Single Logout (SLO) Enforcement
    User->>PortalA: Logs Out / Admin Revokes User
    PortalA->>KC: Terminates Realm Session
    KC->>CPaaS: Back-Channel SLO Propagation
    CPaaS->>CPaaS: Immediately Invalidates Active Token
```

