# Case Study: Enterprise Identity Federation & RBAC Governance via Keycloak (IAM Security)

## 1. Business & Regulatory Problem
Enterprise customers accessing multiple products within our ecosystem maintained separate local credentials and authenticated repeatedly across portals. Fragmented identity management created credential fatigue, password reuse, delayed access revocation during customer employee offboarding, and inconsistent session security policies.

## 2. Applicable Security Frameworks & Standards
- **ISO/IEC 27001:2022 Annex A 5.15 (Access Control) & A 5.17 (Authentication Information):** Requires centralized authentication governance and secure credential handling.
- **NIST CSF 2.0 (PR.AA — Identity Management, Authentication, and Access Control):** Mandates centralized identity verification and token-based session enforcement.
- **OWASP ASVS (V2 — Authentication & V3 — Session Management):** Governs OpenID Connect (OIDC) token security, PKCE flows, and Single Logout propagation.

## 3. Approach & End-to-End SDLC Execution
- **OIDC Federation Architecture:** Partnered directly with the Keycloak engineering team to onboard the CPaaS portal as a confidential OpenID Connect (OIDC) client, eliminating local password storage on the CPaaS application.
- **Realm, Client & Claim Configuration:** Defined Keycloak realm policies, client scopes, and custom JWT token mappers to pass verified `tenant_id` and `role` attributes securely during authentication.
- **Granular RBAC & Least Privilege:** Designed the Role-Based Access Control (RBAC) matrix mapping Keycloak realm and client roles directly to CPaaS application permissions (Tenant Admin, Campaign Manager, Billing Viewer), enforcing strict separation of duties.
- **Token Lifecycle & Single Logout (SLO):** Established short-lived access token TTLs, refresh token rotation policies, and back-channel Single Logout (SLO) workflows so revoking a user in the primary portal immediately terminates active CPaaS sessions.
- **Security UAT & Penetration Validation:** Executed end-to-end UAT test cases verifying JWT signature validation, cross-tenant token isolation, expired session handling, and automated Just-in-Time (JIT) user provisioning.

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

