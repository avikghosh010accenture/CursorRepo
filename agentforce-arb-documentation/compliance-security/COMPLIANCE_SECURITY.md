# Compliance & Security: Canadian Healthcare Regulatory Framework

**Document ID:** ARB-2024-COMP-001  
**Version:** 1.0  
**Date:** November 2024  
**Classification:** Confidential - Legal & Compliance

---

## 1. Regulatory Landscape Overview

### 1.1 Canadian Privacy Framework

Canada's healthcare privacy landscape consists of federal and provincial legislation that governs the collection, use, and disclosure of personal health information.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CANADIAN HEALTHCARE PRIVACY FRAMEWORK                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   FEDERAL LEVEL                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                              PIPEDA                                  │   │
│   │         Personal Information Protection and Electronic               │   │
│   │                        Documents Act                                 │   │
│   │  • Applies to commercial activities                                  │   │
│   │  • 10 Fair Information Principles                                    │   │
│   │  • Cross-border transfer provisions                                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   PROVINCIAL LEVEL (Examples)                                               │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│   │   ONTARIO    │  │   ALBERTA    │  │    B.C.      │  │   QUEBEC     │   │
│   │              │  │              │  │              │  │              │   │
│   │    PHIPA     │  │     HIA      │  │    PIPA      │  │   Law 25     │   │
│   │              │  │    PIPA      │  │     FIPPA    │  │   (Bill 64)  │   │
│   │              │  │              │  │              │  │              │   │
│   │ Personal     │  │ Health       │  │ Personal     │  │ Act to       │   │
│   │ Health       │  │ Information  │  │ Information  │  │ Modernize    │   │
│   │ Information  │  │ Act          │  │ Protection   │  │ Legislative  │   │
│   │ Protection   │  │              │  │ Act          │  │ Provisions   │   │
│   │ Act          │  │              │  │              │  │              │   │
│   └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                                              │
│   SECTOR-SPECIFIC                                                            │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  Canada Health Infoway Standards  |  Provincial EHR Regulations     │   │
│   │  Medical Device Regulations       |  Telehealth Guidelines          │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Key Regulatory Requirements

| Regulation | Jurisdiction | Key Requirements for AI/Agentforce |
|------------|--------------|-----------------------------------|
| **PIPEDA** | Federal | Consent, purpose limitation, safeguards, access rights |
| **PHIPA** (Ontario) | Ontario | Health information custodian rules, consent, audit |
| **HIA** (Alberta) | Alberta | Health information protection, disclosure limits |
| **PIPA** (BC/Alberta) | BC, Alberta | Personal information protection, privacy officer |
| **FIPPA** | Various | Public sector specific requirements |
| **Law 25/Bill 64** | Quebec | Enhanced consent, privacy officer, PIA requirements |

---

## 2. PIPEDA Compliance

### 2.1 The 10 Fair Information Principles

PIPEDA is built on 10 fair information principles that must be addressed:

| Principle | Requirement | Agentforce Implementation |
|-----------|-------------|--------------------------|
| **1. Accountability** | Organization responsible for PHI | Designated privacy officer; clear data governance |
| **2. Identifying Purposes** | Purpose stated before/at collection | Agent clearly states purpose; consent captured |
| **3. Consent** | Knowledge and consent required | Explicit consent flow before agent interaction |
| **4. Limiting Collection** | Only collect what's necessary | Agent actions limited to required data |
| **5. Limiting Use, Disclosure, Retention** | Use only for stated purpose | Einstein Trust Layer; defined retention policies |
| **6. Accuracy** | Keep information accurate | Data validation; patient verification |
| **7. Safeguards** | Protect with appropriate security | Encryption, access controls, audit trails |
| **8. Openness** | Policies publicly available | Transparency in agent capabilities |
| **9. Individual Access** | Right to access own data | Self-service portal; data export capability |
| **10. Challenging Compliance** | Ability to challenge compliance | Complaint process; privacy officer contact |

