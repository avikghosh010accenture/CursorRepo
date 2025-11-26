# Technical Architecture: Agentforce for Canadian Healthcare

**Document ID:** ARB-2024-TECH-001  
**Version:** 1.0  
**Date:** November 2024  
**Classification:** Confidential - Technical

---

## 1. Architecture Overview

### 1.1 Solution Context

This document details the technical architecture for deploying Salesforce Agentforce within a Canadian healthcare environment, ensuring compliance with health information regulations while leveraging AI capabilities for enhanced patient and provider experiences.

### 1.2 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          SOLUTION ARCHITECTURE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   CHANNELS                         AGENTFORCE PLATFORM                       │
│   ┌──────────┐                    ┌────────────────────────────────────┐    │
│   │  Web     │──────┐             │         AGENT RUNTIME              │    │
│   │  Portal  │      │             │  ┌────────────────────────────┐   │    │
│   └──────────┘      │             │  │       Agent Manager        │   │    │
│   ┌──────────┐      │             │  │  • Conversation State      │   │    │
│   │  Mobile  │──────┤             │  │  • Context Management      │   │    │
│   │   App    │      │             │  │  • Session Handling        │   │    │
│   └──────────┘      │             │  └────────────────────────────┘   │    │
│   ┌──────────┐      │  ┌──────┐   │  ┌────────────────────────────┐   │    │
│   │   SMS    │──────┼──│ API  │───┤  │    Topic Classification   │   │    │
│   │          │      │  │ GW   │   │  │  • Intent Recognition      │   │    │
│   └──────────┘      │  └──────┘   │  │  • Entity Extraction       │   │    │
│   ┌──────────┐      │             │  │  • Slot Filling            │   │    │
│   │  Voice   │──────┤             │  └────────────────────────────┘   │    │
│   │  (IVR)   │      │             │  ┌────────────────────────────┐   │    │
│   └──────────┘      │             │  │     Action Executor        │   │    │
│   ┌──────────┐      │             │  │  • Flow Invocation         │   │    │
│   │  Chat    │──────┘             │  │  • Apex Actions            │   │    │
│   │          │                    │  │  • External Services       │   │    │
│   └──────────┘                    │  └────────────────────────────┘   │    │
│                                   └────────────────────────────────────┘    │
│                                                  │                          │
│                                   ┌──────────────┴──────────────┐           │
│                                   │     EINSTEIN TRUST LAYER    │           │
│                                   │  ┌────────┐ ┌────────────┐  │           │
│                                   │  │Masking │ │ Grounding  │  │           │
│                                   │  └────────┘ └────────────┘  │           │
│                                   │  ┌────────┐ ┌────────────┐  │           │
│                                   │  │ Audit  │ │ Toxicity   │  │           │
│                                   │  └────────┘ └────────────┘  │           │
│                                   └─────────────────────────────┘           │
│                                                  │                          │
│   ┌──────────────────────────────────────────────┴─────────────────────┐   │
│   │                    SALESFORCE DATA PLATFORM                         │   │
│   │                                                                     │   │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐ │   │
│   │  │ Health Cloud│  │ Data Cloud  │  │Service Cloud│  │ MuleSoft  │ │   │
│   │  │             │  │             │  │             │  │           │ │   │
│   │  │ • Patients  │  │ • Unified   │  │ • Cases     │  │ • EHR     │ │   │
│   │  │ • Providers │  │   Profiles  │  │ • Knowledge │  │ • Labs    │ │   │
│   │  │ • Care Plans│  │ • Segments  │  │ • Routing   │  │ • Pharmacy│ │   │
│   │  │ • Encounters│  │ • Insights  │  │ • SLAs      │  │ • Billing │ │   │
│   │  └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘ │   │
│   │                                                                     │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    EXTERNAL SYSTEMS (MULESOFT)                       │   │
│   │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐    │   │
│   │  │    EHR     │  │   Lab      │  │  Pharmacy  │  │  Billing   │    │   │
│   │  │  Systems   │  │  Systems   │  │  Systems   │  │  Systems   │    │   │
│   │  └────────────┘  └────────────┘  └────────────┘  └────────────┘    │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Agentforce Components

