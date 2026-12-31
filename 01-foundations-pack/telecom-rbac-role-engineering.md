# Case Study: Greenfield RBAC Design & Legacy Access Migration for Telecom Portals

## 1. Business & Regulatory Problem
A newly launched Roaming Management Portal lacked an access governance framework, while a revamped enterprise Pricing Tool suffered from privilege creep caused by redundant legacy roles accumulated over years of updates. Excessive permissions created Segregation of Duties (SoD) conflicts where commercial users could alter critical routing and tariff configurations without approval, posing direct financial and operational risk.

## 2. Applicable Security Frameworks & Standards
- **ISO/IEC 27001:2022 Annex A 5.15 (Access Control) & A 5.18 (Access Rights):** Mandates formal provisioning, least-privilege assignment, and periodic review of user access rights.
- **NIST CSF 2.0 (PR.AA-05 — Access Permissions & Authorizations):** Requires enforcing Least Privilege and Segregation of Duties across enterprise applications.
- **SOC 2 Type II (CC6.1 & CC6.3 — Logical Access Controls):** Governs role-based authorization boundaries and controlled access modifications.

## 3. Approach & End-to-End SDLC Execution
- **Greenfield Role Architecture (Roaming Management Portal):** I analyzed end-to-end roaming workflows across Operations, Commercial, and Finance teams to architect a clean RBAC matrix from scratch, defining strict read, write, and approve boundaries per functional module.
- **Access Rationalization (Pricing Tool):** I audited legacy permissions on the revamped Pricing Tool, consolidating overlapping roles and eliminating obsolete administrative entitlements to enforce the Principle of Least Privilege.
- **Segregation of Duties (SoD) Guardrails:** I embedded maker-checker guardrails into high-risk workflows—for example, separating tariff creation from tariff publication so a Commercial Analyst can draft inter-operator roaming rates while only a Commercial Manager can approve and push rates to production.
- **Zero-Downtime User Migration:** I mapped every existing user profile from the legacy permission model to the new RBAC matrix, executed parallel UAT validation with business leads, and migrated all active accounts cleanly without disrupting live commercial operations.

## 4. Output & Business Importance
- **Deliverables:** Greenfield RBAC matrix for the Roaming Management Portal, rationalized role taxonomy for the Pricing Tool, SoD guardrail rules, and a zero-downtime user migration runbook.
- **Business Value:** Eliminated unauthorized tariff manipulation risks, closed audit findings around privilege creep, enforced clean Segregation of Duties, and delivered seamless user transition with zero business downtime.

## 5. Security & Control Architecture Flow
```mermaid
flowchart TD
    subgraph LegacyState [Before: Privilege Creep & SoD Risk]
        L1[Legacy Over-Privileged User] -->|Single Role| L2[Create Tariff + Approve + Publish to Production]
    end

    subgraph TargetState [After: Rationalized RBAC & Maker-Checker Guardrails]
        U1[Commercial Analyst - Maker] -->|Draft Only| M1[Create / Edit Roaming Tariff]
        M1 -->|Pending Approval Queue| G1{Segregation of Duties Gate}
        U2[Commercial Manager - Checker] -->|Approve Only| G1
        G1 -->|Approved & Logged| M2[Publish Tariff to Production]
    end

    LegacyState -->|Zero-Downtime Role Mapping & UAT| TargetState
```