### 2.2 Consent Management

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        CONSENT MANAGEMENT FRAMEWORK                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   CONSENT TYPES                                                              │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │                                                                       │  │
│   │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐      │  │
│   │  │   EXPRESS       │  │   IMPLIED       │  │   OPT-OUT       │      │  │
│   │  │   CONSENT       │  │   CONSENT       │  │                 │      │  │
│   │  │                 │  │                 │  │                 │      │  │
│   │  │ • Written/Oral  │  │ • Reasonable    │  │ • Opportunity   │      │  │
│   │  │ • Specific      │  │   expectation   │  │   to decline    │      │  │
│   │  │ • Informed      │  │ • Circle of     │  │ • Clearly       │      │  │
│   │  │ • Voluntary     │  │   care          │  │   communicated  │      │  │
│   │  │                 │  │                 │  │                 │      │  │
│   │  │ Required for:   │  │ Acceptable for: │  │ Limited use:    │      │  │
│   │  │ • AI processing │  │ • Treatment     │  │ • Marketing     │      │  │
│   │  │ • New purposes  │  │ • Referrals     │  │ • Research      │      │  │
│   │  │ • Disclosure    │  │                 │  │   (with limits) │      │  │
│   │  └─────────────────┘  └─────────────────┘  └─────────────────┘      │  │
│   │                                                                       │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│   AGENTFORCE CONSENT FLOW                                                    │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │                                                                       │  │
│   │  ┌─────────┐    ┌─────────────┐    ┌─────────────┐    ┌───────────┐ │  │
│   │  │ Patient │───►│ Verify      │───►│ Display     │───►│ Capture   │ │  │
│   │  │ Initiates│    │ Identity    │    │ Consent     │    │ Consent   │ │  │
│   │  │ Session │    │             │    │ Terms       │    │ Response  │ │  │
│   │  └─────────┘    └─────────────┘    └─────────────┘    └─────┬─────┘ │  │
│   │                                                              │       │  │
│   │                                     ┌─────────────┐          │       │  │
│   │                            ┌────────┤  Consent    │◄─────────┘       │  │
│   │                            │        │  Record     │                  │  │
│   │                            ▼        │  Created    │                  │  │
│   │                     ┌─────────────┐ └─────────────┘                  │  │
│   │                     │ Agent       │                                  │  │
│   │                     │ Interaction │                                  │  │
│   │                     │ Enabled     │                                  │  │
│   │                     └─────────────┘                                  │  │
│   │                                                                       │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Consent Data Model

```apex
// Consent Management for Agentforce
public class AgentforceConsentManager {
    
    public class ConsentRecord {
        public String patientId;
        public String consentType;
        public String purpose;
        public DateTime consentTimestamp;
        public String consentMethod;
        public String consentVersion;
        public Boolean isActive;
    }
    
    @InvocableMethod(
        label='Verify Patient Consent'
        description='Checks if patient has provided required consent for AI interaction'
    )
    public static List<ConsentResult> verifyConsent(List<ConsentRequest> requests) {
        List<ConsentResult> results = new List<ConsentResult>();
        
        for (ConsentRequest request : requests) {
            // Query active consent record
            List<Patient_Consent__c> consents = [
                SELECT Id, Consent_Type__c, Purpose__c, Is_Active__c,
                       Consent_Version__c, Consent_Timestamp__c
                FROM Patient_Consent__c
                WHERE Patient__c = :request.patientId
                AND Purpose__c = 'AI_Agent_Interaction'
                AND Is_Active__c = true
                AND Expiration_Date__c > :Date.today()
                ORDER BY Consent_Timestamp__c DESC
                LIMIT 1
            ];
            
            if (!consents.isEmpty() && 
                consents[0].Consent_Version__c == getCurrentConsentVersion()) {
                results.add(new ConsentResult(
                    true,
                    'Valid consent on file',
                    consents[0].Id
                ));
            } else {
                results.add(new ConsentResult(
                    false,
                    'Consent required before proceeding',
                    null
                ));
            }
        }
        
        return results;
    }
    
    @InvocableMethod(
        label='Record Patient Consent'
        description='Creates consent record for AI interaction'
    )
    public static List<String> recordConsent(List<ConsentCaptureRequest> requests) {
        List<Patient_Consent__c> consentsToInsert = new List<Patient_Consent__c>();
        
        for (ConsentCaptureRequest request : requests) {
            consentsToInsert.add(new Patient_Consent__c(
                Patient__c = request.patientId,
                Consent_Type__c = 'Express',
                Purpose__c = 'AI_Agent_Interaction',
                Consent_Timestamp__c = DateTime.now(),
                Consent_Method__c = request.method,
                Consent_Version__c = getCurrentConsentVersion(),
                Is_Active__c = true,
                Terms_Accepted__c = request.termsText,
                IP_Address__c = request.ipAddress,
                Session_Id__c = request.sessionId
            ));
        }
        
        insert consentsToInsert;
        
        List<String> consentIds = new List<String>();
        for (Patient_Consent__c c : consentsToInsert) {
            consentIds.add(c.Id);
        }
        return consentIds;
    }
    
    private static String getCurrentConsentVersion() {
        // Retrieve current consent version from custom metadata
        Consent_Settings__mdt settings = [
            SELECT Current_Version__c
            FROM Consent_Settings__mdt
            WHERE DeveloperName = 'AI_Agent_Consent'
            LIMIT 1
        ];
        return settings.Current_Version__c;
    }
    
    public class ConsentRequest {
        @InvocableVariable(required=true)
        public String patientId;
    }
    
    public class ConsentResult {
        @InvocableVariable
        public Boolean hasValidConsent;
        
        @InvocableVariable
        public String message;
        
        @InvocableVariable
        public String consentId;
        
        public ConsentResult(Boolean valid, String msg, String id) {
            this.hasValidConsent = valid;
            this.message = msg;
            this.consentId = id;
        }
    }
    
    public class ConsentCaptureRequest {
        @InvocableVariable(required=true)
        public String patientId;
        
        @InvocableVariable(required=true)
        public String method;
        
        @InvocableVariable
        public String termsText;
        
        @InvocableVariable
        public String ipAddress;
        
        @InvocableVariable
        public String sessionId;
    }
}
```