### 2.1 Agent Studio

Agent Studio is the low-code/no-code environment for creating and managing agents.

#### 2.1.1 Key Capabilities

| Capability | Description | Healthcare Application |
|------------|-------------|----------------------|
| **Agent Builder** | Visual agent creation interface | Design patient-facing agents |
| **Topic Manager** | Define conversation domains | Appointments, FAQs, Refills |
| **Action Library** | Reusable action components | Book appointment, Check status |
| **Testing Console** | Interactive testing environment | Validate responses |
| **Analytics Dashboard** | Performance monitoring | Track resolution rates |

#### 2.1.2 Agent Configuration

```yaml
# Example Agent Configuration (Conceptual)
agent:
  name: "Patient Service Agent"
  description: "24/7 patient self-service assistant"
  language: "en-CA, fr-CA"
  
  topics:
    - name: "Appointment Management"
      priority: 1
      intents:
        - "book_appointment"
        - "reschedule_appointment"
        - "cancel_appointment"
        - "check_appointment_status"
      
    - name: "General Information"
      priority: 2
      intents:
        - "clinic_hours"
        - "clinic_location"
        - "wait_times"
        
    - name: "Prescription Refills"
      priority: 3
      intents:
        - "refill_request"
        - "refill_status"
        
  guardrails:
    - no_clinical_advice: true
    - escalate_urgent: true
    - phi_protection: enabled
    - bilingual_support: true
```

### 2.2 Topics and Intents

Topics organize agent capabilities into logical domains.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     TOPIC HIERARCHY                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                    PATIENT SERVICE AGENT                          │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                │                                         │
│         ┌──────────────────────┼──────────────────────┐                 │
│         ▼                      ▼                      ▼                 │
│  ┌─────────────┐       ┌─────────────┐       ┌─────────────┐           │
│  │ Appointments│       │   General   │       │ Prescriptions│          │
│  │   Topic     │       │ Information │       │    Topic     │          │
│  └──────┬──────┘       └──────┬──────┘       └──────┬──────┘           │
│         │                     │                     │                   │
│    ┌────┴────┐           ┌────┴────┐           ┌────┴────┐             │
│    ▼         ▼           ▼         ▼           ▼         ▼             │
│ ┌──────┐ ┌──────┐   ┌──────┐ ┌──────┐   ┌──────┐ ┌──────┐             │
│ │ Book │ │Cancel│   │Hours │ │Wait  │   │Refill│ │Status│             │
│ │      │ │      │   │      │ │Times │   │      │ │      │             │
│ └──────┘ └──────┘   └──────┘ └──────┘   └──────┘ └──────┘             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Actions

Actions are the executable components that agents invoke to complete tasks.

#### 2.3.1 Action Types

| Type | Description | Example |
|------|-------------|---------|
| **Flow Actions** | Salesforce Flows triggered by agent | Appointment booking flow |
| **Apex Actions** | Custom Apex methods for complex logic | Eligibility verification |
| **External Actions** | MuleSoft/API integrations | EHR query |
| **Prompt Actions** | LLM-powered text generation | Summarize care plan |
| **Knowledge Actions** | Search and retrieve articles | FAQ responses |

#### 2.3.2 Action Implementation Pattern

