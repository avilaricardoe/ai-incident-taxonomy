# AI Incident Taxonomy

Named failure modes for production AI agents. Each comes with a detection signal, a first response, and a prevention.

When a deterministic system breaks, the stack trace names the failure. When an AI agent breaks, the first twenty minutes of the incident are usually spent describing what is even happening. Naming the failure modes fixes that: "this is a loop trap" starts the right runbook immediately, the same way "this is a memory leak" does.

I put this together running voice and SMS agents in production for small businesses, where the agent answers the phone when the owner cannot. The taxonomy is generic: the failure modes repeat across chat, voice, and workflow agents because they come from the shape of the technology, not the domain.

## The five classes

- **Answer failures.** The agent responded, and the content was wrong: a fabricated fact, another customer's data, or an answer that was true last month.
- **Conversation failures.** Each message was fine and the conversation was broken: loop traps, context loss, runaway length.
- **Action failures.** The agent touched the real world incorrectly: claimed an action it never performed, performed one twice, or performed one it was never allowed to take.
- **Delivery failures.** The pipeline failed around a working agent: messages silently dropped, latency spirals, responses cut off mid-sentence.
- **Cost failures.** Nothing visibly broke and the bill did: token runaways and retry storms.

The full taxonomy with detection signals, first response, and prevention per mode: [taxonomy.md](taxonomy.md). A blank runbook to adapt: [runbook-template.md](runbook-template.md).

## How to use it

Adopt the names. Put the detection signals into your monitoring. Write the first-response runbook per mode you are exposed to, before the incident. During the postmortem, tag the incident with its mode and add the triggering input to your regression set.

## Related

- [ai-release-readiness-framework](https://github.com/avilaricardoe/ai-release-readiness-framework): the release gates that catch most of these before production.

Maintained by Ricardo Avila. I work as an AI delivery lead and senior TPM in Austin, TX; more at [512ai.co](https://512ai.co).