---

## 3. Provincial Health Information Acts

### 3.1 Ontario - PHIPA (Personal Health Information Protection Act)

#### 3.1.1 Key Requirements

| Requirement | Description | Implementation |
|-------------|-------------|----------------|
| **Health Information Custodian (HIC)** | Organization holding PHI | Client organization designated as HIC |
| **Agent Relationship** | Agents act on behalf of HIC | Salesforce as technology agent, not custodian |
| **Consent Requirements** | Express consent for many uses | Consent capture before AI interaction |
| **Audit Trail** | Record of access and disclosure | Comprehensive logging via Shield |
| **Breach Notification** | Report breaches to IPC Ontario | Incident response procedures |

#### 3.1.2 Circle of Care

PHIPA allows implied consent for disclosure within the "circle of care" for treatment purposes:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CIRCLE OF CARE CONCEPT                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                        ┌───────────────────┐                                │
│                        │      PATIENT      │                                │
│                        └─────────┬─────────┘                                │
│                                  │                                          │
│              IMPLIED CONSENT ZONE (Circle of Care)                          │
│    ┌─────────────────────────────┼─────────────────────────────┐            │
│    │                             │                             │            │
│    │   ┌──────────────┐    ┌─────┴─────┐    ┌──────────────┐  │            │
│    │   │  Primary     │    │ Treatment │    │  Specialist  │  │            │
│    │   │  Care        │◄───┤  Team     ├───►│  Physicians  │  │            │
│    │   │  Physician   │    │           │    │              │  │            │
│    │   └──────────────┘    └─────┬─────┘    └──────────────┘  │            │
│    │                             │                             │            │
│    │   ┌──────────────┐    ┌─────┴─────┐    ┌──────────────┐  │            │
│    │   │   Nursing    │◄───┤  Hospital │───►│  Lab/        │  │            │
│    │   │   Staff      │    │  Staff    │    │  Diagnostic  │  │            │
│    │   └──────────────┘    └───────────┘    └──────────────┘  │            │
│    │                                                           │            │
│    └───────────────────────────────────────────────────────────┘            │
│                                                                              │
│    EXPRESS CONSENT REQUIRED                                                  │
│    ┌───────────────────────────────────────────────────────────┐            │
│    │                                                           │            │
│    │   ┌──────────────┐    ┌──────────────┐    ┌────────────┐ │            │
│    │   │  Insurance   │    │  Employer    │    │ AI Agent   │ │            │
│    │   │  Companies   │    │              │    │ Processing │ │            │
│    │   └──────────────┘    └──────────────┘    └────────────┘ │            │
│    │                                                           │            │
│    │   ┌──────────────┐    ┌──────────────┐    ┌────────────┐ │            │
│    │   │  Research    │    │  Marketing   │    │ Third-Party│ │            │
│    │   │              │    │              │    │ Services   │ │            │
│    │   └──────────────┘    └──────────────┘    └────────────┘ │            │
│    │                                                           │            │
│    └───────────────────────────────────────────────────────────┘            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Alberta - HIA (Health Information Act)

