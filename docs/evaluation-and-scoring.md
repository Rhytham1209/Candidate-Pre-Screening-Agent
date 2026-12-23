# Evaluation and scoring

## Two distinct measures
**Resume–job match:** supplied by the configured matching component; used for a configurable dispatch gate.

**Interview score:** calculated from eligible question-level results. Retain question, answer status, validation method, score, evidence, and flags.

## Evaluation methods
| Type | Approach |
|---|---|
| Resume fact validation | Deterministic comparison with parsed resume facts, tolerant of transcription variation |
| Skill rubric grading | LLM provides structured, advisory grade against a predefined rubric |
| Information capture | Record response without scoring, e.g. salary expectation or notice period |

An LLM grade is advisory input and must not independently trigger a hiring decision.

## Score calculation
A score may be the rounded average of eligible scored answers. Track skipped questions separately and exclude them according to defined policy. Require a minimum number of scored answers and a valid interview outcome. Do not score non-evaluable calls or cases with insufficient evidence.

## Recommendation outcomes
- **Advance:** meets configured evaluation conditions.
- **Hold:** awaiting retry, evidence, or threshold decision.
- **Reject:** a configured, reviewable outcome indicates the process will not proceed.
- **Manual Review:** evidence is incomplete, conflicting, low-confidence, or requires a person.

Include reasons and supporting evidence. Human reviewers remain responsible for employment decisions.

## Guard against false precision
Keep scores separate; show question coverage; preserve transcript confidence and status source; do not let optional communication-style profiles gate a decision; audit thresholds and rubrics for job relevance and disparate impact.
