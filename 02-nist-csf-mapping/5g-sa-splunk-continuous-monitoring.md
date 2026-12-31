# Case Study: 5G SA Traffic Assurance & Splunk QoS Continuous Monitoring

## 1. Business & Regulatory Problem
Transitioning enterprise telecom operations to 5G Standalone (SA) networks introduced complex roaming traffic flows and stringent Quality of Service (QoS) SLA commitments. Network engineers and risk teams lacked unified operational visibility into signaling degradation, traffic anomalies, and SLA breaches, creating blind spots for service availability, revenue leakage, and regulatory uptime reporting.

## 2. Applicable Security Frameworks & Standards
- **NIST CSF 2.0 (DE.CM — Continuous Monitoring & PR.IR — Technology Infrastructure Resilience):** Mandates continuous telemetry analysis to detect anomalies, performance degradation, and availability threats.
- **ISO/IEC 27001:2022 Annex A 8.16 (Monitoring Activities) & A 5.30 (ICT Readiness for Business Continuity):** Requires continuous monitoring of network performance and capacity thresholds to maintain service availability.
- **SOC 2 Type II (A1.1 & A1.2 — Availability Criteria):** Governs capacity monitoring, anomaly detection, and SLA compliance tracking.

## 3. Approach & End-to-End SDLC Execution
- **5G SA Traffic Telemetry Architecture:** I mapped end-to-end 5G SA session and roaming traffic indicators into executive reporting views, tracking active subscriber sessions, slice utilization, and inter-operator traffic balances for commercial and operational governance.
- **Splunk QoS Monitoring for Network Engineering:** I designed real-time Splunk dashboards ingesting network element logs to track latency, packet loss, signaling error codes, and throughput thresholds across critical interconnect routes.
- **Proactive Threshold Alerting:** I established automated alert triggers mapped to contractual QoS SLAs so network engineers detected degradation early and initiated remediation before customer outages occurred.
- **Role-Scoped Operational Access:** I enforced role-based dashboard permissions ensuring network engineers accessed granular diagnostic logs while commercial stakeholders viewed aggregated SLA and traffic summaries.

## 4. Output & Business Importance
- **Deliverables:** 5G SA Traffic Reporting suite, real-time Splunk QoS monitoring dashboards, SLA threshold alerting rules, and role-scoped telemetry views.
- **Business Value:** Reduced mean time to detect (MTTD) network quality degradation, protected carrier SLA compliance, and delivered continuous availability assurance across 5G SA roaming operations.

## 5. Security & Control Architecture Flow
```mermaid
flowchart LR
    A["5G SA Core & Interconnect Elements"] --> B["Telemetry & Log Ingestion Pipeline"]
    B --> C["Splunk Real-Time Indexing"]
    C --> D["Network Engineering QoS Dashboards<br>Latency, Packet Loss, Error Codes"]
    C --> E["5G SA Traffic Reporting<br>Session Volume & Roaming Balances"]
    D --> F{"SLA Threshold Breach?"}
    F -->|"Threshold Exceeded"| G["Trigger Automated NOC Alert<br>Initiate Incident Response"]
    F -->|"Normal Operations"| H["Log Continuous Availability Evidence"]
```
