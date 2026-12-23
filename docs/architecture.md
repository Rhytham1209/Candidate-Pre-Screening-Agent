# Architecture

## Main components
1. **API layer:** receives recruiter, ATS, email, or UI requests; validates payloads and authenticates the tenant.
2. **Configuration resolver:** loads approved tenant settings, thresholds, interview preferences, and delivery options.
3. **Agent orchestration:** guides recruiter interaction and invokes narrowly scoped backend tools.
4. **Matching adapter:** obtains structured resume/job information and a match assessment from an authorized matching service.
5. **Dispatch engine:** enforces the match gate, creates an authoritative screening reference, and starts the selected channel.
6. **Question/compliance layer:** generates role-relevant questions and rubrics, then checks questions before candidate use.
7. **Post-interview processor:** processes completion events, transcript, coverage, consent, and call outcome.
8. **Evaluation engine:** combines deterministic checks with advisory semantic grading.
9. **Delivery layer:** sends recruiter reports and connected-system results with retry support.

## Architecture diagram
```mermaid
flowchart TB
 subgraph Entry
 A[Recruiter chat]
 B[ATS / batch]
 C[Email / UI]
 end
 subgraph Service
 D[FastAPI and validation] --> E[Tenant configuration]
 E --> F[Agent and tool orchestration]
 F --> G[Matching and match gate]
 G --> H[Question generation and compliance]
 H --> I[Interview dispatch]
 I --> J[Post-call processing]
 J --> K[Evaluation]
 K --> L[Report and delivery]
 end
 A --> D
 B --> D
 C --> D
 M[(Relational database)] <--> Service
 N[External AI and interview providers] <--> Service
 L --> O[Recruiter / ATS]
```

## Authoritative state
Model output must not be the source of truth for tenant identity, screening IDs, billing, routing, call status, or final score calculation. Trusted server-side code establishes or validates these values.

## Separate scores
- **Resume–job match score:** alignment between submitted resume information and job requirements.
- **Interview score:** performance on questions actually asked and answered.
They measure different things and should not be silently blended.