```apex
// Example Apex Action for Appointment Booking
public class AgentforceAppointmentAction {
    
    @InvocableMethod(
        label='Book Patient Appointment'
        description='Creates appointment in scheduling system'
        category='Healthcare'
    )
    public static List<AppointmentResult> bookAppointment(
        List<AppointmentRequest> requests
    ) {
        List<AppointmentResult> results = new List<AppointmentResult>();
        
        for (AppointmentRequest request : requests) {
            try {
                // Validate patient identity
                Patient__c patient = validatePatient(request.patientId);
                
                // Check availability via integration
                SchedulingService.Availability availability = 
                    SchedulingService.checkAvailability(
                        request.providerId,
                        request.requestedDate,
                        request.appointmentType
                    );
                
                if (availability.isAvailable) {
                    // Create appointment
                    Appointment__c apt = new Appointment__c(
                        Patient__c = patient.Id,
                        Provider__c = request.providerId,
                        Scheduled_DateTime__c = availability.confirmedSlot,
                        Type__c = request.appointmentType,
                        Status__c = 'Confirmed'
                    );
                    insert apt;
                    
                    results.add(new AppointmentResult(
                        true,
                        'Appointment confirmed for ' + 
                        availability.confirmedSlot.format(),
                        apt.Id
                    ));
                } else {
                    results.add(new AppointmentResult(
                        false,
                        'No availability. Alternative dates: ' + 
                        String.join(availability.alternativeDates, ', '),
                        null
                    ));
                }
            } catch (Exception e) {
                results.add(new AppointmentResult(
                    false,
                    'Unable to process request. Please try again.',
                    null
                ));
                // Log error for investigation
                ErrorLogger.logAgentError(e, request);
            }
        }
        
        return results;
    }
    
    public class AppointmentRequest {
        @InvocableVariable(required=true)
        public String patientId;
        
        @InvocableVariable(required=true)
        public String providerId;
        
        @InvocableVariable(required=true)
        public DateTime requestedDate;
        
        @InvocableVariable(required=true)
        public String appointmentType;
    }
    
    public class AppointmentResult {
        @InvocableVariable
        public Boolean success;
        
        @InvocableVariable
        public String message;
        
        @InvocableVariable
        public String appointmentId;
        
        public AppointmentResult(Boolean s, String m, String id) {
            this.success = s;
            this.message = m;
            this.appointmentId = id;
        }
    }
}
```

---

## 3. Einstein Trust Layer

### 3.1 Overview

The Einstein Trust Layer is the foundational security and governance framework that ensures AI operations are safe, secure, and compliant with healthcare regulations.

### 3.2 Trust Layer Components

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     EINSTEIN TRUST LAYER                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    DATA PROTECTION                               │    │
│  │                                                                   │    │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐        │    │
│  │  │  PHI Masking  │  │ Zero Retention│  │  Encryption   │        │    │
│  │  │               │  │               │  │               │        │    │
│  │  │ • PII fields  │  │ • No prompt   │  │ • TLS 1.3     │        │    │
│  │  │ • Health data │  │   storage     │  │ • AES-256     │        │    │
│  │  │ • Dynamic     │  │ • No training │  │ • Key mgmt    │        │    │
│  │  │   masking     │  │   on data     │  │               │        │    │
│  │  └───────────────┘  └───────────────┘  └───────────────┘        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    RESPONSE QUALITY                              │    │
│  │                                                                   │    │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐        │    │
│  │  │   Grounding   │  │   Toxicity    │  │  Hallucination│        │    │
│  │  │               │  │   Detection   │  │  Prevention   │        │    │
│  │  │ • CRM data    │  │               │  │               │        │    │
│  │  │ • Knowledge   │  │ • Content     │  │ • Confidence  │        │    │
│  │  │   articles    │  │   filtering   │  │   scores      │        │    │
│  │  │ • Verified    │  │ • Policy      │  │ • Citation    │        │    │
│  │  │   sources     │  │   enforcement │  │   required    │        │    │
│  │  └───────────────┘  └───────────────┘  └───────────────┘        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    GOVERNANCE                                    │    │
│  │                                                                   │    │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐        │    │
│  │  │  Audit Trail  │  │   Guardrails  │  │  Human-in-    │        │    │
│  │  │               │  │               │  │  the-Loop     │        │    │
│  │  │ • Full logs   │  │ • Action      │  │               │        │    │
│  │  │ • Timestamps  │  │   limits      │  │ • Escalation  │        │    │
│  │  │ • User/agent  │  │ • Topic       │  │   triggers    │        │    │
│  │  │   context     │  │   boundaries  │  │ • Approval    │        │    │
│  │  │ • Compliance  │  │ • Time-based  │  │   workflows   │        │    │
│  │  └───────────────┘  └───────────────┘  └───────────────┘        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 PHI Protection Implementation

