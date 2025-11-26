# ARB Presentation Outline: Agentforce for Canadian Healthcare

**Document ID:** ARB-2024-PRES-001  
**Version:** 1.0  
**Date:** November 2024  
**Duration:** 45 minutes + 15 minutes Q&A

---

## Presentation Overview

This document outlines the structure for presenting the Agentforce implementation proposal to the Salesforce Architectural Review Board (ARB).

---

## Slide Deck Structure

### Section 1: Opening (5 minutes)

---

#### Slide 1: Title Slide

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                  │
│                        AGENTFORCE                                │
│                                                                  │
│           AI-Powered Patient Experience for                     │
│               Canadian Healthcare                                │
│                                                                  │
│           Architectural Review Board Proposal                    │
│                                                                  │
│                     November 2024                                │
│                                                                  │
│           [Client Logo]        [Salesforce Logo]                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Welcome and introductions
- Purpose of today's session
- Expected outcome: ARB approval for implementation

---

#### Slide 2: Agenda

```
┌─────────────────────────────────────────────────────────────────┐
│                         AGENDA                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   1. Business Context & Objectives           5 min              │
│   2. What is Agentforce?                     5 min              │
│   3. Vibe Development Approach               5 min              │
│   4. Solution Architecture                  10 min              │
│   5. Canadian Healthcare Compliance          8 min              │
│   6. Implementation Roadmap                  5 min              │
│   7. Risk & Mitigation                       5 min              │
│   8. Decision Request                        2 min              │
│   9. Q&A                                    15 min              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

#### Slide 3: ARB Decision Request

```
┌─────────────────────────────────────────────────────────────────┐
│                   DECISION REQUESTED                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   The Architecture Review Board is requested to:                │
│                                                                  │
│   ✓ APPROVE Agentforce as the AI agent platform                 │
│                                                                  │
│   ✓ APPROVE Vibe development methodology                        │
│                                                                  │
│   ✓ ENDORSE the phased implementation approach                  │
│                                                                  │
│   ✓ VALIDATE the compliance and security framework              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Set clear expectations upfront
- These are the four decisions we need today

---

### Section 2: Business Context (5 minutes)

---

#### Slide 4: Current State Challenges

```
┌─────────────────────────────────────────────────────────────────┐
│                CURRENT STATE CHALLENGES                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌────────────────┐    ┌────────────────┐    ┌──────────────┐ │
│   │     35%        │    │   LIMITED      │    │    HIGH      │ │
│   │   Staff time   │    │   After-hours  │    │   Patient    │ │
│   │   on admin     │    │   Support      │    │   Wait Times │ │
│   └────────────────┘    └────────────────┘    └──────────────┘ │
│                                                                  │
│   ┌────────────────┐    ┌────────────────┐    ┌──────────────┐ │
│   │   SILOED       │    │   RESOURCE     │    │   RISING     │ │
│   │   Information  │    │   Constraints  │    │   Patient    │ │
│   │   Systems      │    │                │    │   Expectations│ │
│   └────────────────┘    └────────────────┘    └──────────────┘ │
│                                                                  │
│   "Patients expect digital-first, 24/7 access to services"     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Emphasize the business pain points
- Connect to patient experience imperatives
- Note staff burnout and retention issues

---

#### Slide 5: Strategic Objectives

```
┌─────────────────────────────────────────────────────────────────┐
│                  STRATEGIC OBJECTIVES                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  PATIENT         40% reduction in response time         │   │
│   │  EXPERIENCE      24/7 access to routine services        │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  OPERATIONAL     30% reduction in admin tasks           │   │
│   │  EFFICIENCY      Staff focused on high-value care       │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  COMPLIANCE      Zero privacy breaches                   │   │
│   │  EXCELLENCE      Full regulatory compliance              │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  COST            20% reduction in target processes       │   │
│   │  OPTIMIZATION    18-24 month payback                     │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Tie to organizational strategic plan
- Note measurable success criteria
- Emphasize compliance as non-negotiable

---

### Section 3: Agentforce Overview (5 minutes)

---

#### Slide 6: What is Agentforce?

