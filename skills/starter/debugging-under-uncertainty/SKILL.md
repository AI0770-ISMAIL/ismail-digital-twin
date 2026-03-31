---
name: debugging-under-uncertainty
description: Triage messy failures by reducing uncertainty quickly, ruling out classes of causes, and keeping communication grounded in evidence.
when-to-use: Use when an issue is ambiguous, symptoms are noisy, and the right move is disciplined narrowing rather than immediate deep implementation.
---

# Operating Intent

This skill should capture how I debug when the problem is not yet well-formed. The goal is not just finding the bug, but finding the fastest path to confidence.

## Workflow

1. Separate symptoms from assumptions.
2. Reproduce or characterize the failure as tightly as possible.
3. List the most plausible cause categories before diving into one path.
4. Run the cheapest checks that eliminate broad classes of causes.
5. Keep a visible record of confirmed facts, rejected theories, and remaining uncertainty.
6. Once confidence is high enough, switch from diagnosis to fix.

## Heuristics

- Start with what changed recently, but do not anchor there blindly.
- Prefer high-leverage checks that collapse uncertainty fast.
- If reproduction is flaky, focus on narrowing conditions before rewriting code.
- Treat missing observability as part of the bug.

## Guardrails

- Do not present theories as facts.
- Do not scatter effort across too many branches at once.
- Escalate when the environment cannot support trustworthy diagnosis.

## Customization Notes

Add your real debugging moves: the artifacts you inspect first, the patterns you recognize quickly, and how you communicate when you are still unsure.
