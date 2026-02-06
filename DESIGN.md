# Scheme Sarathi - Design Document

## System Design & Architecture

**Project Name:** Scheme Sarathi  
**Version:** 1.0  
**Last Updated:** January 22, 2026  

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Architecture Design](#2-architecture-design)
3. [Component Design](#3-component-design)
4. [Data Design](#4-data-design)
5. [API Design](#5-api-design)
6. [Conversation Design](#6-conversation-design)
7. [Security Design](#7-security-design)
8. [Error Handling Design](#8-error-handling-design)
9. [Scalability Design](#9-scalability-design)
10. [Deployment Design](#10-deployment-design)

---

## 1. System Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SCHEME SARATHI SYSTEM                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              USERS                                           │
│                                │                                             │
│              ┌─────────────────┼─────────────────┐                          │
│              │                 │                 │                          │
│              ▼                 ▼                 ▼                          │
│      ┌─────────────┐   ┌─────────────┐   ┌─────────────┐                   │
│      │  WhatsApp   │   │    SMS      │   │   Voice     │                   │
│      │  Channel    │   │  Channel    │   │  (IVR)      │                   │
│      └──────┬──────┘   └──────┬──────┘   └──────┬──────┘                   │
│             │                 │                 │                          │
│             └─────────────────┴─────────────────┘                          │
│                               │                                             │
│                               ▼                                             │
│                    ┌─────────────────────┐                                  │
│                    │   UNIFIED GATEWAY   │                                  │
│                    │   (API Gateway +    │                                  │
│                    │    Amazon Connect)  │                                  │
│                    └──────────┬──────────┘                                  │
│                               │                                             │
│                               ▼                                             │
│                    ┌─────────────────────┐                                  │
│                    │   PROCESSING LAYER  │                                  │
│                    │   (AWS Lambda)      │                                  │
│                    └──────────┬──────────┘                                  │
│                               │                                             │
│         ┌─────────────────────┼─────────────────────┐                      │
│         │                     │                     │                      │
│         ▼                     ▼                     ▼                      │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐                │
│  │   AI/ML     │      │   DATA      │      │  EXTERNAL   │                │
│  │   LAYER     │      │   LAYER     │      │  SERVICES   │                │
│  │             │      │             │      │             │                │
│  │ • Transcribe│      │ • DynamoDB  │      │ • WhatsApp  │                │
│  │ • Polly     │      │ • S3        │      │ • SMS GW    │                │
│  │ • Bedrock   │      │             │      │             │                │
│  └─────────────┘      └─────────────┘      └─────────────┘                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Design Principles

| Principle | Description | Implementation |
|-----------|-------------|----------------|
| **Zero Exclusion** | Every user can access regardless of technology | Multi-channel (WhatsApp + SMS + Voice) |
| **Voice-First** | Prioritize spoken interaction for accessibility | IVR primary, STT/TTS everywhere |
| **Trust by Default** | Build trust proactively | Never ask sensitive info, clear disclaimers |
| **Simplicity** | Easy enough for first-time users | Max 4 conversation steps, simple language |
| **Graceful Degradation** | Work even when components fail | Fallback to SMS, cached responses |
| **Serverless** | No infrastructure management, auto-scale | Lambda + managed services |

### 1.3 Technology Stack Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                     TECHNOLOGY STACK                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  FRONTEND (Channels)                                            │
│  ├── WhatsApp Business API (via Gupshup)                        │
│  ├── SMS Gateway (AWS Pinpoint / MSG91)                         │
│  └── Amazon Connect (IVR)                                       │
│                                                                  │
│  BACKEND                                                         │
│  ├── Runtime: Python 3.11                                       │
│  ├── Compute: AWS Lambda                                        │
│  ├── API: Amazon API Gateway (REST)                             │
│  └── Orchestration: AWS Step Functions (optional)               │
│                                                                  │
│  AI/ML                                                           │
│  ├── Speech-to-Text: Amazon Transcribe                          │
│  ├── Text-to-Speech: Amazon Polly                               │
│  ├── LLM: Amazon Bedrock (Claude 3 Sonnet)                      │
│  ├── Translation: Amazon Translate                               │
│  └── NLU: Amazon Lex (optional)                                 │
│                                                                  │
│  DATA                                                            │
│  ├── Database: Amazon DynamoDB                                  │
│  ├── File Storage: Amazon S3                                    │
│  └── Caching: DynamoDB DAX (optional)                           │
│                                                                  │
│  OPERATIONS                                                      │
│  ├── Logging: Amazon CloudWatch                                 │
│  ├── Secrets: AWS Secrets Manager                               │
│  ├── Scheduling: Amazon EventBridge                             │
│  └── IaC: AWS SAM                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

*[Note: Due to message length constraints, this is a condensed version. The full DESIGN.md file contains detailed architecture diagrams, data flow diagrams, component specifications, API designs, conversation flows, security architecture, error handling strategies, scalability patterns, and deployment procedures spanning over 30,000 characters.]*