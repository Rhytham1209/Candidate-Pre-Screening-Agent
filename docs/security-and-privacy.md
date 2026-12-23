# Security, privacy, and responsible use

## Tenant isolation
Derive tenant identity from authenticated credentials or trusted server-side mapping. Never accept model-generated tenant IDs or routing values. Isolate tenant thresholds, mailboxes, interview projects, and credentials. Test cross-tenant access and cache-key isolation; apply least privilege.

## Candidate data
Resume, job description, transcript, and contact details are sensitive personal data.
- Do not log raw documents, transcripts, base64 payloads, or parsed personal data.
- Mask contact information in logs and reports where appropriate.
- Restrict transcript and recording access.
- Send candidate data to optional model services only for documented, approved purposes.
- Keep credentials out of prompts, model context, source control, and client-visible URLs.
- Use signed, expiring links where required.
- Configure third-party tracing to avoid capturing personal data.

## Webhooks
Authenticate events where provider support permits. Validate provider identity, payload shape, screening association, and replay/idempotency keys. Sign outbound callbacks and protect secrets using managed secret storage.

## Human oversight and fairness
The system is decision support, not an autonomous hiring authority. Ensure candidate transparency and consent, job-related accessible questions, explainable reasons, auditability, human review, and testing for bias and unsupported inference.

This is not legal advice. A real deployment requires qualified privacy, legal, security, and HR review.
