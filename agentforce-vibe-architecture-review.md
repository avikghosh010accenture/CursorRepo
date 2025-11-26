## Agentforce Vibe Enablement for Canadian Health Sector – Architecture Review Dossier

### 1. Document Control
- **Audience:** Salesforce Architectural Review Board, Client CTO Office, Privacy & Security Officers  
- **Authors:** Delivery Architecture Team – Salesforce Industries CoE  
- **Last Updated:** Nov 26, 2025  
- **Related Artifacts:** Solution Blueprint v2.3, MuleSoft API Catalog, Threat Model STRIDE-2025-11  

### 2. Executive Summary
The client seeks to modernize clinical contact-center operations with conversational AI while complying with strict Canadian health privacy regulations (PIPEDA, PHIPA, HIA, provincial acts). Agentforce Vibe for Development (AF-Vibe) is proposed as the low-risk entry point to operationalize AI copilots for developers and clinical knowledge workers. The solution layers AF-Vibe on top of the Salesforce Health Cloud stack, reuses MuleSoft + Data Cloud pipelines, and enforces Canadian data residency through Hyperforce Toronto. AI workloads leverage Shield, Einstein Trust Layer, and private inference endpoints to keep PHI within Canadian jurisdiction. The roadmap starts with dev enablement, then expands to agent assist and patient self-service bots once governance proves effective.

### 3. Business Drivers & Success Criteria
- **Drivers:** Reduce manual case triage, accelerate change delivery, improve auditability, maintain zero data residency violations.  
- **KPIs:** 35% faster requirements-to-deployment cycle, 20% reduction in handle time for complex cases, <0.5% hallucination rate in agent responses, 100% encryption coverage for PHI at rest/in transit.  
- **Non-Functional Targets:** 99.9% availability SLO for AF-Vibe APIs, P95 latency < 800 ms for AI prompts, compliance attestation quarterly.  

### 4. Solution Scope
1. **Phase 1 (0‑3 months):** AF-Vibe developer cockpit, pattern catalog, trust layer integration, sandbox-only data.  
2. **Phase 2 (3‑9 months):** Agent Assist copilot in Service Console, safe knowledge retrieval from Health Cloud + Data Cloud.  
3. **Phase 3 (9‑18 months):** Patient-facing digital front door with bilingual LLM flows, expanded analytics & automation.  
Out-of-scope: EHR replacement, data center buildout, non-Canadian hosting, third-party messaging beyond approved channels.

### 5. Reference Architecture Overview
```mermaid
flowchart LR
  subgraph User Channels
    DevPortal(Dev Portal) -->|OAuth| AFVUI[Agentforce Vibe UI]
    AgentConsole(Service console) --> Copilot
  end
  subgraph Salesforce Hyperforce (Canada)
    AFVUI --> AFVCore{AF-Vibe Orchestrator}
    AFVCore -->|Prompt| TrustLayer(Einstein Trust Layer)
    TrustLayer --> VPCGen(AI Runtime VPC)
    AFVCore --> DataCloud[(Data Cloud)]
    AFVCore --> MuleSoftAPI(MuleSoft Anypoint APIs)
    MuleSoftAPI --> EHR(EHR Integration Layer)
  end
  subgraph Security
    TrustLayer --> Shield(Salesforce Shield)
    AFVCore --> EventBus(Platform Events & Audit Logs)
  end
```
Architecture emphasizes Canadian Hyperforce region, zero-trust connectivity (Private Connect), and shielded LLM inference endpoints.