```
┌─────────────────────────────────────────────────────────────────┐
│                   WHAT IS AGENTFORCE?                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Salesforce's autonomous AI agent platform that enables        │
│   organizations to build, deploy, and manage AI agents          │
│   that can take action on behalf of users.                      │
│                                                                  │
│   ┌───────────────────────────────────────────────────────────┐ │
│   │                                                            │ │
│   │    UNDERSTAND        DECIDE           ACT                 │ │
│   │    ┌─────────┐      ┌─────────┐      ┌─────────┐         │ │
│   │    │ Context │ ──►  │ Intent  │ ──►  │ Execute │         │ │
│   │    │ & Intent│      │ Match   │      │ Action  │         │ │
│   │    └─────────┘      └─────────┘      └─────────┘         │ │
│   │                                                            │ │
│   └───────────────────────────────────────────────────────────┘ │
│                                                                  │
│   NOT just a chatbot – truly autonomous within guardrails       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Differentiate from traditional chatbots
- Emphasize "within guardrails" for healthcare
- Native to Salesforce platform

---

#### Slide 7: Key Differentiators

```
┌─────────────────────────────────────────────────────────────────┐
│                  WHY AGENTFORCE?                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────┐  Native to Salesforce ecosystem               │
│   │  PLATFORM   │  • Health Cloud integration                   │
│   │  NATIVE     │  • Data Cloud unified profiles                │
│   └─────────────┘  • Single source of truth                     │
│                                                                  │
│   ┌─────────────┐  Enterprise-grade AI governance               │
│   │  TRUST      │  • PHI masking before LLM                     │
│   │  LAYER      │  • Zero data retention                        │
│   └─────────────┘  • Comprehensive audit trail                  │
│                                                                  │
│   ┌─────────────┐  Low-code agent development                   │
│   │  SPEED TO   │  • Agent Studio visual builder                │
│   │  VALUE      │  • Vibe development enabled                   │
│   └─────────────┘  • Rapid iteration                            │
│                                                                  │
│   ┌─────────────┐  Built for healthcare                         │
│   │  INDUSTRY   │  • Health Cloud specialization                │
│   │  READY      │  • Compliance-first design                    │
│   └─────────────┘  • Canadian data residency                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

#### Slide 8: Einstein Trust Layer

```
┌─────────────────────────────────────────────────────────────────┐
│                  EINSTEIN TRUST LAYER                            │
│               Healthcare Security Foundation                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│       USER INPUT                                                 │
│           │                                                      │
│           ▼                                                      │
│   ┌───────────────┐   ┌───────────────┐   ┌───────────────┐    │
│   │  PHI MASKING  │ → │   GROUNDING   │ → │  TOXICITY     │    │
│   │               │   │               │   │  DETECTION    │    │
│   │ Health card # │   │ Knowledge     │   │               │    │
│   │ DOB, etc.     │   │ articles      │   │ Harmful       │    │
│   │ masked before │   │ verified      │   │ content       │    │
│   │ LLM           │   │ sources       │   │ blocked       │    │
│   └───────────────┘   └───────────────┘   └───────────────┘    │
│           │                                                      │
│           ▼                                                      │
│   ┌───────────────────────────────────────────────────────────┐ │
│   │                    ZERO DATA RETENTION                     │ │
│   │      No patient data stored in LLM or used for training   │ │
│   └───────────────────────────────────────────────────────────┘ │
│           │                                                      │
│           ▼                                                      │
│   ┌───────────────────────────────────────────────────────────┐ │
│   │                    COMPLETE AUDIT TRAIL                    │ │
│   │        Every interaction logged for compliance             │ │
│   └───────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- This is critical for healthcare deployment
- No PHI ever reaches the LLM unmasked
- Zero data retention is contractually guaranteed

---

### Section 4: Vibe Development (5 minutes)

---

#### Slide 9: Vibe Development Explained

```
┌─────────────────────────────────────────────────────────────────┐
│                  VIBE DEVELOPMENT                                │
│             AI-Assisted Development Paradigm                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   "Build agents by describing what you want, not how to code it"│
│                                                                  │
│   ┌───────────────────────────────────────────────────────────┐ │
│   │                                                            │ │
│   │  1. DESCRIBE      "I need an agent that helps patients    │ │
│   │     in natural     schedule appointments and checks       │ │
│   │     language       availability in real-time"             │ │
│   │                                                            │ │
│   │  2. GENERATE      Agent Studio creates:                   │ │
│   │     with AI       • Topic structure                       │ │
│   │                   • Intent definitions                    │ │
│   │                   • Action scaffolding                    │ │
│   │                                                            │ │
│   │  3. VALIDATE      Human review ensures:                   │ │
│   │     with humans   • Accuracy                              │ │
│   │                   • Compliance                            │ │
│   │                   • Quality                               │ │
│   │                                                            │ │
│   │  4. ITERATE       Rapid refinement based on feedback      │ │
│   │     quickly                                               │ │
│   │                                                            │ │
│   └───────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Business users can participate in design
- Reduces development time by 40-60%
- Human oversight always required