```apex
// Example: Custom PHI Masking Configuration
public class HealthcarePHIMaskingConfig {
    
    // Fields to mask before LLM processing
    private static final Set<String> MASKED_FIELDS = new Set<String>{
        'HealthCloudGA__EhrPatient__c.HealthCloudGA__SourceSystemId__c',
        'HealthCloudGA__EhrPatient__c.HealthCloudGA__MRN__c',
        'Contact.SSN__c',
        'Contact.HealthCardNumber__c',
        'Contact.Birthdate',
        'HealthCloudGA__CarePlan__c.HealthCloudGA__ClinicalNotes__c'
    };
    
    // Regex patterns for dynamic masking in free text
    private static final Map<String, Pattern> DYNAMIC_PATTERNS = 
        new Map<String, Pattern>{
        'HEALTH_CARD' => Pattern.compile('\\d{4}-\\d{3}-\\d{3}'),
        'SIN' => Pattern.compile('\\d{3}-\\d{3}-\\d{3}'),
        'PHONE' => Pattern.compile('\\(\\d{3}\\)\\s*\\d{3}-\\d{4}'),
        'DATE_OF_BIRTH' => Pattern.compile(
            '\\b(19|20)\\d{2}[-/](0[1-9]|1[0-2])[-/](0[1-9]|[12]\\d|3[01])\\b'
        )
    };
    
    @InvocableMethod(
        label='Apply PHI Masking'
        description='Masks PHI before sending to LLM'
    )
    public static List<String> maskPHI(List<String> inputs) {
        List<String> maskedOutputs = new List<String>();
        
        for (String input : inputs) {
            String masked = input;
            for (String patternName : DYNAMIC_PATTERNS.keySet()) {
                Pattern p = DYNAMIC_PATTERNS.get(patternName);
                Matcher m = p.matcher(masked);
                masked = m.replaceAll('[' + patternName + '_MASKED]');
            }
            maskedOutputs.add(masked);
        }
        
        return maskedOutputs;
    }
}
```

---

## 4. Data Architecture

### 4.1 Data Model Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     HEALTHCARE DATA MODEL                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌─────────────────┐         ┌─────────────────┐                       │
│   │     Account     │◄────────│     Contact     │                       │
│   │   (Household)   │         │    (Patient)    │                       │
│   └────────┬────────┘         └────────┬────────┘                       │
│            │                           │                                 │
│            │                    ┌──────┴──────────────┐                 │
│            │                    │                     │                 │
│            ▼                    ▼                     ▼                 │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐        │
│   │  Care Program   │  │   Care Plan     │  │   Appointment   │        │
│   │   Enrollment    │  │                 │  │                 │        │
│   └─────────────────┘  └────────┬────────┘  └────────┬────────┘        │
│                                 │                    │                  │
│                                 ▼                    ▼                  │
│                        ┌─────────────────┐  ┌─────────────────┐        │
│                        │   Care Plan     │  │   Clinical      │        │
│                        │   Problem       │  │   Encounter     │        │
│                        └─────────────────┘  └─────────────────┘        │
│                                                                          │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐        │
│   │   Healthcare    │  │    Coverage     │  │    Provider     │        │
│   │   Provider      │  │    Benefit      │  │    Network      │        │
│   └─────────────────┘  └─────────────────┘  └─────────────────┘        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Data Cloud Integration

Data Cloud provides the unified profile for Agentforce context:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     DATA CLOUD ARCHITECTURE                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   DATA SOURCES                    DATA CLOUD                             │
│   ┌──────────────┐               ┌─────────────────────────────────┐    │
│   │ Health Cloud │──────────────►│                                 │    │
│   └──────────────┘               │     ┌───────────────────┐       │    │
│   ┌──────────────┐               │     │  Unified Patient  │       │    │
│   │     EHR      │──────────────►│     │     Profile       │       │    │
│   └──────────────┘               │     │                   │       │    │
│   ┌──────────────┐               │     │ • Demographics    │       │    │
│   │   Pharmacy   │──────────────►│     │ • Care History    │       │    │
│   └──────────────┘               │     │ • Preferences     │       │    │
│   ┌──────────────┐               │     │ • Interactions    │       │    │
│   │    Portal    │──────────────►│     │ • Consents        │       │    │
│   └──────────────┘               │     └───────────────────┘       │    │
│   ┌──────────────┐               │              │                  │    │
│   │   Surveys    │──────────────►│              ▼                  │    │
│   └──────────────┘               │     ┌───────────────────┐       │    │
│                                  │     │   Calculated      │       │    │
│                                  │     │   Insights        │       │    │
│                                  │     │                   │       │    │
│                                  │     │ • Risk Scores     │       │    │
│                                  │     │ • Engagement      │       │    │
│                                  │     │ • Predictions     │       │    │
│                                  │     └─────────┬─────────┘       │    │
│                                  │               │                 │    │
│                                  └───────────────┼─────────────────┘    │
│                                                  ▼                       │
│                                         ┌───────────────┐               │
│                                         │  AGENTFORCE   │               │
│                                         │   Context     │               │
│                                         └───────────────┘               │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Data Residency Requirements