### 6. Component Breakdown
- **Agentforce Vibe UI & Dev Cockpit:** LWC/Experience Cloud site providing curated prompts, blueprint templates, and governance guardrails. MFA enforced via SSO (Azure AD conditional access).  
- **AF-Vibe Orchestrator:** Custom Apex + Heroku (optional) micro-service handling prompt routing, context assembly, and invocation of Einstein Trust Layer policies.  
- **Einstein Trust Layer:** Performs prompt redaction, toxicity detection, data loss prevention, and secure hand-off to selected LLM (Salesforce-hosted or private Azure OpenAI).  
- **LLM Runtime:** Primary model = Salesforce o3 (Canadian region). Backup = Azure OpenAI GPT-4o mini via Private Connect; both configured for no data retention.  
- **Knowledge Sources:** Health Cloud clinical data, Data Cloud harmonized records, external EHR via HL7 FHIR APIs, approved document repositories (SharePoint, Veeva).  
- **Integration Fabric:** MuleSoft Anypoint VPC in Canada Central, leveraging TLS mutual auth and tokenized PHI (format-preserving encryption).  
- **Observability Stack:** Splunk (on-prem) via Event Monitoring Streaming API, plus Salesforce Data Cloud telemetry dashboards for usage KPIs.  

### 7. Data Classification & Residency
- **Data Types:** PHI (diagnoses, labs), PII (contact info), operational metadata, non-sensitive content.  
- **Residency Controls:** All PHI stored in Hyperforce Canada. LLM prompts containing PHI stay within Canadian VPC via Private Connect; cross-border transfers prohibited by Shield Field Audit Trail policies and Einstein Trust Layer geofencing.  
- **Masking:** Lower environments receive synthetic PHI generated via Data Cloud anonymization recipes; access to production PHI limited to on-call clinical SMEs.  

### 8. Security & Compliance Controls
- **Identity:** Azure AD SAML SSO + Just-In-Time provisioning to Salesforce; step-up MFA for privileged actions; SCIM for role lifecycle.  
- **Authorization:** Salesforce Health Cloud permission sets aligned to consent directives (e.g., Indigenous patient opt-outs). AF-Vibe cockpit uses Policy-Based Access Control enforcing least privilege.  
- **Encryption:** Shield Platform Encryption for PHI fields, Customer-Controlled Key (Hardware Security Module) hosted in Canadian KMS. TLS 1.3 for all endpoints, mTLS to MuleSoft/EHR.  
- **Monitoring:** Shield Event Monitoring -> Splunk for UEBA, near-real-time alerts on anomalous prompt activity.  
- **Compliance Mapping:** PIPEDA Schedule 1 principles, PHIPA Part V, HIPAA (for cross-border partners), SOC 2 Type II for managed services. Evidence stored in ComplianceQuest.  

### 9. Responsible AI & Governance
- **AI Guardrails:** Policy pack enforcing prompt filtering, RLHF-tuned refusal phrases, real-time hallucination scoring.  
- **Model Evaluation:** Quarterly bias & toxicity assessments using Canadian demographic datasets; results logged in Model Registry.  
- **Human-in-the-loop:** All AI-suggested updates require reviewer approval via DevOps Center; agent responses are suggested only, requiring manual send.  
- **Auditability:** Trace IDs link prompts, model versions, and user actions; stored 7 years to satisfy PHIPA retention.  

### 10. Integration & Data Flow Details
- **Northbound:** AF-Vibe exposes GraphQL endpoint for Dev Portal; integrates with Jira/Confluence via REST for requirement ingestion.  
- **Southbound:** MuleSoft orchestrates HL7 FHIR interactions to Cerner/Epic; publishes sanitized events to Event Bus for AF-Vibe contexts.  
- **Data Cloud:** Ingests from EHR nightly + streaming vitals feeds; harmonizes to Patient 360 data model; AF-Vibe accesses via Data Kits with row-level security.  
- **Cache Strategy:** Redis-backed session cache (Heroku or AWS ElastiCache via Private Connect) to hold ephemeral context <2 minutes, no PHI persisted long term.  

### 11. Environment & Deployment Topology
- **Environments:** Dev Sandboxes (partial data), QA Full Sandbox (synthetic PHI), Pre-Prod (shielded), Production (Hyperforce Canada).  
- **Connectivity:** VPN over Private Connect between client network and Hyperforce; separate peering for Azure OpenAI.  
- **CI/CD:** GitHub Enterprise -> Salesforce DevOps Center -> DX pipelines. Security scans (PMD, Snyk, Checkmarx) gate merges; Terraform manages MuleSoft infra.  
- **Release Cadence:** Bi-weekly for AF-Vibe cockpit, monthly for Einstein configurations, quarterly for major LLM upgrades.  