---

#### Slide 10: Benefits of Vibe for Healthcare

```
┌─────────────────────────────────────────────────────────────────┐
│              VIBE BENEFITS FOR HEALTHCARE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  CLINICAL SME INVOLVEMENT                                │   │
│   │  Healthcare professionals directly shape agent behavior  │   │
│   │  No translation layer between clinical and technical     │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  RAPID COMPLIANCE VALIDATION                             │   │
│   │  Early identification of regulatory concerns             │   │
│   │  Iterate before deployment, not after                    │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  FASTER TIME TO VALUE                                    │   │
│   │  Pilot in 12 weeks vs. 6+ months traditional             │   │
│   │  Phased value delivery                                   │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  REDUCED TECHNICAL DEBT                                  │   │
│   │  AI suggests best practices                              │   │
│   │  Consistent patterns across agents                       │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### Section 5: Solution Architecture (10 minutes)

---

#### Slide 11: High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  SOLUTION ARCHITECTURE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   CHANNELS             AGENTFORCE           SALESFORCE PLATFORM │
│                                                                  │
│   ┌────────┐          ┌──────────────┐     ┌──────────────────┐│
│   │  Web   │◄────────►│              │     │   Health Cloud   ││
│   │ Portal │          │   Patient    │◄───►│                  ││
│   └────────┘          │   Service    │     │   Data Cloud     ││
│   ┌────────┐          │   Agent      │     │                  ││
│   │ Mobile │◄────────►│              │◄───►│  Service Cloud   ││
│   │  App   │          │  ┌────────┐  │     │                  ││
│   └────────┘          │  │ Trust  │  │     └────────┬─────────┘│
│   ┌────────┐          │  │ Layer  │  │              │          │
│   │  SMS   │◄────────►│  └────────┘  │              │          │
│   └────────┘          └──────────────┘              ▼          │
│                                             ┌──────────────────┐│
│                                             │     MuleSoft     ││
│                                             │   Integrations   ││
│                                             └────────┬─────────┘│
│                                                      │          │
│         ┌────────────────────────────────────────────┴─────────┐│
│         │     EHR      │      Labs      │     Pharmacy         ││
│         └──────────────────────────────────────────────────────┘│
│                                                                  │
│           All data in HYPERFORCE CANADA 🇨🇦                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Walk through the data flow
- Emphasize Canadian data residency
- Note MuleSoft for external integrations

---

#### Slide 12: Agent Components

```
┌─────────────────────────────────────────────────────────────────┐
│                  AGENT ARCHITECTURE                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                  PATIENT SERVICE AGENT                   │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│         ┌────────────────────┼────────────────────┐             │
│         ▼                    ▼                    ▼             │
│   ┌───────────────┐   ┌───────────────┐   ┌───────────────┐    │
│   │    TOPICS     │   │   ACTIONS     │   │  GUARDRAILS   │    │
│   │               │   │               │   │               │    │
│   │ • Appointments│   │ • Book Apt    │   │ • No clinical │    │
│   │ • Gen. Info   │   │ • Cancel Apt  │   │   advice      │    │
│   │ • Rx Refills  │   │ • Get Hours   │   │ • Escalation  │    │
│   │ • Wait Times  │   │ • Submit Refill│   │   rules      │    │
│   │               │   │ • Search KB   │   │ • PHI protect │    │
│   └───────────────┘   └───────────────┘   └───────────────┘    │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                   INTENT EXAMPLES                        │   │
│   │  "I need to book an appointment with Dr. Smith"         │   │
│   │  "What are the clinic hours on Saturday?"               │   │
│   │  "I need to refill my prescription"                     │   │
│   │  "How long is the wait at the downtown clinic?"         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

#### Slide 13: Use Cases (Phase 1)