| Requirement | Implementation |
|-------------|----------------|
| **Canadian Data Residency** | Hyperforce Canada region |
| **Encryption at Rest** | AES-256, customer-managed keys optional |
| **Encryption in Transit** | TLS 1.3 |
| **Backup Location** | Canadian secondary region |
| **LLM Processing** | Einstein Trust Layer ensures no data storage |

---

## 5. Integration Architecture

### 5.1 Integration Patterns

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     INTEGRATION ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   SALESFORCE PLATFORM              MULESOFT                              │
│   ┌─────────────────────┐         ┌─────────────────────────────────┐   │
│   │                     │         │                                 │   │
│   │  ┌───────────────┐  │         │  ┌─────────────────────────┐   │   │
│   │  │  Agentforce   │  │◄───────►│  │   Healthcare API        │   │   │
│   │  │               │  │   REST   │  │   Experience Layer      │   │   │
│   │  └───────────────┘  │         │  └───────────┬─────────────┘   │   │
│   │                     │         │              │                  │   │
│   │  ┌───────────────┐  │         │  ┌───────────┴─────────────┐   │   │
│   │  │ Health Cloud  │  │◄───────►│  │   Process API Layer     │   │   │
│   │  │               │  │  Events │  │                         │   │   │
│   │  └───────────────┘  │         │  │  ┌─────┐ ┌─────┐ ┌────┐ │   │   │
│   │                     │         │  │  │ EHR │ │ Lab │ │Phcy│ │   │   │
│   │  ┌───────────────┐  │         │  │  │ API │ │ API │ │API │ │   │   │
│   │  │  Data Cloud   │  │◄───────►│  │  └─────┘ └─────┘ └────┘ │   │   │
│   │  │               │  │  Batch  │  └─────────────────────────┘   │   │
│   │  └───────────────┘  │         │              │                  │   │
│   │                     │         │  ┌───────────┴─────────────┐   │   │
│   │  ┌───────────────┐  │         │  │   System API Layer      │   │   │
│   │  │ Service Cloud │  │◄───────►│  │                         │   │   │
│   │  │               │  │         │  │  ┌─────┐ ┌─────┐ ┌────┐ │   │   │
│   │  └───────────────┘  │         │  │  │EPIC │ │CERN │ │HL7 │ │   │   │
│   │                     │         │  │  └─────┘ └─────┘ └────┘ │   │   │
│   └─────────────────────┘         │  └─────────────────────────┘   │   │
│                                   │                                 │   │
│                                   └─────────────────────────────────┘   │
│                                                                          │
│   EXTERNAL SYSTEMS                                                       │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│   │  EPIC EHR   │  │  Cerner     │  │   Lab       │  │  Pharmacy   │   │
│   │             │  │             │  │  Systems    │  │   Systems   │   │
│   └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Integration Standards

| Standard | Usage |
|----------|-------|
| **HL7 FHIR R4** | Healthcare data exchange |
| **OAuth 2.0** | API authentication |
| **SAML 2.0** | SSO for providers |
| **mTLS** | Service-to-service security |
| **OpenID Connect** | Identity federation |