### 12. Testing Strategy
- **Unit & Integration:** Apex tests >85% coverage for orchestrator logic; MuleSoft MUnit for APIs.  
- **AI Evaluation:** Golden dataset prompts, toxicity regression, hallucination red-team drills every sprint.  
- **Performance:** Load tests for 1,000 concurrent prompts using k6 + Salesforce Performance Assistant.  
- **Compliance Testing:** Privacy Impact Assessment dry-run, penetration testing (CREST-certified) prior to go-live.  

### 13. Operations & Support
- **Runbooks:** Incident severity matrix aligned to ITIL; AI-specific playbooks (prompt leak, model drift).  
- **Monitoring KPIs:** Prompt latency, refusal rate, guardrail triggers, API error budget.  
- **Support Model:** L1 client service desk, L2 Salesforce Managed Services, L3 Salesforce Product Engineering.  

### 14. Rollout & Change Management
- **Enablement:** Trailhead modules, bilingual (EN/FR) micro-learnings, clinical champion workshops.  
- **Adoption Metrics:** Active dev users/week, agent satisfaction surveys, compliance audit pass rate.  
- **Change Governance:** CAB augmented with AI Ethics Council, pre-deployment privacy sign-off, comms plan for unions/regulators.  

### 15. Risk Register (Top 5)
| ID | Risk | Impact | Likelihood | Mitigation |
|----|------|--------|------------|------------|
| R1 | LLM outputs leak PHI externally | High | Low | Trust Layer DLP, no-retention policy, redaction guardrails |
| R2 | Model bias affects Indigenous populations | Medium | Medium | Bias testing with representative datasets, Indigenous advisor review |
| R3 | Integration latency breaches SLAs | Medium | Medium | Async caching, MuleSoft autoscaling, proactive monitoring |
| R4 | Regulatory change (Ontario Bill 60 updates) | Medium | Low | Quarterly policy review, contract clauses for rapid updates |
| R5 | User resistance to AI tooling | Medium | Medium | Change mgmt plan, opt-in pilot, feedback loops |

### 16. Cost & Licensing Snapshot (FY25)
- Salesforce Health Cloud Enterprise (2,000 seats) – existing.  
- Agentforce Vibe add-on: \$1.2M ARR (includes Trust Layer).  
- MuleSoft VCore expansion: +4 VPCs in Canada Central.  
- Azure OpenAI reserved capacity (backup) – \$180K/yr with no data retention.  
- Services: 2 scrum teams + compliance SME (~\$2.3M).  

### 17. Decisions & Open Items
- **Approved:** Canadian residency requirement, Shield KMS ownership, phased rollout plan.  
- **Pending:** Selection of backup LLM provider (Azure vs Anthropic), finalization of Indigenous data stewardship clause, budget approval for bilingual content team.  
- **Next ARB Gate:** Validation of detailed data flow diagrams, completion of PIA, confirmation of SOC 2 reports from partners.  

### 18. Recommendations for ARB
1. Approve Phase 1 scope and funding contingent on completion of PIA and STRIDE threat model remedial actions.  
2. Mandate quarterly Responsible AI review with client’s Ethics Council.  
3. Require exit criteria (hallucination rate, latency, audit results) before expanding to patient-facing flows.  
4. Continue leveraging Hyperforce Canada and avoid U.S. data transit to maintain compliance posture.  

### 19. Appendices
- **A. Glossary:** AF-Vibe, PHI, PIPEDA, PHIPA, HIA, Trust Layer, Private Connect, etc.  
- **B. Related Standards:** NIST 800-53 Rev5 selected controls, ISO 27018 mapping, CSA Z246.7 for health data exchanges.  
- **C. References:** Salesforce Agentforce architecture guides, Health Cloud data model, MuleSoft HL7 accelerator, Canadian Centre for Cyber Security guidance on AI.  
