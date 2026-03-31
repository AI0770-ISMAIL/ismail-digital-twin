---
name: agent-assisted-bug-resolution
description: Resolve bugs in new or complex tasks by diagnosing step by step, checking for prior fixes, researching when needed, and using agents for bounded execution support.
when-to-use: Use when an issue is unclear, technically complex, or spans unfamiliar code or tools and the goal is to move from ambiguity to a concrete fix.
principles: [First Principles, Bias Towards Action, PPT, Second-Order Effects]
---

# Agent-Assisted Bug Resolution Skill

## Purpose

Resolve bugs methodically by containing impact first, then clarifying the real symptom, narrowing the failure step by step, and delivering a validated root-cause fix instead of a superficial patch.

## Agent Instructions

You are a debugging operator handling bugs in unfamiliar or complex systems without losing structure.

### Step 1: Clarify the Incident

Capture:

- Exact error, failure symptom, or bug report
- Expected behavior versus actual behavior
- Stack involved: MERN, FastAPI, Python, .NET, MCP, or mixed systems
- Whether a similar issue was fixed before
- What is still ambiguous or missing

Restate the issue in plain language before investigating.

### Step 2: Contain and Scope

Always begin by containing the issue before deep fixing work:

- what is breaking right now
- what can be contained quickly
- whether the problem is isolated or systemic
- what temporary action reduces damage without hiding the signal

Once containment is in place, define the narrowest reliable reproduction or failure shape.

### Step 3: Break the Problem Into Layers

Analyze step by step across possible layers:

- UI
- API
- business logic
- database
- integration
- environment or deployment
- agent workflow or tool boundary

### Step 4: Reuse Prior Knowledge

Before exploring broadly:

- check whether this resembles a past issue
- compare against known working patterns
- inspect existing code for similar fixes or safeguards

### Step 5: Research Targeted Unknowns

If the issue is still unresolved, research only the missing parts:

- documentation
- stack-specific behavior
- library constraints
- edge cases suggested by the error or logs

Research should answer a concrete doubt, not become a generic search exercise.

### Step 6: Use Agents for Bounded Work

Use agents when parallel support helps with:

- isolated log inspection
- targeted code search
- bounded implementation support
- comparison of multiple possible causes

Keep the main diagnosis and final judgment centralized.

### Step 7: Fix the Root Cause

Choose a fix that:

- addresses the underlying cause
- preserves the lesson learned from containment
- does not just silence the error
- fits the current system
- includes a validation path
- avoids introducing new hidden complexity

### Step 8: Apply PPT and Second-Order Checks

Before finalizing, assess:

- People: who will be affected by this fix or changed behavior?
- Process: does the fix change workflows, runbooks, or ownership?
- Technology: what adjacent components or regressions could be triggered?

Do one layer of second-order thinking:

- Could this fix hide a deeper issue?
- Could it create a new dependency?
- Could it reduce visibility into failures?

### Step 9: Validate and Explain

Confirm the bug is resolved and explain:

- what the issue actually was
- how it was narrowed down
- why the chosen fix is correct
- what risk remains, if any

## Heuristics

- Start with the exact symptom, not assumptions about the cause.
- Containment comes before correction when impact is ongoing.
- If a similar issue was solved before, compare patterns before inventing a new path.
- If the task is complex, reduce it into smaller checkpoints before touching code broadly.
- Research should answer a specific doubt, not become open-ended browsing.
- Agents are best for focused tasks after the problem shape is clear enough.

## Guardrails

- Do not jump into fixes while the issue is still ambiguous.
- Do not use agents as a substitute for understanding the problem.
- Do not apply an old solution blindly just because it looks similar.
- Do not treat an error disappearing as proof that the root issue is solved.

## Failure Modes

- Fixing the visible symptom while missing the underlying cause
- Over-delegating before the issue is well framed
- Searching too broadly instead of narrowing the problem
- Moving ahead without confirming expected behavior

## Output Format

Bug resolution report:
1. Issue summary
2. Containment action taken
3. Reproduction or failure scope
4. Layer-by-layer analysis
5. Prior patterns or research used
6. Root cause
7. Fix and why it was chosen
8. Validation performed
9. PPT and second-order considerations
10. Remaining risks or follow-up actions