| Requirement | Description | Implementation |
|-------------|-------------|----------------|
| **Custodian Definition** | Different from Ontario | Verify client's custodian status |
| **Affiliate Rules** | Rules for service providers | Salesforce as affiliate |
| **Cross-Border Restrictions** | Limitations on data transfer | Hyperforce Canada |
| **Information Manager** | Written agreement required | Salesforce agreement |

### 3.3 Quebec - Law 25 (Bill 64)

Quebec's modernized privacy law has enhanced requirements:

| Requirement | Effective Date | Implementation |
|-------------|---------------|----------------|
| **Privacy Officer** | Sept 2022 | Designated officer in place |
| **Privacy Impact Assessment (PIA)** | Sept 2023 | Complete before implementation |
| **Consent Clarity** | Sept 2023 | Plain language consent |
| **De-identification** | Sept 2023 | Technical standards |
| **Automated Decision Transparency** | Sept 2024 | Explain AI decisions |
| **Data Portability** | Sept 2024 | Export capability |

---

## 4. AI-Specific Compliance Considerations

### 4.1 Algorithmic Transparency

Healthcare AI must be explainable and auditable:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     AI TRANSPARENCY FRAMEWORK                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   EXPLAINABILITY REQUIREMENTS                                                │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │                                                                       │  │
│   │  ┌────────────────────┐    ┌────────────────────┐                   │  │
│   │  │   WHAT happened?   │    │   WHY it happened? │                   │  │
│   │  │                    │    │                    │                   │  │
│   │  │ • Action taken     │    │ • Intent matched   │                   │  │
│   │  │ • Data accessed    │    │ • Confidence score │                   │  │
│   │  │ • Result delivered │    │ • Source cited     │                   │  │
│   │  └────────────────────┘    └────────────────────┘                   │  │
│   │                                                                       │  │
│   │  ┌────────────────────┐    ┌────────────────────┐                   │  │
│   │  │   WHO can review?  │    │   HOW to challenge?│                   │  │
│   │  │                    │    │                    │                   │  │
│   │  │ • Audit logs       │    │ • Human escalation │                   │  │
│   │  │ • Compliance team  │    │ • Correction path  │                   │  │
│   │  │ • Patient request  │    │ • Complaint process│                   │  │
│   │  └────────────────────┘    └────────────────────┘                   │  │
│   │                                                                       │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│   AGENTFORCE IMPLEMENTATION                                                  │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │                                                                       │  │
│   │  • All agent decisions logged with reasoning                         │  │
│   │  • Topic/intent confidence scores recorded                           │  │
│   │  • Source attribution for generated responses                        │  │
│   │  • Human override capability at all times                            │  │
│   │  • Patient can request explanation of any agent action               │  │
│   │                                                                       │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 No Clinical Decision Support

Agentforce agents in this implementation will NOT provide clinical decision support:

| Prohibited | Permitted |
|------------|-----------|
| ❌ Diagnosing conditions | ✅ Scheduling appointments |
| ❌ Recommending treatments | ✅ Providing general health information |
| ❌ Interpreting test results | ✅ Routing to appropriate provider |
| ❌ Medication advice | ✅ Prescription refill requests (routing only) |
| ❌ Triage decisions | ✅ Wait time information |

