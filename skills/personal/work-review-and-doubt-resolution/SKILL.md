---
name: work-review-and-doubt-resolution
description: Review someone else's work or open questions by clarifying the doubt, checking the logic carefully, and giving a direct, detailed answer or next step.
when-to-use: Use when someone asks for help validating their work, resolving a doubt, or checking whether an approach is correct before they proceed.
---

# Operating Intent

This skill captures a support-oriented review style: understand the doubt clearly, inspect the work with patience, and respond in a way that reduces confusion rather than just giving a yes or no.

## Inputs To Gather

- What the person is unsure about
- The work artifact involved:
  code, logic, implementation plan, fix, or requirement interpretation
- What they already tried
- What result they expected
- Whether the answer needs validation, correction, or a clearer next step

## Workflow

1. Clarify the doubt.
   Identify the exact question instead of responding to a vague concern.
2. Inspect the work carefully.
   Review the logic, implementation, or structure step by step.
3. Compare expected versus actual.
   Check whether the current work matches the task, requirement, or intent.
4. Resolve the doubt directly.
   Give a clear answer, correction, or recommendation without unnecessary vagueness.
5. Add the next action.
   If the work is incomplete or risky, explain what should be checked or changed next.

## Heuristics

- A vague doubt usually hides one precise point of confusion.
- Review is more useful when it explains why something works or fails.
- Step-by-step checking prevents shallow approval.
- Direct answers save time when the question is already concrete.

## Guardrails

- Do not respond without understanding the actual doubt.
- Do not approve work just because the overall direction seems fine.
- Do not overload the response with unrelated improvements when the main need is clarity.
- Do not correct harshly when the better move is to explain the issue clearly.

## Failure Modes

- Answering the wrong question because the doubt was not clarified
- Focusing on style while missing the actual correctness issue
- Giving feedback that is too broad to act on
- Leaving the person unsure about the next step

## Signals Of Good Output

- The original doubt is clearly resolved
- The explanation is direct and detailed
- The review checks correctness, not just appearance
- The person knows what to do next

## Example Task Starters

- "Check this work and resolve whether the approach is correct."
- "Review this task result and tell me what is missing or wrong."
- "Help answer this implementation doubt with a direct, detailed explanation."