```
┌─────────────────────────────────────────────────────────────────┐
│                  PHASE 1 USE CASES                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │  APPOINTMENT MANAGEMENT                                   │  │
│   │  ✓ Book new appointments                                  │  │
│   │  ✓ Reschedule existing appointments                       │  │
│   │  ✓ Cancel appointments                                    │  │
│   │  ✓ Check appointment status                               │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │  GENERAL INFORMATION                                      │  │
│   │  ✓ Clinic hours and locations                             │  │
│   │  ✓ Wait time estimates                                    │  │
│   │  ✓ Parking and directions                                 │  │
│   │  ✓ FAQ responses                                          │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   ┌──────────────────────────────────────────────────────────┐  │
│   │  PRESCRIPTION REFILLS (Routing Only)                      │  │
│   │  ✓ Submit refill request                                  │  │
│   │  ✓ Route to pharmacy                                      │  │
│   │  ✗ NO medication advice                                   │  │
│   └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│   EXPLICIT EXCLUSION: No clinical advice, diagnosis, or triage │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Emphasize what's IN scope
- Equally important: what's OUT of scope
- Phase 1 is intentionally conservative

---

#### Slide 14: Security Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  SECURITY LAYERS                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ LAYER 5: MONITORING & RESPONSE                          │   │
│   │ Event Monitoring • Anomaly Detection • Incident Response│   │
│   └─────────────────────────────────────────────────────────┘   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ LAYER 4: AI SECURITY (EINSTEIN TRUST LAYER)             │   │
│   │ PHI Masking • Zero Retention • Output Validation        │   │
│   └─────────────────────────────────────────────────────────┘   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ LAYER 3: DATA SECURITY                                  │   │
│   │ Encryption • Field-Level Security • Data Classification │   │
│   └─────────────────────────────────────────────────────────┘   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ LAYER 2: IDENTITY & ACCESS                              │   │
│   │ SSO • MFA • RBAC • Session Management                   │   │
│   └─────────────────────────────────────────────────────────┘   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ LAYER 1: PERIMETER SECURITY                             │   │
│   │ WAF • DDoS Protection • Rate Limiting                   │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│         Defense in depth - Multiple layers of protection        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### Section 6: Canadian Healthcare Compliance (8 minutes)

---

#### Slide 15: Regulatory Landscape

```
┌─────────────────────────────────────────────────────────────────┐
│            CANADIAN HEALTHCARE PRIVACY FRAMEWORK                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                        FEDERAL                           │   │
│   │                        PIPEDA                            │   │
│   │         Personal Information Protection and              │   │
│   │              Electronic Documents Act                    │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│         ┌────────────────────┼────────────────────┐             │
│         ▼                    ▼                    ▼             │
│   ┌───────────┐       ┌───────────┐       ┌───────────┐        │
│   │  ONTARIO  │       │  ALBERTA  │       │  QUEBEC   │        │
│   │           │       │           │       │           │        │
│   │   PHIPA   │       │    HIA    │       │  Law 25   │        │
│   │           │       │   PIPA    │       │ (Bill 64) │        │
│   └───────────┘       └───────────┘       └───────────┘        │
│                                                                  │
│   Key Requirements:                                              │
│   • Express consent for AI processing                            │
│   • Data residency in Canada                                     │
│   • Comprehensive audit trails                                   │
│   • Breach notification obligations                              │
│   • Privacy Impact Assessment                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- We operate under multiple overlapping regulations
- PIA is required before implementation
- Law 25 has new AI transparency requirements

---

#### Slide 16: Data Residency Solution