### 5.3 Event-Driven Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     EVENT ARCHITECTURE                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   PUBLISHERS                      EVENT BUS                              │
│   ┌──────────────┐               ┌─────────────────────────────────┐    │
│   │ Agentforce   │──────────────►│                                 │    │
│   │  (Actions)   │               │  ┌───────────────────────────┐  │    │
│   └──────────────┘               │  │  Platform Events          │  │    │
│   ┌──────────────┐               │  │  • Appointment_Created__e │  │    │
│   │ Health Cloud │──────────────►│  │  • Prescription_Refill__e │  │    │
│   │              │               │  │  • Patient_Updated__e     │  │    │
│   └──────────────┘               │  │  • Escalation_Required__e │  │    │
│   ┌──────────────┐               │  └───────────────────────────┘  │    │
│   │   MuleSoft   │──────────────►│              │                  │    │
│   │  (External)  │               │              ▼                  │    │
│   └──────────────┘               │  ┌───────────────────────────┐  │    │
│                                  │  │  Change Data Capture      │  │    │
│                                  │  │  • Contact changes        │  │    │
│                                  │  │  • Case updates           │  │    │
│                                  │  │  • Care Plan changes      │  │    │
│                                  │  └───────────────────────────┘  │    │
│                                  └─────────────────┬───────────────┘    │
│                                                    │                     │
│   SUBSCRIBERS                                      ▼                     │
│   ┌──────────────┐               ┌─────────────────────────────────┐    │
│   │ Data Cloud   │◄──────────────│  Event Processing               │    │
│   │              │               │                                 │    │
│   └──────────────┘               └─────────────────────────────────┘    │
│   ┌──────────────┐                         │                            │
│   │   MuleSoft   │◄────────────────────────┤                            │
│   │              │                         │                            │
│   └──────────────┘                         │                            │
│   ┌──────────────┐                         │                            │
│   │ Notification │◄────────────────────────┘                            │
│   │   Service    │                                                      │
│   └──────────────┘                                                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Security Architecture

### 6.1 Security Layers

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     SECURITY ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 1: PERIMETER SECURITY                                      │  │
│  │  • WAF (Web Application Firewall)                                 │  │
│  │  • DDoS Protection                                                 │  │
│  │  • Rate Limiting                                                   │  │
│  │  • IP Whitelisting (for admin access)                             │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 2: IDENTITY & ACCESS                                       │  │
│  │  • SAML/OIDC SSO                                                  │  │
│  │  • MFA (Multi-Factor Authentication)                              │  │
│  │  • Role-Based Access Control (RBAC)                               │  │
│  │  • Session Management                                              │  │
│  │  • Privileged Access Management                                    │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 3: DATA SECURITY                                           │  │
│  │  • Field-Level Security                                           │  │
│  │  • Record-Level Security (Sharing Rules)                          │  │
│  │  • Encryption (Shield Platform Encryption)                        │  │
│  │  • Data Masking                                                    │  │
│  │  • Data Classification                                             │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 4: AI SECURITY (EINSTEIN TRUST LAYER)                      │  │
│  │  • Prompt Injection Protection                                     │  │
│  │  • PHI Masking                                                     │  │
│  │  • Zero Data Retention                                             │  │
│  │  • Output Validation                                               │  │
│  │  • Guardrails & Boundaries                                         │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  LAYER 5: MONITORING & RESPONSE                                   │  │
│  │  • Security Event Monitoring                                       │  │
│  │  • Anomaly Detection                                               │  │
│  │  • Audit Logging                                                   │  │
│  │  • Incident Response                                               │  │
│  │  • Threat Intelligence                                             │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Access Control Model

| Role | Permissions | Data Access |
|------|-------------|-------------|
| **Patient** | Self-service via agent | Own records only |
| **Receptionist** | Scheduling, basic info | Assigned clinic patients |
| **Nurse** | Clinical views | Care team patients |
| **Physician** | Full clinical access | Care team patients |
| **Administrator** | System configuration | All patients (audited) |
| **Agent (Agentforce)** | Defined actions only | Context-based (verified) |

### 6.3 Audit Requirements