### 4.3 Human-in-the-Loop Requirements

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     HUMAN-IN-THE-LOOP FRAMEWORK                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   MANDATORY ESCALATION TRIGGERS                                              │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │                                                                       │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │  CLINICAL INDICATORS                                         │   │  │
│   │   │  • Symptoms described (route to clinical triage)             │   │  │
│   │   │  • Medication questions (route to pharmacy)                  │   │  │
│   │   │  • Mental health concerns (route to crisis support)          │   │  │
│   │   │  • Pain indicators (route to clinical team)                  │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                                                                       │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │  SAFETY INDICATORS                                           │   │  │
│   │   │  • Self-harm keywords (immediate escalation)                 │   │  │
│   │   │  • Emergency situations (route to 911 instructions)          │   │  │
│   │   │  • Child/elder abuse indicators (mandatory reporting)        │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                                                                       │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │  COMPLEXITY INDICATORS                                       │   │  │
│   │   │  • Multiple failed intents (>3 attempts)                     │   │  │
│   │   │  • Low confidence scores (<70%)                              │   │  │
│   │   │  • Explicit request for human                                │   │  │
│   │   │  • Complaint or dissatisfaction expressed                    │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                                                                       │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│   ESCALATION RESPONSE TIMES                                                  │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │                                                                       │  │
│   │   Priority 1 (Emergency): Immediate transfer + 911 instructions      │  │
│   │   Priority 2 (Clinical):  Transfer within 2 minutes                  │  │
│   │   Priority 3 (Complex):   Transfer within 5 minutes                  │  │
│   │   Priority 4 (Preference): Offer callback within 1 hour              │  │
│   │                                                                       │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Data Protection Framework

### 5.1 Data Classification

| Classification | Description | Examples | Controls |
|----------------|-------------|----------|----------|
| **PHI-Critical** | Direct patient identifiers | Name, Health Card, DOB | Encryption, masking, audit |
| **PHI-Sensitive** | Clinical information | Diagnoses, medications | Encryption, role-based access |
| **PHI-Standard** | General health info | Appointments, preferences | Standard security controls |
| **Non-PHI** | Operational data | Clinic hours, locations | Minimal restrictions |

### 5.2 Data Lifecycle Management

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     DATA LIFECYCLE MANAGEMENT                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐      │
│   │ COLLECT │──►│  USE    │──►│  STORE  │──►│ ARCHIVE │──►│ DISPOSE │      │
│   └────┬────┘   └────┬────┘   └────┬────┘   └────┬────┘   └────┬────┘      │
│        │             │             │             │             │            │
│   ┌────┴────┐   ┌────┴────┐   ┌────┴────┐   ┌────┴────┐   ┌────┴────┐      │
│   │         │   │         │   │         │   │         │   │         │      │
│   │• Purpose│   │• Consent │   │• Encrypt│   │• Retain │   │• Secure │      │
│   │  stated │   │  verify  │   │  at rest│   │  10 yrs │   │  delete │      │
│   │• Minimum│   │• Access  │   │• Access │   │• Read   │   │• Verify │      │
│   │  needed │   │  control │   │  logged │   │  only   │   │  destroy│      │
│   │• Consent│   │• No LLM  │   │• Canada │   │• Legal  │   │• Audit  │      │
│   │  obtained│  │  storage │   │  only   │   │  hold   │   │  record │      │
│   │         │   │         │   │         │   │         │   │         │      │
│   └─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘      │
│                                                                              │
│   RETENTION SCHEDULE                                                         │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │                                                                       │  │
│   │   Patient Records:        10 years from last encounter (minimum)     │  │
│   │   Consent Records:        Duration of relationship + 10 years        │  │
│   │   Audit Logs:             7 years                                    │  │
│   │   Agent Interaction Logs: 3 years                                    │  │
│   │   Anonymized Analytics:   Indefinite                                 │  │
│   │                                                                       │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Cross-Border Data Provisions

| Scenario | Requirement | Implementation |
|----------|-------------|----------------|
| **Data Storage** | Must be in Canada | Hyperforce Canada |
| **LLM Processing** | No data retention | Einstein Trust Layer |
| **Backup/DR** | Canadian locations | Canadian secondary region |
| **Support Access** | Limited, audited | Salesforce support controls |
| **Subprocessors** | Contractual requirements | DPA with Salesforce |

---

## 6. Privacy Impact Assessment (PIA)

### 6.1 PIA Requirement

A Privacy Impact Assessment is required before implementing Agentforce for healthcare:

| Province | PIA Requirement | Authority |
|----------|-----------------|-----------|
| Ontario | Required under PHIPA | IPC Ontario |
| Alberta | Required under HIA | OIPC Alberta |
| BC | Required under PIPA | OIPC BC |
| Quebec | Required under Law 25 | CAI Quebec |
| Federal | Required under PIPEDA | OPC Canada |

