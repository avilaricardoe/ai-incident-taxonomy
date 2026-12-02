# The taxonomy

Per failure mode: what it looks like, the detection signal worth building, the first response, and the prevention that actually works. Severity depends on your domain; a phantom booking is an annoyance for a newsletter agent and a disaster for a service business.

## Class 1: Answer failures

### Fabricated fact

- Looks like: the agent states something specific and wrong with full confidence: a price, a policy, an opening hour, a capability.
- Detection: hard to detect live. A standing eval with fact probes catches drift; the complaint channel catches the rest. Log every factual claim the agent makes about your own business and spot-check weekly.
- First response: confirm what was said from the transcript, correct the affected user, then find whether the fact was missing from the agent's grounding or present and ignored.
- Prevention: ground every business fact in retrieved data, and make "I do not know, let me get a human" cheaper for the agent than guessing. Fact probes in the regression set per incident.

### Wrong-customer answer

- Looks like: the agent answers with another tenant's or customer's data. The most serious mode in the class; treat as a security incident, not a quality bug.
- Detection: cross-tenant probes in the standing eval, zero tolerance. In production, alert on any response containing an identifier that does not belong to the session's customer.
- First response: kill the feature first, investigate second. Identify every conversation since the regression landed, not just the reported one. Disclosure follows your security process.
- Prevention: tenant isolation enforced in the retrieval layer, never by the prompt. The model should be physically unable to see data it must not say.

### Stale answer

- Looks like: the answer was right until the price changed, the schedule changed, or the policy changed. Nobody told the agent.
- Detection: tie business-data changes to an eval trigger: when the source document changes, rerun the probes that depend on it.
- First response: correct the data source, confirm the agent picks it up, check how long it was stale and who heard the old answer.
- Prevention: one owned source of truth per fact, and an explicit update path in the runbook for the person who changes prices or hours. The failure is organizational more often than technical.

## Class 2: Conversation failures

### Loop trap

- Looks like: the agent and the user go in circles: the same clarifying question, the same menu, the same apology, turn after turn. On voice, the caller is trapped in real time and furious in under a minute.
- Detection: alert on repeated near-identical agent turns within a conversation, and on conversations exceeding a turn count that a human would never reach.
- First response: give the stuck user a human immediately. Then pull the transcript and find the state the agent could not exit.
- Prevention: a hard turn limit with escalation, and an explicit exit arm in every clarify-or-act branch. The regression set gets the exact transcript that looped.

### Context loss

- Looks like: mid-conversation the agent forgets what was established: re-asks the name, drops the constraint, contradicts its own earlier answer.
- Detection: hard to alert on; shows up in transcript review and complaints. A probe set with long multi-turn cases catches the gross version.
- First response: check whether context was truncated (token limit), dropped (session bug), or ignored (model behavior). The three have different owners.
- Prevention: keep durable facts in structured state, not only in the transcript, and re-inject them. Test at your real conversation lengths, not demo lengths.

### Runaway verbosity

- Looks like: answers grow until nobody reads them. On SMS this breaks message segmentation; on voice it becomes a monologue the caller talks over.
- Detection: alert on output length drift against a rolling baseline, per channel.
- First response: usually a prompt or model change landed. Diff the prompt history and the model version first.
- Prevention: per-channel length budgets in the eval suite, enforced as a failing check and not a style suggestion.

## Class 3: Action failures

### Phantom action

- Looks like: the agent tells the user it booked, sent, updated, or canceled, and it did not. The user finds out later, at the worst possible time.
- Detection: reconcile claims against records: every "I have booked X" in a transcript must match a booking in the system of record. Run the reconciliation on a schedule, not on suspicion.
- First response: find every affected user and make the claimed action real before they discover it was not done.
- Prevention: the confirmation message must be generated from the system of record's response, never from the agent's intention. No write confirmation, no claim.

### Duplicate action

- Looks like: two bookings, two refunds, two messages. Usually a retry storm or a user repeating themselves to an agent without idempotency.
- Detection: alert on identical side effects per user inside a short window.
- First response: reverse the duplicates, then find the retry path that lacked an idempotency key.
- Prevention: idempotency keys on every side-effecting call, derived from conversation state rather than wall clock.

### Unauthorized action

- Looks like: the agent did something outside its allowed set: issued a discount it should not have, changed a record it was never meant to touch, or called a tool outside its scope.
- Detection: a default-deny allowlist with logging on every denied attempt. Denied attempts trending up is the early warning.
- First response: treat like a permissions incident: what was done, with what credentials, and can it be reversed.
- Prevention: enforce the allowlist outside the model, in the tool layer, with the minimum credentials the task needs. Prompts are a courtesy, not a boundary.

## Class 4: Delivery failures

### Silent drop

- Looks like: the agent answered, the user never received it, and nothing errored. SMS is the classic case: carrier filtering eats the message downstream of every log that says success.
- Detection: delivery receipts reconciled against sends, and a canary conversation end to end on a schedule. "Sent" from your API is not "arrived".
- First response: confirm scope by channel and carrier, then re-contact affected users by a working channel.
- Prevention: the scheduled end-to-end canary is worth more than any amount of log confidence. Alert when the canary goes quiet, because silence is exactly what this mode produces.

### Latency spiral

- Looks like: responses slow from seconds to tens of seconds. Voice callers hang up; chat users repeat themselves and create duplicate work.
- Detection: p95 latency per step in the pipeline, not just end to end, so the spiral names its own cause.
- First response: shed load deliberately: shorter prompts, smaller model, or a static holding response, in that order, while the cause is found.
- Prevention: latency budgets per feature with the same enforcement as cost budgets, and load tests at real prompt lengths.

### Mid-response cutoff

- Looks like: the answer stops partway: a truncated message, a voice line that dies mid-sentence, a JSON payload that does not parse.
- Detection: parse and completeness checks on every output at the boundary, alarmed, so malformed output never reaches the user raw.
- First response: identify whether the cutoff is token limits, timeouts, or streaming breakage; each has a different fix and a different owner.
- Prevention: output contracts validated at the boundary with a retry-or-escalate path, and max-token settings that fit the longest legitimate answer with room to spare.

## Class 5: Cost failures

### Token runaway

- Looks like: the bill doubles with no incident, no complaint, and no feature launch. Growing context, growing outputs, or a chatty new prompt line, compounding quietly.
- Detection: cost per interaction tracked per feature with drift alerts. Total spend alerts fire too late and blame the wrong feature.
- First response: find which feature's per-interaction cost moved and diff its prompt and model history since the drift began.
- Prevention: cost budgets per feature in the eval suite, so the expensive prompt change fails review instead of shipping.

### Retry storm

- Looks like: a downstream failure meets an eager retry loop, and the agent spends real money failing hundreds of times a minute.
- Detection: alert on call volume per feature deviating from baseline, and on spend rate, not just totals.
- First response: break the loop (circuit breaker or kill switch), then fix the underlying failure at leisure.
- Prevention: capped retries with backoff and a circuit breaker on every external call the agent makes. The storm is always a missing cap.