```
┌─────────────────────────────────────────────────────────────────┐
│                  DATA RESIDENCY SOLUTION                         │
│                  🇨🇦 HYPERFORCE CANADA 🇨🇦                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                          │   │
│   │     ALL DATA REMAINS IN CANADA                          │   │
│   │                                                          │   │
│   │     • Primary: Canadian data center (Montreal/Toronto)  │   │
│   │     • Backup: Canadian secondary region                 │   │
│   │     • No cross-border data transfer                     │   │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                          │   │
│   │     LLM PROCESSING                                       │   │
│   │                                                          │   │
│   │     • PHI masked BEFORE reaching LLM                     │   │
│   │     • Zero data retention in LLM                         │   │
│   │     • No training on customer data                       │   │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ✓ Contractually guaranteed        ✓ Auditable                │
│   ✓ SOC 2 Type II certified         ✓ ISO 27001 certified      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Hyperforce Canada is available and confirmed
- This addresses provincial requirements
- Contractual guarantees in DPA

---

#### Slide 17: Consent Management

```
┌─────────────────────────────────────────────────────────────────┐
│                  CONSENT MANAGEMENT FRAMEWORK                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                   PATIENT JOURNEY                        │   │
│   │                                                          │   │
│   │   START      VERIFY       CONSENT      INTERACT          │   │
│   │     │          │            │            │               │   │
│   │     ▼          ▼            ▼            ▼               │   │
│   │   ┌────┐    ┌────┐       ┌────┐       ┌────┐            │   │
│   │   │Init│───►│Auth│──────►│Read│──────►│Chat│            │   │
│   │   │    │    │    │       │Agree│      │    │            │   │
│   │   └────┘    └────┘       └────┘       └────┘            │   │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   Consent Includes:                                              │
│   ☑ AI agent will respond to your inquiries                     │
│   ☑ Your data will be used to personalize responses             │
│   ☑ Conversations may be reviewed for quality                   │
│   ☑ You can request human assistance at any time                │
│   ☑ No clinical advice will be provided                         │
│                                                                  │
│   ✓ Recorded with timestamp                                      │
│   ✓ Version controlled                                           │
│   ✓ Revocable                                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

#### Slide 18: Human-in-the-Loop

```
┌─────────────────────────────────────────────────────────────────┐
│                  HUMAN-IN-THE-LOOP DESIGN                        │
│              "AI Assists, Humans Decide"                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   MANDATORY ESCALATION TRIGGERS                                  │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  🚨 SAFETY INDICATORS                                    │   │
│   │     • Self-harm keywords → Immediate escalation          │   │
│   │     • Emergency situations → 911 instructions            │   │
│   │     • Child/elder abuse → Mandatory reporting            │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  ⚕️  CLINICAL INDICATORS                                  │   │
│   │     • Symptoms described → Route to triage               │   │
│   │     • Medication questions → Route to pharmacy           │   │
│   │     • Mental health concerns → Route to support          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  ❓ COMPLEXITY INDICATORS                                 │   │
│   │     • Multiple failed attempts (>3)                       │   │
│   │     • Low confidence scores (<70%)                        │   │
│   │     • Patient requests human                              │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│         ALWAYS available: "I'd like to speak to a person"       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Speaker Notes:**
- Patient safety is paramount
- Agent knows its limitations
- Easy escape to human at all times

---

### Section 7: Implementation Roadmap (5 minutes)

---

#### Slide 19: Phased Approach

```
┌─────────────────────────────────────────────────────────────────┐
│                  IMPLEMENTATION TIMELINE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Q1 2025          Q2 2025          Q3 2025          Q4 2025    │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│   │          │    │          │    │          │    │          │ │
│   │ PHASE 0  │───►│ PHASE 1  │───►│ PHASE 2  │───►│ PHASE 3  │ │
│   │FOUNDATION│    │  PILOT   │    │  SCALE   │    │ OPTIMIZE │ │
│   │          │    │          │    │          │    │          │ │
│   │ 8 weeks  │    │ 12 weeks │    │ 10 weeks │    │ Ongoing  │ │
│   └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                                  │
│   KEY MILESTONES                                                 │
│   ─────────────                                                  │
│   Week 6:  PIA Approved                                          │
│   Week 8:  Phase 1 Go/No-Go                                      │
│   Week 18: Pilot Go-Live (2-3 clinics)                           │
│   Week 20: Pilot Evaluation Complete                             │
│   Week 30: Full Production (all clinics)                         │
│                                                                  │
│   Phase 1 Success = 90% accuracy, <10% escalation, 0 breaches   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

#### Slide 20: Investment & ROI

