# Reliability and distributed workflow

## Inbound event handling
External providers may retry, duplicate, or fail to deliver webhooks. Use a stable idempotency key and a claim → process → complete/release lifecycle. A duplicate is acknowledged without repeating evaluation, billing, or delivery. Expire abandoned claims after a bounded timeout.

## Polling and fallback
A background worker can discover completed interviews when webhooks are delayed or missing. A secondary provider call-record lookup can be used if the event gateway has no usable result. Poll until terminal outcome or an explicit expiry policy.

## Outbound delivery: outbox
Persist the result in an outbox before attempting delivery. A worker claims due rows with a lease, attempts delivery, marks successes delivered, and schedules failures with exponential backoff. Use a stable idempotency key where supported. This is at-least-once delivery with deduplication support, not exactly-once network delivery.

## Graceful degradation
| Issue | Safe behaviour |
|---|---|
| Matching unavailable | Hold; do not invent a score |
| Question generator unavailable | Use only validated, approved fallback questions |
| Compliance service unavailable | Mark unchecked or require review per policy |
| Interview provider unavailable | Approved alternate channel or clear failure |
| Webhook missing | Poll and reconcile provider call records |
| Grader unavailable | Mark ungraded and route to human review |
| Calendar unavailable | Send approved scheduling link |
| Email unavailable | Configured fallback provider |
| ATS unavailable | Keep result in outbox and retry |

Run low-cost eligibility checks before paid stages.
