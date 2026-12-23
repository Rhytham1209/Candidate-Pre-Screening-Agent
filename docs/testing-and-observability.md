# Testing and observability

## Testing layers
- Unit tests for status resolution, transcript parsing, evaluation, score calculation, and booking eligibility.
- API tests for validation, authentication, response contracts, and errors.
- Integration tests for matching, question generation, compliance, interview provider, database, email, and ATS adapters.
- Workflow tests for full lifecycle, retries, and partial-failure recovery.
- Idempotency tests for duplicates, concurrent claims, abandoned claims, and repeated delivery.
- Privacy tests for PII masking, log scrubbing, tenant isolation, and retention.
- Contract tests using sanitized provider payload fixtures.

External paid APIs should be mocked or disabled by default. Never use real candidate records in fixtures.

## Useful metrics
| Area | Metrics |
|---|---|
| Intake | Volume, validation failures, tenant auth failures |
| Matching | Latency, unavailable rate, gate outcomes |
| Interview prep | Generation latency, compliance status |
| Interview | Dispatch success, completion rate, no-answer/reschedule rate |
| Transcript | Question coverage, confidence, missing transcript rate |
| Evaluation | Score distribution, manual-review rate, ungraded answers |
| Delivery | Outbox backlog, retries, ATS/email success |
| Reliability | Errors, timeouts, duplicate events, poller recovery |
| Performance | Per-stage and end-to-end p50/p95/p99 |

Use a non-sensitive screening reference for correlation. Log stage timings and decision reasons without candidate document or transcript content.

## CI/CD
A typical pipeline runs formatting, linting, unit/integration tests, coverage, static/security analysis, container build, and authorized deployment. Quality gates should pass before publishing a deployable artifact.
