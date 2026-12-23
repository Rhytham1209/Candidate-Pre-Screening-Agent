# End-to-end workflow

## 1. Intake
Receive resume and job description through an authorized channel. Validate required inputs, decode supported formats, identify tenant from trusted authentication context, and load configuration. Missing or unreadable documents stop processing.

## 2. Matching and screening identity
A matching component extracts structured resume/job information and returns a match assessment and skill-gap information. The server creates a unique screening reference and stores authoritative data in workflow context. The model must not invent or override the score or reference.

## 3. Match gate
A configurable threshold determines whether processing proceeds. Missing, invalid, or unavailable match results should produce a hold state rather than an invented score. Candidates below threshold should not trigger avoidable downstream generation or interview costs.

## 4. Question generation and compliance
Assemble questions from available resume facts, job requirements, skill gaps, and tenant configuration. Rubrics may include strong, moderate, and weak answer examples. Do not invent candidate facts. Ask optional salary, notice-period, or location questions only when configured. Respect interview time/question budgets. Check candidate-facing questions against applicable policy and retain audit information about rejected or unchecked questions.

## 5. Interview dispatch
Validate contact details and send the approved question set to the selected interview provider. Resolve tenant-specific routing server-side. If the primary channel is unavailable, use only an approved fallback and report the actual dispatch status.

## 6. Completion and transcript
A completed interview may arrive through a webhook or background poller. Deduplicate events, locate the screening, load the exact question set, reconstruct transcript, measure question coverage, and resolve call outcome. Record transcript uncertainty. Non-evaluable calls should not receive misleading scores.

## 7. Evaluation and delivery
Evaluate each question with its relevant validation method. Calculate the interview score, recommendation, review reasons, and optional booking eligibility. Persist the result before delivery, then send a recruiter report and post the result to connected systems with retry support.
