# Healthcare Claim Validation & Analytics System

> AI-Powered CMS-1500 Claim Processing with HIPAA Compliance — Built using the BMAD Multi-Agent Framework

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Django 5.2](https://img.shields.io/badge/django-5.2-green.svg)](https://www.djangoproject.com/)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![HIPAA Compliant](https://img.shields.io/badge/HIPAA-compliant-red.svg)](#hipaa-compliance--security)

---

## Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [Our Solution](#our-solution)
- [Built with BMAD Framework](#built-with-bmad-framework)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Validation Pipeline](#validation-pipeline)
- [HIPAA Compliance & Security](#hipaa-compliance--security)
- [API Endpoints](#api-endpoints)
- [Getting Started](#getting-started)
- [Running Tests](#running-tests)
- [Submission Documents](#submission-documents)

---

## Overview

This repository contains a **comprehensive healthcare claim validation and analytics platform** composed of two integrated components that validate CMS-1500 / 837P healthcare professional claims through a dual-phase pipeline — deterministic rule-based checks followed by AI-powered clinical analysis — before submitting them to the ClaimMD clearinghouse.

| Component | Description | Path |
|-----------|-------------|------|
| **claim-validator** | Reusable pip-installable Python validation library | [`/claim-validator`](claim-validator/) |
| **healthcare-claim-analyzer** | Production-ready Django REST API service | [`/healthcare-claim-analyzer`](healthcare-claim-analyzer/) |
| **submission-docs** | Architecture docs, PPT, and demo guide | [`/submission-docs`](submission-docs/) |

---

## The Problem

| Metric | Value |
|--------|-------|
| Annual cost of claim denials in US healthcare | **$262 Billion** |
| Claims denied on first submission | **~30%** |
| Denied claims never resubmitted | **~65%** |
| Cost to rework a single denied claim | **$25 – $118** |
| Preventable denials (coding, eligibility, auth) | **60 – 80%** |

The majority of healthcare claim denials are **preventable** — caused by coding errors, missing fields, eligibility mismatches, and missing prior authorization. Yet there are **zero open-source Python libraries** on PyPI for healthcare claim validation.

---

## Our Solution

A dual-phase validation pipeline that catches errors **before** submission:

```
CMS-1500 Claim
      │
      ▼
┌─────────────────────────────┐
│  PHASE 1: Rule-Based        │   8 validators, deterministic
│  Completeness, NPI, Coding, │   <20ms, zero network calls
│  Demographics, Monetary...  │   catches 60-75% of denials
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  HIPAA De-identification    │   Strips 18 HIPAA identifiers
│  Safe Harbor method         │   before any AI processing
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  PHASE 2: AI-Powered        │   3 validators via LLM
│  Code Plausibility,         │   Claude, GPT-4, Ollama
│  Coverage, Prior Auth       │   catches clinical edge cases
└─────────────┬───────────────┘
              │
              ▼
    PipelineResult (PASS/FAIL)
    with structured findings
```

---

## Built with BMAD Framework

This project was developed end-to-end using the **BMAD (Business Model & Architecture Design) Framework v6.0.0** — an AI-powered multi-agent enterprise development system that orchestrates specialized AI agents through a systematic lifecycle.

### What is BMAD?

BMAD is a **multi-agent AI framework** with 17 specialized agents that guide projects from ideation to production through structured phases. Each agent has a distinct persona, expertise, and communication style, collaborating through a micro-file architecture where every decision is documented as a versioned artifact.

### BMAD Agents Used in This Project

| Agent | Name | Role in This Project |
|-------|------|---------------------|
| 🧙 **BMad Master** | Orchestrator | Workflow orchestration, routing between phases |
| 📊 **Analyst (Mary)** | Business Analyst | Market research, domain analysis, brainstorming facilitation |
| 📋 **PM (John)** | Product Manager | PRD creation, requirement validation, epic/story generation |
| 🏗️ **Architect (Winston)** | Solutions Architect | Architecture decisions, component design, readiness review |
| 💻 **Developer (Amelia)** | Developer | Story implementation, code quality, test coverage |
| 🧪 **QA (Quinn)** | QA Engineer | Test automation, quality assurance |
| 🏃 **Scrum Master (Bob)** | Scrum Master | Sprint planning, story orchestration |
| 🧠 **Brainstorming Coach (Carson)** | Creative Specialist | Ideation sessions, creative techniques |

### Development Lifecycle with BMAD

The entire project followed the BMAD systematic lifecycle — every phase produced documented artifacts that informed the next:

```
╔══════════════════════════════════════════════════════════════════════════╗
║                    BMAD DEVELOPMENT LIFECYCLE                          ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                        ║
║  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐             ║
║  │  1. RESEARCH  │───▶│  2. ANALYSIS  │───▶│  3. PLANNING  │            ║
║  │              │    │              │    │              │             ║
║  │ Brainstorming│    │Product Brief │    │ PRD (49 FRs  │             ║
║  │ Market Study │    │Market Sizing │    │   29 NFRs)   │             ║
║  │ Domain Study │    │User Personas │    │ SMART Analysis│            ║
║  │              │    │Business Model│    │ PRD Validation│            ║
║  └──────────────┘    └──────────────┘    └──────────────┘             ║
║         │                    │                    │                     ║
║         ▼                    ▼                    ▼                     ║
║  2 brainstorming      527-line product     PRD + validation            ║
║  session artifacts    brief document       report + SMART              ║
║                                                                        ║
║  ┌────────────────┐    ┌──────────────────┐                           ║
║  │ 4. SOLUTIONING  │───▶│ 5. IMPLEMENTATION │                          ║
║  │                │    │                  │                           ║
║  │ Architecture   │    │ Sprint Planning  │                           ║
║  │ Epics & Stories│    │ 17 Story Specs   │                           ║
║  │ Readiness Check│    │ Code + Tests     │                           ║
║  │                │    │ Code Review      │                           ║
║  └────────────────┘    └──────────────────┘                           ║
║         │                       │                                      ║
║         ▼                       ▼                                      ║
║  Architecture doc +      17 stories across                             ║
║  3 epics breakdown       3 epics implemented                           ║
║  + readiness report      with 150+ tests                               ║
║                                                                        ║
╚══════════════════════════════════════════════════════════════════════════╝
```

### Phase-by-Phase Breakdown

#### Phase 1 — Research & Brainstorming
> *Agent: Mary (Analyst) + Carson (Brainstorming Coach)*

- Conducted **2 structured brainstorming sessions** using BMAD creative techniques
- Explored library packaging strategy, market positioning, and feature discovery
- Identified the **$19.7B/year** US claim denial rework problem
- Discovered **zero open-source Python alternatives** exist on PyPI

**Artifacts produced:**
- `brainstorming-session-2026-02-17.md`
- `brainstorming-session-2026-02-18.md`

#### Phase 2 — Analysis & Product Definition
> *Agent: Mary (Analyst) + John (PM)*

- Created **527-line product brief** with market validation
- Defined 4 user personas: Priya (developer), Marcus (billing lead), David (CTO), Angela (billing specialist)
- Articulated business model: open-source core + premium tier
- Set success metrics: 10K → 100K → 1M claims/month over 12 months

**Artifacts produced:**
- `product-brief-healthcare-claim-analyzer-2026-02-17.md`
- `product-brief-healthcare-claim-analyzer-2026-02-18.md` (527 lines)

#### Phase 3 — Planning & Requirements
> *Agent: John (PM) + Winston (Architect)*

- Defined **49 Functional Requirements** across 8 categories (Claim Validation, Rule Validators, AI Validation, LLM Support, Pipeline, Data Models, Code Tables, Configuration)
- Defined **29 Non-Functional Requirements** across 6 categories (Performance, Security, Scalability, Reliability, Compatibility, Code Quality)
- Validated PRD against BMAD quality standards
- Performed SMART analysis on all functional requirements
- Generated project context document (136 lines of implementation patterns)

**Artifacts produced:**
- `prd.md` (49 FRs + 29 NFRs)
- `prd-validation-report.md`
- `SMART-FR-Analysis.md`
- `project-context.md` (136 lines)

#### Phase 4 — Solutioning & Architecture
> *Agent: Winston (Architect) + John (PM)*

- Designed **12-component architecture** with thread-safe, stateless design
- Defined cross-cutting concerns: HIPAA safety, lazy loading, error handling, extensibility
- Decomposed into **3 epics with 17 user stories**, each with detailed acceptance criteria
- Performed adversarial readiness review ensuring PRD ↔ Architecture ↔ Epics alignment

**Artifacts produced:**
- `architecture.md` (12+ major components)
- `epics.md` (3 epics, 17 stories)
- `implementation-readiness-report-2026-02-18.md`

#### Phase 5 — Implementation
> *Agent: Bob (Scrum Master) + Amelia (Developer) + Quinn (QA)*

- Sprint planned 17 stories across 3 epics
- Implemented each story with full test coverage and acceptance criteria validation
- **Epic 1 (Foundation):** 5 stories — project scaffolding, data models, config, code tables
- **Epic 2 (Rule Validators):** 8 stories — all 8 validators + pipeline + registry (126+ tests)
- **Epic 3 (AI Validators):** 4 stories — HIPAA de-identification, LLM abstraction, AI validators (28+ tests)

**Artifacts produced:**
- `sprint-status.yaml` (real-time progress tracking)
- 17 individual story specification files with tasks and dev notes
- Production code + comprehensive test suite (150+ tests across 50+ files)

### BMAD Artifacts Summary

| Phase | Artifacts | Count |
|-------|-----------|-------|
| Research | Brainstorming sessions | 2 |
| Analysis | Product briefs | 2 |
| Planning | PRD, validation, SMART analysis, project context | 4 |
| Solutioning | Architecture, epics, readiness report | 3 |
| Implementation | Sprint status + 17 story specs | 18 |
| **Total** | **Documented artifacts** | **29** |

All BMAD artifacts are preserved in [`healthcare-claim-analyzer/_bmad-output/`](healthcare-claim-analyzer/_bmad-output/) for full traceability.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                                 │
│  REST API Clients  │  MCP Server (Claude Code)  │  Django Admin     │
└────────┬────────────────────┬────────────────────────┬──────────────┘
         │                    │                        │
         ▼                    ▼                        ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     API LAYER (Django REST Framework)               │
│  Claims CRUD  │  Validation  │  Submission  │  Eligibility │ Analytics│
└────────┬────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     SERVICE LAYER                                   │
│  ValidationService  │  SubmissionService  │  EligibilityService     │
│  AnalyticsService   │  AIService                                    │
└────────┬────────────────────┬───────────────────────┬───────────────┘
         │                    │                       │
         ▼                    ▼                       ▼
┌──────────────────┐ ┌────────────────┐ ┌─────────────────────────────┐
│ VALIDATION       │ │ EXTERNAL       │ │ ASYNC TASK QUEUE            │
│ PIPELINE         │ │ INTEGRATIONS   │ │ (Celery + Redis)            │
│                  │ │                │ │                             │
│ Phase 1: Rules   │ │ ClaimMD Client │ │ validate_claim_task         │
│  (8 validators)  │ │ LLM Client     │ │ submit_claims_task          │
│ Phase 2: AI      │ │  ├ Anthropic   │ │ check_eligibility_task      │
│  (3 validators)  │ │  ├ OpenAI     │ │ poll_all_batches (5 min)    │
│                  │ │  └ Ollama     │ │ analyze_patterns (daily)    │
│ De-identification│ │ Rate Limiter   │ │                             │
└──────────────────┘ └────────────────┘ └─────────────────────────────┘
         │                    │                       │
         ▼                    ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     DATA LAYER                                      │
│  PostgreSQL │ Fernet Encryption │ Immutable Audit Log (HIPAA)       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
.
├── claim-validator/                     # Reusable Python Validation Library
│   ├── src/claim_validator/
│   │   ├── models/                      # Pydantic data models (ClaimData, Finding, etc.)
│   │   ├── validators/
│   │   │   ├── rule_based/              # 8 deterministic validators
│   │   │   └── ai/                      # 3 AI-powered validators
│   │   ├── llm/                         # Multi-provider LLM abstraction
│   │   ├── deidentifier/               # HIPAA Safe Harbor de-identification
│   │   ├── code_tables/                 # ICD-10, HCPCS, Taxonomy, POS loaders
│   │   └── data/                        # Compressed .json.gz reference data
│   ├── tests/                           # 50+ test files
│   ├── demo_e2e.py                      # End-to-end demo (4 scenarios)
│   └── pyproject.toml
│
├── healthcare-claim-analyzer/           # Django REST API Service
│   ├── claim_analyzer/
│   │   ├── models/                      # Django ORM (Claim, ValidationResult, etc.)
│   │   ├── validators/                  # Extended validation framework
│   │   ├── services/                    # Business logic (Validation, Submission, etc.)
│   │   ├── api/                         # DRF views, serializers, filters
│   │   ├── tasks/                       # Celery async tasks (5 tasks)
│   │   ├── integrations/
│   │   │   ├── claimmd/                 # ClaimMD clearinghouse client
│   │   │   ├── claude/                  # De-identification & prompt templates
│   │   │   └── llm/                     # Multi-provider LLM factory
│   │   └── middleware/                  # Audit logging & PHI filtering
│   ├── config/                          # Django settings (base, dev, test, prod)
│   ├── mcp_server/                      # MCP server (7 tools for Claude Code)
│   ├── tests/                           # Test suite
│   ├── _bmad/                           # BMAD framework (agents, workflows, config)
│   └── _bmad-output/                    # BMAD artifacts (29 documents)
│       ├── brainstorming/               # Research & ideation sessions
│       ├── planning-artifacts/          # PRD, architecture, epics, product brief
│       └── implementation-artifacts/    # Sprint status, 17 story specs
│
└── submission-docs/                     # Evaluation Submission Materials
    ├── Healthcare_Claim_System_Presentation.pptx  # 19-slide PPT
    ├── ARCHITECTURE.md                  # Detailed architecture document
    ├── PROJECT_ABSTRACT.md              # Project summary / abstract
    ├── PROTOTYPE_DEMO_GUIDE.md          # Step-by-step demo walkthrough
    └── generate_ppt.py                  # PPT generation script
```

---

## Key Features

### Validation Engine (11 Validators)

| # | Validator | Type | What It Checks |
|---|-----------|------|---------------|
| 1 | Completeness | Rule | Required CMS-1500 fields, min 1 diagnosis + 1 line |
| 2 | NPI | Rule | 10-digit format + Luhn check-digit algorithm |
| 3 | Subscriber ID | Rule | Format, min length, placeholder detection |
| 4 | Demographics | Rule | DOB, gender, age, patient fields for dependents |
| 5 | Coding | Rule | ICD-10-CM, CPT/HCPCS format, diagnosis pointer integrity |
| 6 | Monetary | Rule | Charges > 0, line total = claim total, patient paid check |
| 7 | Duplicate | Rule | Cross-claim detection (same subscriber + date + payer) |
| 8 | Timely Filing | Rule | Payer-specific deadline enforcement with 30-day warnings |
| 9 | Code Validation AI | AI | Gender/age mismatches, implausible diagnosis-procedure pairs |
| 10 | Coverage Check AI | AI | Non-covered diagnoses, documentation requirements |
| 11 | Prior Auth AI | AI | High-cost imaging, surgical procedures, specialty meds |

### ClaimMD Clearinghouse Integration
- Batch claim submission with rate limiting (100 req/min)
- Automated status polling every 5 minutes via Celery beat
- Real-time insurance eligibility verification
- Rejection code categorization and tracking

### Rejection Analytics Engine
- Rejection summary by category (demographics, coding, eligibility, auth)
- Weekly trend analysis over 90 days
- Validator effectiveness metrics
- AI + manual pattern learning for preventable denial detection

### MCP Server (Claude Code Integration)
7 tools for AI-assisted healthcare billing workflows:
- `validate_claim` — Run full validation pipeline
- `lookup_icd10` / `lookup_npi` — Code and NPI validation
- `analyze_rejection` — Explain rejection codes with corrective actions
- `get_rejection_stats` — Rejection rate statistics
- `list_validators` / `check_eligibility` — Utilities

### Async Processing (Celery + Redis)
- `validate_claim_task` — Async claim validation
- `submit_claims_task` — Batch ClaimMD submission
- `check_eligibility_task` — Async eligibility checks
- `poll_all_batches` — Every 5 min (Celery beat)
- `analyze_rejection_patterns` — Daily at 2:00 AM

---

## Technology Stack

| Category | Technologies |
|----------|-------------|
| **Language** | Python 3.11+ |
| **Backend** | Django 5.2, Django REST Framework 3.16 |
| **Data Validation** | Pydantic 2.x (frozen models, strict validation) |
| **Async Processing** | Celery 5.6, Redis |
| **Database** | PostgreSQL (production), SQLite (development) |
| **AI / LLM** | Anthropic Claude SDK, OpenAI SDK, httpx (OpenAI-compatible) |
| **Security** | Fernet encryption (PHI at rest), HIPAA Safe Harbor de-identification |
| **Integration** | ClaimMD clearinghouse, MCP 1.26 server |
| **Code Tables** | ICD-10-CM, HCPCS/CPT, Taxonomy, POS, Timely Filing (compressed .json.gz) |
| **Testing** | pytest 9.0, pytest-django, factory-boy, 50+ test files |
| **Quality** | mypy (strict mode), ruff, pre-commit hooks |
| **Dev Framework** | BMAD v6.0.0 (17 AI agents, 42 workflows) |

---

## Validation Pipeline

```
ClaimData (CMS-1500)
        │
        ▼
 ┌──────────────────────────────────────────┐
 │        PHASE 1: RULE-BASED               │
 │        (Deterministic, <20ms)            │
 │                                          │
 │  1. CompletenessValidator                │
 │  2. NPIValidator (Luhn check-digit)      │
 │  3. SubscriberIDValidator                │
 │  4. DemographicsValidator                │
 │  5. CodingValidator (ICD-10, CPT/HCPCS) │
 │  6. MonetaryValidator                    │
 │  7. DuplicateValidator                   │
 │  8. TimelyFilingValidator                │
 └──────────────────┬───────────────────────┘
                    │
               Has Errors?
               ┌────┴────┐
               YES       NO
               │         │
          (skip AI?)     ▼
          (config)  ┌─────────────────────┐
               │    │ DE-IDENTIFICATION   │
               │    │ HIPAA Safe Harbor   │
               │    │ Strips 18 identifiers│
               │    └─────────┬───────────┘
               │              │
               │              ▼
               │    ┌─────────────────────┐
               │    │ PHASE 2: AI-POWERED │
               │    │ (LLM Analysis)      │
               │    │                     │
               │    │ 1. CodeValidationAI │
               │    │ 2. CoverageCheckAI  │
               │    │ 3. PriorAuthAI      │
               │    └─────────┬───────────┘
               │              │
               ▼              ▼
         ┌──────────────────────────┐
         │     PipelineResult       │
         │  passed = (errors == 0)  │
         │  findings: [Finding...]  │
         └──────────────────────────┘
```

---

## HIPAA Compliance & Security

| Layer | Implementation | Details |
|-------|---------------|---------|
| **Encryption at Rest** | Fernet (AES-128-CBC) | All PHI fields encrypted in database |
| **De-identification** | HIPAA Safe Harbor | 18 identifiers stripped before LLM calls |
| **Audit Logging** | Immutable AuditLog | save() override prevents modification/deletion |
| **Exception Scrubbing** | PHIFilterMiddleware | SSN/DOB patterns removed from error messages |

**Zero PHI reaches external LLM providers.** All patient data is de-identified before any AI analysis.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/claims/` | List claims with filters |
| `POST` | `/api/v1/claims/` | Create claim with nested lines |
| `GET` | `/api/v1/claims/{id}/` | Get claim detail |
| `PUT` | `/api/v1/claims/{id}/` | Update claim |
| `DELETE` | `/api/v1/claims/{id}/` | Delete claim |
| `POST` | `/api/v1/claims/{id}/validate/` | Validate claim (sync/async) |
| `POST` | `/api/v1/claims/batch-validate/` | Batch validate |
| `GET` | `/api/v1/claims/{id}/validations/` | Validation history |
| `POST` | `/api/v1/claims/{id}/submit/` | Submit to ClaimMD |
| `POST` | `/api/v1/claims/batch-submit/` | Batch submit |
| `POST` | `/api/v1/claims/{id}/eligibility/` | Check eligibility |
| `GET` | `/api/v1/analytics/rejection-summary/` | Rejection stats |
| `GET` | `/api/v1/analytics/rejection-trends/` | Weekly trends |
| `GET` | `/api/v1/analytics/validator-effectiveness/` | Validator metrics |
| `GET` | `/api/v1/analytics/top-rejections/` | Top rejection codes |

---

## Getting Started

### claim-validator (Library)
```bash
cd claim-validator
pip install -e ".[dev]"

# Run end-to-end demo (rule-based only, no API keys needed)
python demo_e2e.py --no-ai

# Run with local AI (Ollama)
ollama pull mistral && ollama serve
python demo_e2e.py --model mistral
```

### healthcare-claim-analyzer (Django API)
```bash
cd healthcare-claim-analyzer
pip install -r requirements.txt
cp .env.example .env          # Fill in required keys
python manage.py migrate
python manage.py runserver     # http://127.0.0.1:8000/api/v1/
```

### Quick Validation (3 lines of Python)
```python
from claim_validator import validate

result = validate({
    "billing_provider_npi": "1234567893",
    "subscriber_id": "XYZ987654",
    "patient_first_name": "Alice",
    "patient_last_name": "Smith",
    "patient_dob": "1975-03-10",
    "patient_gender": "F",
    "payer_id": "BCBS001",
    "diagnosis_codes": [{"code": "J06.9"}],
    "lines": [{
        "procedure_code": "99213",
        "diagnosis_pointers": [1],
        "charge_amount": 150.00,
        "service_date_from": "2026-01-15",
    }],
})

print(result.passed)     # True
print(result.findings)   # []
```

---

## Running Tests

```bash
# claim-validator
cd claim-validator && pytest -v

# healthcare-claim-analyzer
cd healthcare-claim-analyzer && pytest -v

# Specific suites
pytest tests/test_validators/    # Validator tests
pytest tests/test_hipaa/         # HIPAA compliance tests
pytest tests/test_integrations/  # Integration tests
```

---

## Submission Documents

All evaluation materials are in [`/submission-docs`](submission-docs/):

| Document | Description |
|----------|-------------|
| **Healthcare_Claim_System_Presentation.pptx** | 19-slide professional presentation (dark theme, 16:9) |
| **ARCHITECTURE.md** | Detailed system architecture with diagrams |
| **PROJECT_ABSTRACT.md** | Project summary and abstract for evaluation |
| **PROTOTYPE_DEMO_GUIDE.md** | Step-by-step demo walkthrough (4 scenarios) |

---

## Project Metrics

| Metric | Value |
|--------|-------|
| Total Validators | 11 (8 rule-based + 3 AI-powered) |
| REST API Endpoints | 15+ |
| MCP Server Tools | 7 |
| Celery Async Tasks | 5 |
| Test Files | 50+ |
| Django ORM Models | 8 |
| LLM Providers | 5+ (Anthropic, OpenAI, Ollama, vLLM, LocalAI) |
| Code Tables | 5 compressed datasets |
| BMAD Artifacts | 29 documented artifacts |
| BMAD Agents Used | 8 specialized AI agents |
| BMAD Workflows Executed | 15+ across 5 phases |

---

## Design Patterns

- **Abstract Base Classes** — `BaseValidator`, `BaseLLMClient` for extensibility
- **Factory Pattern** — LLM client factory, Validator registry
- **Strategy Pattern** — Swappable validators via dotted path configuration
- **Builder Pattern** — Fluent `ValidationPipeline.builder()` API
- **Service Layer** — Thin views, all business logic in service classes
- **Dependency Injection** — LLM client injected into AI validators
- **Immutable Models** — Frozen Pydantic models for data integrity
- **Double-Check Locking** — Thread-safe singleton code table caching

---

## License

This project is licensed under the MIT License — see the [LICENSE](claim-validator/LICENSE) file for details.
