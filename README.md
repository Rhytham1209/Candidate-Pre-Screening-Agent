# Candidate Prescreening Agent

*A sanitized, documentation-first portfolio case study of an AI-assisted candidate screening workflow.*

> **Confidentiality:** This is a generalized portfolio description, not employer source code or an authorized release of internal product documentation. It contains no candidate data, credentials, private endpoints, proprietary prompts, customer configurations, or deployment manifests. Publish only details approved by your employer.

## Overview
The Candidate Prescreening Agent automates repetitive first-round recruitment screening. It accepts a resume and job description, obtains a resume–role match assessment, prepares a structured interview, coordinates an AI voice or web interview, evaluates responses, and returns an explainable report for recruiter review.

**Design principle:** use models for language; use deterministic server-side logic for decisions that must be controlled and auditable.

## Workflow
1. Receive and validate a resume and job description.
2. Resolve authenticated tenant configuration.
3. Obtain parsed resume/job information and a match assessment.
4. Apply a configurable match threshold before downstream interview costs.
5. Generate role-specific questions and answer rubrics.
6. Check candidate-facing questions for compliance.
7. Dispatch an interview through an approved voice or web channel.
8. Process completion events, call status, transcript, and question coverage.
9. Evaluate answers and produce a score and explainable recommendation.
10. Deliver a report to the recruiter or connected ATS; optionally support next-stage scheduling.

## Architecture
```mermaid
flowchart TD
 A[Recruiter / ATS / intake] --> B[FastAPI service]
 B --> C[Validation and tenant config]
 C --> D[Resume-job matching]
 D --> E{Match gate}
 E -- Hold --> X[Status and reason]
 E -- Eligible --> F[Question generation]
 F --> G[Compliance review]
 G --> H[AI voice / web interview]
 H --> I[Completion event and polling]
 I --> J[Transcript and outcome]
 J --> K[Evaluation and recommendation]
 K --> L[Human review / report / ATS]
```

## Engineering highlights
- Python, FastAPI, typed request validation, and LLM agent orchestration.
- Server-owned run context for authoritative IDs, tenant settings, and workflow state.
- Separate resume–job match score and interview performance score.
- Configurable match gate to avoid unnecessary downstream work.
- Grounded question generation and compliance checks.
- Deterministic resume-fact validation plus advisory LLM rubric grading.
- Explainable recommendations and human-review escalation.
- Idempotent event processing, background polling, retryable delivery, and fallbacks.
- PII masking, tenant-aware configuration, structured logs, and automated testing.

## Responsible-use boundary
This system should support recruiters, not autonomously make employment decisions. Scores and model findings are inputs to a controlled workflow. A real deployment requires legal, privacy, security, accessibility, and bias evaluation.

## Repository map
- `docs/architecture.md` — components and system boundaries
- `docs/workflow.md` — end-to-end lifecycle
- `docs/evaluation-and-scoring.md` — score and recommendation logic
- `docs/reliability.md` — event handling, idempotency, retries, outbox
- `docs/security-and-privacy.md` — tenant isolation and candidate data
- `docs/testing-and-observability.md` — testing and operational metrics
- `docs/limitations-and-roadmap.md` — constraints and improvements
- `docs/portfolio-contribution.md` — accurate portfolio wording
- `diagrams/` — editable Mermaid diagrams
- `examples/` — fictional JSON examples

## Suggested portfolio summary
> Contributed to an AI-powered candidate prescreening workflow built with Python and FastAPI, integrating LLM-based interview orchestration with resume–job matching, structured question generation, compliance checks, AI interview processing, and explainable candidate evaluation.

Edit this statement to reflect only your own work. This repository is documentation and illustrative examples, not a runnable clone or production API specification.

## License
No license is included intentionally. Add one only after deciding what rights you want to grant over your independently authored documentation and examples.
