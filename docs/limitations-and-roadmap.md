# Limitations and roadmap

Confirm current implementation status before presenting any item as a delivered change.

## Constraints to consider
- In-memory chat sessions and process-local event stores limit horizontal scaling.
- A single-worker deployment may be needed while state remains process-local.
- External webhook delivery is not guaranteed.
- Transcript speaker attribution can be uncertain when provider payloads omit speaker labels.
- Model grading may be unavailable or inconsistent and must not block safe reporting.
- Small or synthetic evaluation datasets cannot establish fairness or predictive validity.
- Provider contracts change and require ongoing fixture and contract-test maintenance.

## Improvement roadmap
1. Move conversational state and idempotency to shared durable storage.
2. Make poller ownership safe across replicas using leases or database locking.
3. Scale stateless API workers after state is externalized.
4. Add stronger signed webhook verification and replay protection.
5. Expand labelled evaluation datasets and fairness testing.
6. Improve transcript diarization and surface low-confidence attribution.
7. Track model versions and reproduce grading evaluations.
8. Improve candidate transparency, accessibility, and human-review tooling.

In interviews, explain the trade-off, failure mode, and migration path. Distinguish implemented work from proposals.