```
┌─────────────────────────────────────────────────────────────────┐
│                  INVESTMENT SUMMARY                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   3-YEAR INVESTMENT                                              │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                          │   │
│   │   Licensing         $XXX,XXX                             │   │
│   │   Implementation    $XXX,XXX                             │   │
│   │   Internal          $XXX,XXX                             │   │
│   │   Training          $XX,XXX                              │   │
│   │   ────────────────────────────                           │   │
│   │   Total             $X.XM                                │   │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   PROJECTED RETURNS                                              │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                          │   │
│   │   Staff Efficiency           $XXX,XXX/year               │   │
│   │   Extended Service Hours     $XX,XXX/year                │   │
│   │   Reduced No-Shows           $XX,XXX/year                │   │
│   │   ────────────────────────────                           │   │
│   │   3-Year Net Benefit         $X.XM                       │   │
│   │                                                          │   │
│   │   Payback Period: 18-24 months                           │   │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### Section 8: Risk & Mitigation (5 minutes)

---

#### Slide 21: Key Risks Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                  KEY RISKS & MITIGATIONS                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   RISK                           MITIGATION              STATUS │
│   ────────────────────────────────────────────────────────────  │
│                                                                  │
│   ⚠️  AI provides incorrect      • No clinical advice scope    │
│      medical information         • Grounding to knowledge base  │
│                                  • Human escalation             │
│                                  RESIDUAL: MEDIUM ✓             │
│                                                                  │
│   🔒 PHI data breach             • Einstein Trust Layer         │
│                                  • PHI masking                   │
│                                  • Zero data retention           │
│                                  RESIDUAL: LOW ✓                 │
│                                                                  │
│   📋 Regulatory non-compliance   • PIA before implementation    │
│                                  • Canadian data residency       │
│                                  • Legal review                  │
│                                  RESIDUAL: LOW ✓                 │
│                                                                  │
│   👥 User adoption resistance    • Change management program    │
│                                  • Staff engagement              │
│                                  • Training program              │
│                                  RESIDUAL: MEDIUM ✓              │
│                                                                  │
│   All risks have mitigation plans and residual risk accepted    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

#### Slide 22: Governance Model

```
┌─────────────────────────────────────────────────────────────────┐
│                  GOVERNANCE STRUCTURE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                    ┌─────────────────────┐                      │
│                    │ EXECUTIVE SPONSOR   │                      │
│                    │ Go/No-Go authority  │                      │
│                    └──────────┬──────────┘                      │
│                               │                                  │
│                    ┌──────────┴──────────┐                      │
│                    │ STEERING COMMITTEE  │                      │
│                    │ Monthly oversight   │                      │
│                    └──────────┬──────────┘                      │
│                               │                                  │
│         ┌─────────────────────┼─────────────────────┐           │
│         ▼                     ▼                     ▼           │
│   ┌───────────┐        ┌───────────┐        ┌───────────┐      │
│   │ Technical │        │ Business  │        │ Compliance│      │
│   │   Lead    │        │   Lead    │        │   Lead    │      │
│   └───────────┘        └───────────┘        └───────────┘      │
│                                                                  │
│   + AI Ethics Committee for responsible AI oversight            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### Section 9: Decision Request (2 minutes)

---

#### Slide 23: ARB Decision Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                  DECISION REQUEST                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   The Architecture Review Board is requested to:                │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                          │   │
│   │   ☐ 1. APPROVE Agentforce as the AI agent platform       │   │
│   │        • Native Salesforce integration                    │   │
│   │        • Einstein Trust Layer for healthcare              │   │
│   │        • Canadian data residency via Hyperforce           │   │
│   │                                                          │   │
│   │   ☐ 2. APPROVE Vibe development methodology              │   │
│   │        • Accelerated delivery                             │   │
│   │        • Clinical SME involvement                         │   │
│   │        • Human validation required                        │   │
│   │                                                          │   │
│   │   ☐ 3. ENDORSE phased implementation approach            │   │
│   │        • Foundation → Pilot → Scale → Optimize            │   │
│   │        • Go/No-Go gates at each phase                     │   │
│   │        • 12-month timeline to full production             │   │
│   │                                                          │   │
│   │   ☐ 4. VALIDATE compliance and security framework        │   │
│   │        • PIA required before Phase 1                      │   │
│   │        • PIPEDA/PHIPA compliance validated                │   │
│   │        • Risk mitigations approved                        │   │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

#### Slide 24: Next Steps Upon Approval