```apex
// Example: Custom Audit Logger for Agentforce Interactions
public class AgentforceAuditLogger {
    
    @InvocableMethod(
        label='Log Agent Interaction'
        description='Creates audit record for agent interactions'
    )
    public static void logInteraction(List<AuditRequest> requests) {
        List<Agent_Audit_Log__c> logs = new List<Agent_Audit_Log__c>();
        
        for (AuditRequest request : requests) {
            Agent_Audit_Log__c log = new Agent_Audit_Log__c(
                Session_Id__c = request.sessionId,
                Patient_Id__c = request.patientId,
                Agent_Name__c = request.agentName,
                Topic__c = request.topic,
                Action_Taken__c = request.actionTaken,
                Action_Result__c = request.actionResult,
                PHI_Accessed__c = request.phiAccessed,
                Escalated_To_Human__c = request.escalated,
                Timestamp__c = Datetime.now(),
                User_IP_Address__c = maskIPAddress(request.ipAddress),
                Consent_Verified__c = request.consentVerified
            );
            logs.add(log);
        }
        
        // Insert with elevated privileges for audit integrity
        Database.insert(logs, AccessLevel.SYSTEM_MODE);
    }
    
    private static String maskIPAddress(String ip) {
        // Mask last octet for privacy while maintaining audit value
        if (String.isBlank(ip)) return 'Unknown';
        List<String> octets = ip.split('\\.');
        if (octets.size() == 4) {
            octets[3] = 'xxx';
            return String.join(octets, '.');
        }
        return ip;
    }
    
    public class AuditRequest {
        @InvocableVariable public String sessionId;
        @InvocableVariable public String patientId;
        @InvocableVariable public String agentName;
        @InvocableVariable public String topic;
        @InvocableVariable public String actionTaken;
        @InvocableVariable public String actionResult;
        @InvocableVariable public Boolean phiAccessed;
        @InvocableVariable public Boolean escalated;
        @InvocableVariable public String ipAddress;
        @InvocableVariable public Boolean consentVerified;
    }
}
```

---

## 7. Deployment Architecture

### 7.1 Environment Strategy

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     ENVIRONMENT ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   DEVELOPMENT          TESTING            STAGING          PRODUCTION   │
│   ┌──────────┐        ┌──────────┐       ┌──────────┐     ┌──────────┐ │
│   │          │        │          │       │          │     │          │ │
│   │   DEV    │───────►│    QA    │──────►│   UAT    │────►│   PROD   │ │
│   │  Sandbox │  CI/CD │  Sandbox │ CI/CD │  Sandbox │CI/CD│   Org    │ │
│   │          │        │          │       │          │     │          │ │
│   └──────────┘        └──────────┘       └──────────┘     └──────────┘ │
│                                                                          │
│   • Developer         • Automated        • User           • Production  │
│     Testing             Tests             Acceptance       Operations   │
│   • Unit Tests        • Integration      • Performance    • Monitoring  │
│   • Local Builds      • Security Scans   • Compliance     • 24/7 Support│
│                                            Validation                    │
│                                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                    CI/CD PIPELINE (DevOps Center)               │   │
│   │                                                                  │   │
│   │  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐   │   │
│   │  │ Source │  │ Build  │  │  Test  │  │Security│  │ Deploy │   │   │
│   │  │Control │─►│        │─►│        │─►│  Scan  │─►│        │   │   │
│   │  │  Git   │  │  sfdx  │  │ Apex/  │  │ PMD/   │  │  sfdx  │   │   │
│   │  └────────┘  └────────┘  │  Jest  │  │ OWASP  │  └────────┘   │   │
│   │                          └────────┘  └────────┘               │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Hyperforce Canada Deployment

| Configuration | Value |
|---------------|-------|
| **Instance** | Hyperforce Canada |
| **Region** | Canada (Montreal/Toronto) |
| **Compliance** | SOC 2 Type II, ISO 27001, PIPEDA |
| **Data Residency** | All data in Canadian data centers |
| **Backup** | Canadian secondary region |
| **SLA** | 99.9% uptime |

---

## 8. Performance Requirements

### 8.1 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Agent Response Time | < 3 seconds | P95 latency |
| Action Execution | < 5 seconds | P95 latency |
| Concurrent Users | 500+ | Peak load |
| Throughput | 100 conversations/minute | Sustained |
| Availability | 99.9% | Monthly |

### 8.2 Scalability Considerations