### 6.2 PIA Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     PRIVACY IMPACT ASSESSMENT COMPONENTS                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   1. PROJECT DESCRIPTION                                                     │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │  • What is Agentforce?                                                │  │
│   │  • What problem does it solve?                                        │  │
│   │  • Who are the stakeholders?                                          │  │
│   │  • What data is involved?                                             │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│   2. DATA FLOW MAPPING                                                       │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │  • What PHI is collected?                                             │  │
│   │  • Where does it flow?                                                │  │
│   │  • Who has access?                                                    │  │
│   │  • How long is it retained?                                           │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│   3. PRIVACY RISK ANALYSIS                                                   │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │  • What could go wrong?                                               │  │
│   │  • What is the likelihood?                                            │  │
│   │  • What is the impact?                                                │  │
│   │  • How is it mitigated?                                               │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│   4. COMPLIANCE ANALYSIS                                                     │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │  • PIPEDA compliance                                                  │  │
│   │  • Provincial act compliance                                          │  │
│   │  • Organizational policy compliance                                   │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│   5. MITIGATION MEASURES                                                     │
│   ┌──────────────────────────────────────────────────────────────────────┐  │
│   │  • Technical controls                                                 │  │
│   │  • Administrative controls                                            │  │
│   │  • Residual risk acceptance                                           │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 6.3 PIA Summary for Agentforce

| Risk Category | Identified Risks | Mitigation | Residual Risk |
|---------------|------------------|------------|---------------|
| **Data Collection** | Over-collection | Purpose limitation, minimum necessary | Low |
| **AI Processing** | PHI in prompts | Einstein Trust Layer masking | Low |
| **Data Storage** | Cross-border transfer | Hyperforce Canada | Very Low |
| **Access Control** | Unauthorized access | RBAC, MFA, audit | Low |
| **Breach** | Data exposure | Encryption, monitoring, response plan | Low |
| **AI Errors** | Incorrect information | Grounding, escalation, no clinical advice | Medium |

---

## 7. Incident Response

### 7.1 Breach Notification Requirements

| Jurisdiction | Notification Timeline | Authority |
|--------------|----------------------|-----------|
| PIPEDA | As soon as feasible | OPC Canada |
| PHIPA (Ontario) | First reasonable opportunity | IPC Ontario |
| HIA (Alberta) | Without unreasonable delay | OIPC Alberta |
| Law 25 (Quebec) | Promptly | CAI Quebec |

### 7.2 Incident Response Plan

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     INCIDENT RESPONSE FRAMEWORK                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  PHASE 1: DETECTION & REPORTING (0-4 hours)                         │   │
│   │                                                                      │   │
│   │  • Automated monitoring alerts                                       │   │
│   │  • Staff reporting channel                                           │   │
│   │  • Initial assessment by security team                               │   │
│   │  • Escalation to Privacy Officer if PHI involved                     │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                               │
│                              ▼                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  PHASE 2: CONTAINMENT (4-24 hours)                                  │   │
│   │                                                                      │   │
│   │  • Isolate affected systems                                          │   │
│   │  • Preserve evidence                                                 │   │
│   │  • Disable compromised accounts                                      │   │
│   │  • Document actions taken                                            │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                               │
│                              ▼                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  PHASE 3: ASSESSMENT (24-72 hours)                                  │   │
│   │                                                                      │   │
│   │  • Determine scope of breach                                         │   │
│   │  • Identify affected individuals                                     │   │
│   │  • Assess risk of harm                                               │   │
│   │  • Legal/regulatory consultation                                     │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                               │
│                              ▼                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  PHASE 4: NOTIFICATION (As required)                                │   │
│   │                                                                      │   │
│   │  • Notify regulatory authorities                                     │   │
│   │  • Notify affected individuals                                       │   │
│   │  • Internal stakeholder communication                                │   │
│   │  • Media response (if needed)                                        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                              │                                               │
│                              ▼                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  PHASE 5: RECOVERY & LESSONS LEARNED                                │   │
│   │                                                                      │   │
│   │  • Remediate vulnerabilities                                         │   │
│   │  • Restore services                                                  │   │
│   │  • Post-incident review                                              │   │
│   │  • Update procedures                                                 │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Training & Awareness