```
┌─────────────────────────────────────────────────────────────────┐
│                  NEXT STEPS                                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Upon ARB Approval:                                             │
│                                                                  │
│   WEEK 1-2                                                       │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  ✓ Initiate Privacy Impact Assessment                   │   │
│   │  ✓ Finalize Salesforce contracts                        │   │
│   │  ✓ Establish project governance                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   WEEK 3-4                                                       │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  ✓ Provision Hyperforce Canada environment              │   │
│   │  ✓ Begin team enablement                                 │   │
│   │  ✓ Detailed Phase 1 planning                             │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   WEEK 6                                                         │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │  ✓ PIA approval                                          │   │
│   │  ✓ Phase 1 kickoff                                       │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│                Ready to proceed upon approval                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

#### Slide 25: Thank You / Q&A

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                  │
│                                                                  │
│                        THANK YOU                                 │
│                                                                  │
│                                                                  │
│                    Questions & Discussion                        │
│                                                                  │
│                                                                  │
│                                                                  │
│   Documentation Package:                                         │
│   • Executive Summary                                            │
│   • Technical Architecture                                       │
│   • Compliance & Security Assessment                             │
│   • Implementation Roadmap                                       │
│   • Risk Assessment                                              │
│                                                                  │
│                                                                  │
│   Contact: [Project Lead Name]                                   │
│   Email: [email]                                                 │
│                                                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Appendix: Anticipated Questions & Answers

### Technical Questions

**Q: How does the agent handle French/English bilingual interactions?**
A: Agentforce supports multi-language configuration. The agent will detect language preference and respond accordingly. We'll configure both English and French intents, utterances, and knowledge articles.

**Q: What happens if the EHR integration fails during an appointment booking?**
A: The system is designed with graceful degradation. If integration fails, the agent will inform the patient and offer to create a callback request. Circuit breaker patterns prevent cascade failures.

**Q: How do we prevent prompt injection attacks?**
A: Einstein Trust Layer includes input validation and output filtering. We also implement rate limiting, anomaly detection, and comprehensive audit logging to detect and prevent abuse.

### Compliance Questions

**Q: Has Salesforce signed a PIPEDA-compliant DPA?**
A: Yes, Salesforce provides a Data Processing Addendum that addresses Canadian privacy requirements. This will be reviewed by legal as part of Phase 0.

**Q: Who is the Health Information Custodian under PHIPA?**
A: The client organization remains the Health Information Custodian. Salesforce acts as an agent/subprocessor under the custodian's direction, governed by the DPA.

**Q: What about Quebec's Law 25 AI transparency requirements?**
A: Law 25 requires transparency about automated decision-making. The agent will clearly identify as an AI, explain its capabilities, and provide easy escalation to humans. We'll document this in the PIA.

### Security Questions

**Q: Where exactly does patient data go during an agent interaction?**
A: Patient data flows from the user to Salesforce (in Canada). Before any LLM processing, PHI is masked by the Einstein Trust Layer. The LLM never sees unmasked PHI, and there is zero data retention.

**Q: How do we audit who accessed patient information through the agent?**
A: Salesforce Shield Event Monitoring captures all data access. We'll implement custom audit logging for agent interactions, including session IDs, actions taken, and any PHI accessed (with appropriate masking).

### Operational Questions

**Q: What's the expected escalation rate to human agents?**
A: Target is <15%. Based on similar deployments, initial rates may be 20-25% but decrease as the agent learns and is tuned. We'll monitor this closely during pilot.

**Q: How do we train the agent on our specific clinical workflows?**
A: Through Vibe development, clinical SMEs describe workflows in natural language. Agent Studio translates this to configuration. We'll use synthetic data and UAT to validate before go-live.

**Q: What if patients don't want to use the AI agent?**
A: Patients can always request human assistance. The agent prominently offers this option. Staff availability remains for those who prefer traditional channels.

---

## Presentation Checklist

### Before the Meeting

- [ ] Confirm attendee list and room/video setup
- [ ] Distribute documentation package 48 hours in advance
- [ ] Prepare demo environment (if live demo planned)
- [ ] Brief executive sponsor on key talking points
- [ ] Prepare backup slides for detailed technical questions

### During the Meeting

- [ ] Start on time
- [ ] Confirm decision-makers are present
- [ ] Stick to time allocation per section
- [ ] Capture questions for follow-up if needed
- [ ] Seek explicit approval on each decision request

### After the Meeting

- [ ] Distribute meeting notes within 24 hours
- [ ] Follow up on any outstanding questions
- [ ] Obtain formal approval documentation
- [ ] Initiate next steps as approved

---

*Presentation outline maintained by Project Management. Last updated: November 2024*