- **Horizontal Scaling:** Agentforce scales automatically with Salesforce platform
- **Caching:** Leverage Platform Cache for frequently accessed data
- **Asynchronous Processing:** Use Queueable/Batch for heavy operations
- **Rate Limiting:** Implement client-side throttling for integrations

---

## 9. Monitoring and Observability

### 9.1 Monitoring Stack

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     MONITORING ARCHITECTURE                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌───────────────────────────────────────────────────────────────────┐ │
│   │                    SALESFORCE PLATFORM                            │ │
│   │                                                                    │ │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐               │ │
│   │  │ Event       │  │ Shield      │  │ Einstein    │               │ │
│   │  │ Monitoring  │  │ Event       │  │ Analytics   │               │ │
│   │  │             │  │ Monitoring  │  │             │               │ │
│   │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘               │ │
│   │         │                │                │                       │ │
│   └─────────┼────────────────┼────────────────┼───────────────────────┘ │
│             │                │                │                         │
│             ▼                ▼                ▼                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                    AGGREGATION LAYER                            │   │
│   │                                                                  │   │
│   │  ┌─────────────────────────────────────────────────────────┐   │   │
│   │  │              Log Aggregation & SIEM                      │   │   │
│   │  │         (Splunk / Azure Sentinel / etc.)                 │   │   │
│   │  └─────────────────────────────────────────────────────────┘   │   │
│   │                           │                                     │   │
│   │         ┌─────────────────┼─────────────────┐                  │   │
│   │         ▼                 ▼                 ▼                  │   │
│   │  ┌───────────┐     ┌───────────┐     ┌───────────┐            │   │
│   │  │ Dashboards│     │  Alerts   │     │  Reports  │            │   │
│   │  │           │     │           │     │           │            │   │
│   │  └───────────┘     └───────────┘     └───────────┘            │   │
│   │                                                                  │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 9.2 Key Metrics

| Category | Metrics |
|----------|---------|
| **Agent Performance** | Resolution rate, escalation rate, response time |
| **User Experience** | CSAT, task completion rate, session duration |
| **System Health** | API response time, error rates, availability |
| **Security** | Failed auth attempts, anomaly detections, audit events |
| **Compliance** | PHI access logs, consent verification, data access |

---

## 10. Technical Decisions Record

### 10.1 Architecture Decision Records (ADRs)

#### ADR-001: Use Hyperforce Canada for Data Residency

**Status:** Approved  
**Context:** Canadian healthcare regulations require PHI to remain in Canada  
**Decision:** Deploy on Hyperforce Canada region  
**Consequences:** All data stored in Canadian data centers; some features may have delayed availability

#### ADR-002: MuleSoft for EHR Integration

**Status:** Approved  
**Context:** Need to integrate with multiple EHR systems (EPIC, Cerner)  
**Decision:** Use MuleSoft Anypoint Platform with Healthcare Accelerators  
**Consequences:** Additional licensing cost; proven healthcare integration patterns

#### ADR-003: Data Cloud for Unified Profiles

**Status:** Approved  
**Context:** Patient data scattered across multiple systems  
**Decision:** Implement Data Cloud for unified patient profiles  
**Consequences:** Enhanced agent context; requires data governance framework

#### ADR-004: Einstein Trust Layer for AI Governance

**Status:** Approved  
**Context:** PHI must be protected during AI processing  
**Decision:** Leverage Einstein Trust Layer with custom PHI masking  
**Consequences:** No patient data exposed to LLMs; comprehensive audit trail

---

## Appendices

### A. Technology Stack Summary

| Layer | Technology |
|-------|------------|
| AI Platform | Salesforce Agentforce |
| Trust Layer | Einstein Trust Layer |
| Healthcare | Health Cloud |
| Data Platform | Data Cloud |
| Service | Service Cloud |
| Integration | MuleSoft Anypoint |
| Security | Salesforce Shield |
| Identity | Salesforce Identity |
| Analytics | CRM Analytics |
| DevOps | Salesforce DevOps Center |

### B. Reference Architecture

See separate diagram files for detailed reference architectures.

---

*Document maintained by Solution Architecture team. Last updated: November 2024*