### 8.1 Required Training

| Role | Training Required | Frequency |
|------|-------------------|-----------|
| All Staff | Privacy awareness, AI ethics | Annual |
| Developers | Secure coding, PHI handling | Annual + project-based |
| Administrators | Access management, audit | Annual |
| Privacy Officer | Regulatory updates, incident response | Ongoing |
| Executives | Governance, liability | Annual |

### 8.2 Training Topics

1. **Privacy Fundamentals**
   - PIPEDA and provincial requirements
   - Consent principles
   - Individual rights

2. **AI-Specific Training**
   - Understanding Agentforce capabilities
   - Limitations and guardrails
   - Escalation procedures

3. **Security Awareness**
   - Phishing and social engineering
   - Password hygiene
   - Incident reporting

4. **Incident Response**
   - Breach identification
   - Reporting procedures
   - Containment actions

---

## 9. Compliance Monitoring

### 9.1 Ongoing Compliance Activities

| Activity | Frequency | Responsible Party |
|----------|-----------|-------------------|
| Access Reviews | Quarterly | Security Team |
| Audit Log Reviews | Monthly | Compliance Team |
| PIA Updates | Annual or on change | Privacy Officer |
| Penetration Testing | Annual | External Vendor |
| Compliance Assessments | Annual | Internal Audit |
| Regulatory Updates | Ongoing | Legal/Compliance |

### 9.2 Key Performance Indicators

| KPI | Target | Measurement |
|-----|--------|-------------|
| Privacy Incidents | 0 breaches | Monthly |
| Consent Compliance | 100% | Audit sampling |
| Training Completion | 100% | LMS reporting |
| Audit Finding Closure | <30 days | Issue tracking |
| Access Review Completion | 100% | Quarterly review |

---

## 10. Vendor Management

### 10.1 Salesforce as Subprocessor

| Requirement | Implementation |
|-------------|----------------|
| **Data Processing Agreement** | Salesforce DPA executed |
| **Security Certifications** | SOC 2 Type II, ISO 27001, HIPAA BAA available |
| **Data Residency** | Hyperforce Canada confirmed |
| **Breach Notification** | Contractual 72-hour notification |
| **Audit Rights** | Annual audit rights in agreement |
| **Subprocessor Management** | Salesforce subprocessor list reviewed |

### 10.2 Security Certifications

Salesforce maintains the following certifications relevant to Canadian healthcare:

| Certification | Relevance |
|---------------|-----------|
| SOC 2 Type II | Security, availability, confidentiality |
| ISO 27001 | Information security management |
| ISO 27017 | Cloud security |
| ISO 27018 | PII protection in cloud |
| FedRAMP | US government standard (reference) |
| HIPAA | US healthcare standard (reference) |

---

## Appendices

### A. Regulatory Contact Information

| Jurisdiction | Authority | Contact |
|--------------|-----------|---------|
| Federal | OPC Canada | priv.gc.ca |
| Ontario | IPC Ontario | ipc.on.ca |
| Alberta | OIPC Alberta | oipc.ab.ca |
| BC | OIPC BC | oipc.bc.ca |
| Quebec | CAI Quebec | cai.gouv.qc.ca |

### B. Compliance Checklist

- [ ] Privacy Impact Assessment completed
- [ ] Data Processing Agreement with Salesforce
- [ ] Consent mechanisms implemented
- [ ] Audit logging configured
- [ ] Access controls implemented
- [ ] Training program established
- [ ] Incident response plan documented
- [ ] Breach notification procedures defined
- [ ] Data residency requirements verified
- [ ] Regulatory notifications (if required)

### C. Document References

- PIPEDA: https://laws-lois.justice.gc.ca/eng/acts/P-8.6/
- PHIPA: https://www.ontario.ca/laws/statute/04p03
- HIA: https://www.qp.alberta.ca/documents/Acts/H05.pdf
- Salesforce Trust: https://trust.salesforce.com
- Einstein Trust Layer: https://www.salesforce.com/einstein/trust-layer/

---

*Document maintained by Privacy & Compliance team. Last updated: November 2024*
