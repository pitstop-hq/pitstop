# When Retry-After Gets Lost

## A Case Study in AI Execution Semantic Degradation

### Summary

Genkit exposed a subtle but important execution reliability problem: provider rate-limit failures were correctly classified as retryable, but provider `Retry-After` timing semantics were not preserved across the framework error-propagation boundary before reaching retry scheduling logic.

The result was a partially correct retry system:

```text
retryability survived
+
retry timing semantics degraded
=
retries could execute inside provider cooldown windows
```

The issue was resolved by explicitly propagating Retry-After metadata through `responseMetadata.retryAfterMs` and flooring retry delays against provider-declared cooldown timing.

This case is important because it reveals a broader operational invariant:

```text
Retryability classification and retry timing semantics must propagate together.
```

A runtime can correctly know that a request is retryable and still make the wrong operational decision if it loses when the retry should happen.

---

## The Small Failure That Matters

Rate limiting is not just an error condition.

It is a coordination signal.

When a provider returns a rate-limit response with `Retry-After`, the provider is not merely saying:

```text
try again later
```

It is saying:

```text
do not retry before this recovery window
```

That timing signal is part of the operational meaning of the response.

If a framework preserves retryability but drops Retry-After timing, the system remains partially functional while losing semantic integrity.

That is the failure pattern this Genkit case exposed.

---

## The Genkit Case

Repository:

```text
genkit-ai/genkit
```

Primary issue:

```text
#5270
retry middleware — RESOURCE_EXHAUSTED retries use exponential backoff without consulting Retry-After header
```

Fix PR:

```text
#5343
feat(js): honor Retry-After header & never retry AbortError/ToolInterruptError
```

The issue was not that Genkit lacked retry behavior.

The issue was that retry behavior did not fully preserve provider cooldown semantics across the runtime boundary.

Before the fix, the propagation path looked like this:

```text
provider emits Retry-After cooldown semantics
→ provider SDK receives cooldown metadata
→ provider adapter maps failure into GenkitError
→ GenkitError boundary omits retry timing semantics
→ retry middleware receives retryable classification without cooldown timing
→ retry middleware executes local exponential backoff
→ retries may occur inside provider cooldown windows
```

After the fix:

```text
provider emits Retry-After cooldown semantics
→ provider adapter extracts Retry-After
→ responseMetadata.retryAfterMs attached to GenkitError
→ retry middleware reads propagated cooldown metadata
→ retry delay is floored against provider-declared cooldown
→ retries remain outside cooldown window
```

The important change was not simply “better retry logic.”

The important change was semantic transport.

Retry timing meaning now survived the framework boundary.

---

## Why Retryable Is Not Enough

“Retryable” answers one question:

```text
Can this operation be attempted again?
```

`Retry-After` answers a different question:

```text
When is it safe to attempt again?
```

Those questions are related, but they are not interchangeable.

A runtime that preserves the first and loses the second can create operationally incorrect behavior while appearing logically correct.

That is why this class of failure is easy to miss.

The system has retries.

The error is classified.

The workflow continues.

But the recovery behavior no longer respects provider intent.

---

## Operational Consequences

The consequence is not necessarily an immediate outage.

The concern is degradation of execution correctness under provider pressure.

Potential operational consequence surfaces include:

* retry amplification
* degraded cooldown coordination
* workflow instability under throttling
* quota burn
* avoidable latency
* operational debugging overhead

The pattern matters most in:

* high-concurrency systems
* orchestration-heavy runtimes
* multi-provider AI systems
* systems with layered retry ownership
* agent workflows where failed recovery can compound

---

## Ownership Translation

The same propagation failure creates different concerns for different owners.

For SRE teams, the concern is recovery behavior:

```text
Are retries respecting provider cooldown intent?
```

For AI platform teams, the concern is semantic preservation:

```text
Which provider execution semantics survive framework abstraction?
```

For backend platform teams, the concern is boundary integrity:

```text
Where did execution metadata stop propagating?
```

For technical leadership, the concern is architecture risk:

```text
What other runtime semantics may be silently degrading across abstraction boundaries?
```

The underlying event is the same.

The absorbed consequence differs by ownership boundary.

---

## What Genkit Changed

The merged implementation introduced:

* explicit `responseMetadata.retryAfterMs`
* Retry-After propagation across provider adapters
* retry-delay flooring within middleware scheduling
* normalization across Anthropic, OpenAI, and Gemini integrations

This moved the affected execution path from a mixed propagation state toward a reference implementation for Retry-After semantic transport across orchestration boundaries.

That is why this case is useful beyond Genkit.

It shows what the correction pattern looks like.

---

## The Operational Invariant

This case supports a simple invariant:

```text
Retryability classification and retry timing semantics must propagate together.
```

If retryability crosses a boundary but retry timing does not, the system may keep functioning while violating recovery intent.

This is a semantic degradation failure, not merely a retry-policy bug.

---

## Why This Matters Beyond Genkit

Modern AI systems are increasingly built from layered abstractions:

```text
provider SDK
→ framework adapter
→ orchestration runtime
→ retry middleware
→ agent workflow
```

Each boundary can preserve, transform, or lose operational meaning.

The Genkit case shows that execution reliability depends not only on whether a runtime handles errors, but whether it preserves the semantics required to make the right operational decision.

The broader lesson:

```text
AI runtime reliability requires semantic transport integrity, not merely error handling.
```

---

This is the first in a series of operational propagation findings from the Pitstop corpus: a growing collection of confirmed AI/API execution failures and the propagation paths they expose across real-world systems.

The corpus is public here: [Pitstop corpus](https://github.com/pitstop-hq/pitstop/tree/main/corpus)

---

## Evidence Boundary

Confirmed:

* Genkit had retry middleware behavior for retryable statuses.
* The issue concerned `RESOURCE_EXHAUSTED` retry behavior without consulting Retry-After timing.
* Provider Retry-After semantics needed to be plumbed through the Genkit error boundary.
* The merged fix introduced `responseMetadata.retryAfterMs`.
* Retry scheduling now floors delays against Retry-After values.
* Retry-After handling was normalized across multiple provider integrations.

Inferred:

* Lost Retry-After timing may contribute to retry amplification during provider cooldown windows.
* The pattern may create avoidable quota burn, latency, and workflow instability under throttling.
* Similar semantic degradation may exist across other AI runtime boundaries.

Not claimed:

* No specific production outage is claimed.
* No exact financial loss is claimed.
* No universal failure across all Genkit execution paths is claimed.
* No malicious or negligent intent is claimed.
* No claim is made that all downstream retry amplification originated exclusively from this propagation path.

---

## References

Primary issue:

## References

- Primary issue: [genkit-ai/genkit#5270](https://github.com/genkit-ai/genkit/issues/5270)
- Merged fix: [genkit-ai/genkit#5343](https://github.com/genkit-ai/genkit/pull/5343)
- Pitstop receipt: [PT-2026-05-20-github-genkit-ai-genkit-5270-hidden](https://github.com/SirBrenton/pitstop-truth/blob/main/receipts/2026/05/PT-2026-05-20-github-genkit-ai-genkit-5270-hidden/receipt.json)
- Supporting corpus PR: [SirBrenton/pitstop-truth#128](https://github.com/SirBrenton/pitstop-truth/pull/128)

---

## Closing Note

This report is not a sales artifact.

It is a public example of operational propagation intelligence: tracing how execution meaning moves, degrades, or is preserved across AI system boundaries.

If you are building AI runtimes, agent systems, or provider abstractions and have seen similar semantic degradation patterns, I would be interested in comparing notes.
