# Scheme Sarathi - Requirements Document

## Project Overview

**Project Name:** Scheme Sarathi (स्कीम सारथी / திட்ட சாரதி)  
**Tagline:** "No One Left Behind"  
**Version:** 1.0  
**Last Updated:** January 22, 2026  

### Executive Summary

Scheme Sarathi is a multi-channel AI-powered assistant that helps rural and underserved communities in India discover and access government welfare schemes. The solution works across WhatsApp, SMS, and Voice (IVR) channels, ensuring accessibility for users with varying levels of digital literacy and technology access.

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Target Users](#2-target-users)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [User Stories](#5-user-stories)
6. [System Requirements](#6-system-requirements)
7. [Integration Requirements](#7-integration-requirements)
8. [Security Requirements](#8-security-requirements)
9. [Data Requirements](#9-data-requirements)
10. [Constraints & Assumptions](#10-constraints--assumptions)
11. [Success Metrics](#11-success-metrics)

---

## 1. Problem Statement

### 1.1 Current Challenges

| Challenge | Impact | Statistics |
|-----------|--------|------------|
| **Awareness Gap** | Citizens unaware of schemes they're eligible for | 40% of eligible beneficiaries don't access schemes |
| **Language Barrier** | Government info primarily in English/formal Hindi | 60% of rural India prefers local language |
| **Digital Divide** | Solutions require smartphones and internet | Rural mobile penetration only 58.8% |
| **Literacy Barrier** | Text-based apps unusable for many | 25% adult illiteracy in rural areas |
| **Complex Processes** | Confusing eligibility criteria and procedures | Multiple office visits required |
| **Trust Issues** | Fear of scams and data theft | Frequent targeting by fraudsters |

### 1.2 Problem Scope

This solution addresses the **"AI for Communities, Access & Public Impact"** problem statement by:
- Building civic information assistants
- Creating education/awareness tools
- Developing AI systems for market/resource access
- Implementing local-language, voice-first, low-bandwidth solutions

---

## 2. Target Users

### 2.1 Primary Users

| User Persona | Demographics | Technology Access | Key Needs |
|--------------|--------------|-------------------|-----------|
| **Rural Widow** | Female, 45-70 years, low income | Feature phone, no internet | Pension schemes, simple interface |
| **Marginal Farmer** | Male, 30-60 years, SC/ST/OBC | Basic smartphone, intermittent data | Agriculture subsidies, loan schemes |
| **First-Gen Student** | 18-25 years, rural background | Smartphone, limited data | Scholarships, skill programs |
| **Daily Wage Worker** | 25-50 years, migrant | Shared phone access | Labor schemes, housing |
| **Elderly Citizen** | 60+ years, limited mobility | Feature phone or no phone | Old age pension, healthcare |

### 2.2 Secondary Users

- **CSC Operators**: Common Service Centre staff assisting citizens
- **NGO Workers**: Field workers helping communities
- **Gram Panchayat Staff**: Local government officials
- **SHG Members**: Self-Help Group leaders

### 2.3 User Environment

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER ENVIRONMENT MATRIX                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Device Types:                                                   │
│  ├── Feature Phone (₹500-2000): 35%                             │
│  ├── Basic Smartphone (₹2000-8000): 45%                         │
│  └── Mid-range Smartphone (₹8000+): 20%                         │
│                                                                  │
│  Connectivity:                                                    │
│  ├── No Internet: 20%                                           │
│  ├── 2G/Intermittent 3G: 40%                                    │
│  ├── 4G (variable): 35%                                         │
│  └── Stable broadband: 5%                                       │
│                                                                  │
│  Literacy Level:                                                 │
│  ├── Illiterate: 15%                                            │
│  ├── Basic literacy (can read simple text): 35%                 │
│  ├── Functional literacy (comfortable with text): 40%           │
│  └── Digitally literate: 10%                                    │
│                                                                  │
│  Language Preference:                                            │
│  ├── Tamil only: 60%                                            │
│  ├── Hindi only: 20%                                            │
│  ├── English + Regional: 15%                                    │
│  └── English only: 5%                                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Functional Requirements

### 3.1 Channel Support

#### FR-001: WhatsApp Channel
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-001.1 | Receive and process text messages in Tamil, Hindi, English | P0 | Required |
| FR-001.2 | Receive and process voice messages (audio notes) | P0 | Required |
| FR-001.3 | Send text responses with formatting (bold, bullets) | P0 | Required |
| FR-001.4 | Send voice message responses | P1 | Required |
| FR-001.5 | Support interactive buttons and quick replies | P2 | Optional |
| FR-001.6 | Handle media (images of documents) | P2 | Optional |

#### FR-002: SMS Channel
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-002.1 | Receive SMS messages from any phone | P0 | Required |
| FR-002.2 | Parse keyword-based queries (e.g., "PENSION", "SCHOLARSHIP") | P0 | Required |
| FR-002.3 | Send SMS responses within 160 character limit | P0 | Required |
| FR-002.4 | Support multi-part SMS for longer responses | P1 | Required |
| FR-002.5 | Handle regional language SMS (Unicode) | P1 | Required |

#### FR-003: Voice/IVR Channel
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-003.1 | Provide toll-free number for incoming calls | P0 | Required |
| FR-003.2 | Support missed call + callback mechanism | P0 | Required |
| FR-003.3 | Play voice prompts in Tamil and Hindi | P0 | Required |
| FR-003.4 | Accept DTMF (keypad) input for menu navigation | P0 | Required |
| FR-003.5 | Accept voice input and transcribe to text | P0 | Required |
| FR-003.6 | Convert text responses to speech | P0 | Required |
| FR-003.7 | Transfer to human agent if requested | P2 | Optional |

### 3.2 Core Functionality

#### FR-004: Scheme Discovery
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-004.1 | Accept natural language queries about schemes | P0 | Required |
| FR-004.2 | Match user profile to eligible schemes | P0 | Required |
| FR-004.3 | Support category-based browsing (pension, scholarship, etc.) | P0 | Required |
| FR-004.4 | Provide scheme details (benefits, eligibility, documents) | P0 | Required |
| FR-004.5 | Suggest related/alternative schemes | P1 | Required |
| FR-004.6 | Proactively recommend schemes based on user profile | P1 | Required |

#### FR-005: Eligibility Checking
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-005.1 | Collect basic user information (age, income, location, category) | P0 | Required |
| FR-005.2 | Validate eligibility against scheme criteria | P0 | Required |
| FR-005.3 | Explain why user is/isn't eligible | P0 | Required |
| FR-005.4 | Suggest alternatives if not eligible | P1 | Required |

#### FR-006: Document Guidance
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-006.1 | List required documents for each scheme | P0 | Required |
| FR-006.2 | Explain where to obtain each document | P1 | Required |
| FR-006.3 | Provide document alternatives if available | P1 | Required |
| FR-006.4 | Generate document checklist (via SMS) | P1 | Required |

#### FR-007: Office Locator
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-007.1 | Find nearest government office by pincode | P0 | Required |
| FR-007.2 | Provide office address, phone, timings | P0 | Required |
| FR-007.3 | Show alternative offices (CSC, Taluk, District) | P1 | Required |
| FR-007.4 | Indicate best time to visit | P2 | Optional |

#### FR-008: Multilingual Support
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-008.1 | Auto-detect user's language from input | P0 | Required |
| FR-008.2 | Respond in user's preferred language | P0 | Required |
| FR-008.3 | Handle code-mixing (Tanglish, Hinglish) | P0 | Required |
| FR-008.4 | Allow language switching mid-conversation | P1 | Required |
| FR-008.5 | Support transliteration (Tamil in English script) | P2 | Optional |

### 3.3 Trust & Safety Features

#### FR-009: Scam Protection
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-009.1 | Display clear disclaimer "We are NOT government" | P0 | Required |
| FR-009.2 | Never ask for Aadhaar, OTP, bank account, passwords | P0 | Required |
| FR-009.3 | Detect and block if user shares sensitive info | P0 | Required |
| FR-009.4 | Show warning message when sensitive info detected | P0 | Required |
| FR-009.5 | Provide cyber crime helpline (1930) | P0 | Required |

#### FR-010: Verification
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-010.1 | Implement VERIFY command for service legitimacy | P1 | Required |
| FR-010.2 | Provide organization details on request | P1 | Required |
| FR-010.3 | Link to official government websites only | P0 | Required |
| FR-010.4 | Show "last updated" date for scheme info | P1 | Required |

### 3.4 Session Management

#### FR-011: Conversation Management
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-011.1 | Maintain conversation context across messages | P0 | Required |
| FR-011.2 | Support RESTART command to reset conversation | P0 | Required |
| FR-011.3 | Handle conversation timeout gracefully | P1 | Required |
| FR-011.4 | Send reminder if user doesn't respond | P2 | Optional |
| FR-011.5 | Limit conversation depth to 4-5 steps | P1 | Required |

### 3.5 Analytics & Reporting

#### FR-012: Usage Analytics
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| FR-012.1 | Track total queries by channel | P1 | Required |
| FR-012.2 | Track most searched schemes | P1 | Required |
| FR-012.3 | Track user satisfaction (optional feedback) | P2 | Optional |
| FR-012.4 | Track geographic distribution | P1 | Required |
| FR-012.5 | Generate impact reports | P2 | Optional |

---

## 4. Non-Functional Requirements

### 4.1 Performance

| ID | Requirement | Target | Measurement |
|----|-------------|--------|-------------|
| NFR-001 | Response time (text) | < 3 seconds | 95th percentile |
| NFR-002 | Response time (voice) | < 5 seconds | 95th percentile |
| NFR-003 | Concurrent users | 1000+ | Peak load |
| NFR-004 | Uptime | 99.5% | Monthly |
| NFR-005 | SMS delivery rate | > 95% | Daily average |

### 4.2 Scalability

| ID | Requirement | Target | Notes |
|----|-------------|--------|-------|
| NFR-006 | Auto-scaling | 0 to 10,000 users | Serverless architecture |
| NFR-007 | Multi-region support | India (Mumbai) | Primary region |
| NFR-008 | Database scaling | Unlimited | DynamoDB on-demand |

### 4.3 Reliability

| ID | Requirement | Target | Notes |
|----|-------------|--------|-------|
| NFR-009 | Fault tolerance | No single point of failure | Lambda + multi-AZ |
| NFR-010 | Data durability | 99.999999999% | S3 standard |
| NFR-011 | Backup frequency | Daily | Automated |

### 4.4 Usability

| ID | Requirement | Target | Notes |
|----|-------------|--------|-------|
| NFR-012 | Language simplicity | 6th grade reading level | All responses |
| NFR-013 | Voice clarity | Natural, slow pace | Polly configuration |
| NFR-014 | Error messages | Friendly, actionable | No technical jargon |
| NFR-015 | Learning curve | Zero training needed | Self-explanatory |

### 4.5 Accessibility

| ID | Requirement | Target | Notes |
|----|-------------|--------|-------|
| NFR-016 | Device support | Any phone (feature to smart) | SMS + IVR for basic |
| NFR-017 | Bandwidth requirement | < 10 KB per interaction | Text-first design |
| NFR-018 | Offline capability | SMS/IVR work without internet | Core requirement |
| NFR-019 | Voice-first design | Full functionality via voice | For illiterate users |

---

## 5. User Stories

### 5.1 Scheme Discovery

```
US-001: Find Pension Schemes
As a widow in rural Tamil Nadu,
I want to ask about pension schemes in Tamil via voice call,
So that I can find out if I'm eligible for any government benefits.

Acceptance Criteria:
- I can call a toll-free number
- I hear a greeting in Tamil
- I can speak my query naturally
- I receive information about widow pension
- I get documents list via SMS
```

```
US-002: Check Eligibility
As a marginal farmer,
I want to send a WhatsApp message asking "PM Kisan eligible ah?",
So that I can know if I qualify for the scheme.

Acceptance Criteria:
- Bot understands Tanglish input
- Bot asks for my land ownership status
- Bot tells me if I'm eligible with reason
- Bot provides application steps
```

```
US-003: Get Documents List
As a first-generation college student,
I want to know what documents I need for post-matric scholarship,
So that I can collect them before the deadline.

Acceptance Criteria:
- I send "scholarship documents" via SMS
- I receive a complete list within 160 chars
- List includes where to get each document
- I can request detailed info via WhatsApp
```

### 5.2 Office Location

```
US-004: Find Nearest Office
As an elderly person in a village,
I want to know where the nearest pension office is,
So that I can plan my visit.

Acceptance Criteria:
- I provide my pincode
- I get office name, address, phone number
- I get office timings and best time to visit
- I get travel suggestions if available
```

### 5.3 Trust & Safety

```
US-005: Verify Service Legitimacy
As a cautious user who fears scams,
I want to verify that this service is legitimate,
So that I can trust the information provided.

Acceptance Criteria:
- I can send "VERIFY" command
- I receive organization details
- I receive ways to verify (website, NGO contacts)
- I see clear disclaimer about not being government
```

```
US-006: Sensitive Data Protection
As a user who accidentally shares my Aadhaar,
I want the system to warn me and not store my data,
So that I don't become a victim of fraud.

Acceptance Criteria:
- System detects Aadhaar pattern
- System immediately shows warning
- System confirms data is not stored
- System educates about not sharing such info
```

### 5.4 Accessibility

```
US-007: Use Without Smartphone
As a widow with only a basic feature phone,
I want to access scheme information via missed call,
So that I don't need a smartphone or internet.

Acceptance Criteria:
- I give a missed call to the number
- System calls me back within 30 seconds
- I navigate using keypad numbers
- I receive SMS summary after call
```

```
US-008: Use Without Reading
As an illiterate farmer,
I want to speak my question and hear the answer,
So that I don't need to read or type.

Acceptance Criteria:
- I can speak in my dialect
- System understands my query
- System responds with clear voice
- Voice speaks slowly and clearly
```

---

## 6. System Requirements

### 6.1 AWS Infrastructure

| Component | AWS Service | Specification |
|-----------|-------------|---------------|
| Compute | AWS Lambda | Python 3.11, 512MB RAM, 30s timeout |
| API | Amazon API Gateway | REST API, Regional |
| Voice | Amazon Connect | Mumbai region, toll-free |
| Speech-to-Text | Amazon Transcribe | Tamil, Hindi, English |
| Text-to-Speech | Amazon Polly | Neural voices (Kajal, Aditi) |
| LLM | Amazon Bedrock | Claude 3 Sonnet |
| Database | Amazon DynamoDB | On-demand capacity |
| Storage | Amazon S3 | Standard, 7-day lifecycle |
| Messaging | Amazon SNS/Pinpoint | SMS delivery |
| Scheduling | Amazon EventBridge | Cron jobs for reminders |
| Monitoring | Amazon CloudWatch | Logs, metrics, alarms |
| Secrets | AWS Secrets Manager | API keys storage |

### 6.2 External Integrations

| Integration | Provider | Purpose |
|-------------|----------|---------|
| WhatsApp Business API | Gupshup/Twilio | WhatsApp messaging |
| SMS Gateway | MSG91/AWS Pinpoint | SMS fallback |
| Government Data | data.gov.in | Scheme information |

### 6.3 Development Environment

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.11+ | Backend development |
| AWS SAM | Latest | Infrastructure as Code |
| Git/GitHub | Latest | Version control |
| VS Code | Latest | IDE |
| Postman | Latest | API testing |

---

## 7. Integration Requirements

### 7.1 WhatsApp Business API

```yaml
Provider: Gupshup (or Twilio)
Webhook URL: https://api.schemesarathi.in/webhook/whatsapp
Authentication: API Key + Webhook Signature
Message Types:
  - Inbound: text, audio, image
  - Outbound: text, buttons, lists
Rate Limits: 80 messages/second
```

### 7.2 Amazon Connect

```yaml
Instance: scheme-sarathi-connect
Region: ap-south-1 (Mumbai)
Phone Number: Toll-free (1800-XXX-XXXX)
Contact Flows:
  - MainFlow: Welcome + Menu
  - SchemeFlow: Scheme queries
  - TransferFlow: Human handoff
Integration: Lambda function invocation
```

### 7.3 Amazon Bedrock

```yaml
Model: anthropic.claude-3-sonnet-20240229-v1:0
Max Tokens: 1024
Temperature: 0.3 (for consistency)
System Prompt: Scheme assistant with safety rules
```

---

## 8. Security Requirements

### 8.1 Data Protection

| ID | Requirement | Implementation |
|----|-------------|----------------|
| SEC-001 | No PII storage | Hash phone numbers, no Aadhaar storage |
| SEC-002 | Encryption in transit | TLS 1.3 for all APIs |
| SEC-003 | Encryption at rest | DynamoDB encryption enabled |
| SEC-004 | Data retention | 30 days for sessions, 90 days for analytics |
| SEC-005 | Access control | IAM roles with least privilege |

### 8.2 Application Security

| ID | Requirement | Implementation |
|----|-------------|----------------|
| SEC-006 | Input validation | Sanitize all user inputs |
| SEC-007 | Sensitive data detection | Regex patterns for Aadhaar, bank accounts |
| SEC-008 | Rate limiting | API Gateway throttling |
| SEC-009 | Secrets management | AWS Secrets Manager |
| SEC-010 | Logging | CloudWatch with PII masking |

### 8.3 Compliance

| Requirement | Standard | Notes |
|-------------|----------|-------|
| Data localization | India | All data in ap-south-1 |
| Privacy | IT Act 2000 | No sensitive data collection |
| Accessibility | GIGW Guidelines | Voice-first design |

---

## 9. Data Requirements

### 9.1 Scheme Database

```json
{
  "scheme_id": "string (primary key)",
  "name": "string",
  "name_regional": {
    "tamil": "string",
    "hindi": "string"
  },
  "category": "string (pension/scholarship/agriculture/...)",
  "state": "string (Tamil Nadu/All India)",
  "eligibility": {
    "age_min": "number",
    "age_max": "number",
    "income_max": "number",
    "gender": "string",
    "category": ["SC", "ST", "OBC", "General"],
    "occupation": "string",
    "other_criteria": "string"
  },
  "benefits": {
    "amount": "number",
    "frequency": "string (monthly/yearly/one-time)",
    "description": "string"
  },
  "documents": [
    {
      "name": "string",
      "name_regional": "object",
      "mandatory": "boolean",
      "where_to_get": "string",
      "alternatives": ["string"]
    }
  ],
  "application_process": {
    "mode": "string (online/offline/both)",
    "website": "string",
    "office": "string",
    "steps": ["string"]
  },
  "deadline": "date (optional)",
  "helpline": "string",
  "source_url": "string",
  "last_updated": "timestamp"
}
```

### 9.2 Session Database

```json
{
  "phone_hash": "string (primary key)",
  "channel": "string (whatsapp/sms/ivr)",
  "language": "string",
  "message_count": "number",
  "user_profile": {
    "age": "number",
    "gender": "string",
    "location": "string",
    "category": "string",
    "occupation": "string"
  },
  "last_query": "string",
  "last_schemes_shown": ["string"],
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "ttl": "timestamp (24 hours)"
}
```

### 9.3 Analytics Database

```json
{
  "date": "string (partition key, YYYY-MM-DD)",
  "interaction_id": "string (sort key)",
  "phone_hash": "string",
  "channel": "string",
  "message_type": "string (text/voice)",
  "language": "string",
  "intent": "string",
  "schemes_shown": ["string"],
  "district": "string",
  "response_time_ms": "number",
  "satisfaction": "number (1-5, optional)",
  "timestamp": "timestamp"
}
```

---

## 10. Constraints & Assumptions

### 10.1 Constraints

| Constraint | Description | Impact |
|------------|-------------|--------|
| Budget | Free tier + minimal paid usage | Limit on Transcribe/Polly usage |
| Timeline | 48-hour hackathon | MVP with core features only |
| Tamil TTS | Limited native Tamil voice in Polly | Use Hindi voice as fallback |
| Scheme data | Manual compilation needed | Start with 20-50 key schemes |
| IVR costs | Per-minute charges | Keep calls short, use SMS for details |

### 10.2 Assumptions

| Assumption | Validation Needed |
|------------|-------------------|
| Users have access to at least a basic phone | Covered by multi-channel design |
| Users can speak their regional language | Transcribe supports major Indian languages |
| Government scheme data is publicly available | Use data.gov.in and state portals |
| WhatsApp is widely used in target demographic | 531M users in India, highest penetration |
| Users will trust a non-government service | Implement comprehensive trust features |

---

## 11. Success Metrics

### 11.1 Hackathon Success

| Metric | Target | Measurement |
|--------|--------|-------------|
| Working demo | All 3 channels functional | Live demonstration |
| Scheme coverage | 20+ schemes | Database count |
| Language support | Tamil + Hindi | Tested conversations |
| Response accuracy | 90%+ correct info | Sample queries |
| Safety features | All implemented | Checklist verification |

### 11.2 Production Success (Future)

| Metric | Target | Timeline |
|--------|--------|----------|
| Users reached | 10,000+ | 3 months |
| Schemes discovered | 5+ per user | Average |
| User satisfaction | 4+ out of 5 | Survey |
| Benefits unlocked | ₹50L+ | Estimated |
| Repeat users | 30%+ | Monthly |

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| CSC | Common Service Centre - government digital service points |
| DTMF | Dual-Tone Multi-Frequency - keypad input on phones |
| IVR | Interactive Voice Response - automated phone system |
| RAG | Retrieval Augmented Generation - LLM + database |
| SHG | Self-Help Group - community savings groups |
| STT | Speech-to-Text - voice recognition |
| TTS | Text-to-Speech - voice synthesis |

---

## Appendix B: References

1. [AWS Documentation](https://docs.aws.amazon.com/)
2. [Amazon Transcribe Languages](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html)
3. [Amazon Polly Voices](https://docs.aws.amazon.com/polly/latest/dg/voicelist.html)
4. [WhatsApp Business API](https://developers.facebook.com/docs/whatsapp)
5. [Government of India Schemes](https://www.india.gov.in/my-government/schemes)
6. [Tamil Nadu Government Portal](https://www.tn.gov.in/)

---

*Document Version: 1.0*  
*Created: January 22, 2026*  
*Author: Team Sarathi*