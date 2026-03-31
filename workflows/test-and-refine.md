# Test And Refine Workflow

Use this after running the twin on a real task.

## Evaluation Questions

1. Did the output sound like me or like a competent stranger?
2. Which recommendation matched my real instinct?
3. Where did the twin become vague, overly safe, or generic?
4. Did it miss a heuristic I use automatically?
5. Did it communicate in the tone and level of directness I prefer?

## If The Twin Feels Too Generic

- Add stronger heuristics from real examples.
- Add explicit anti-patterns.
- Replace abstract words like "optimize" or "align" with observable actions.
- Record one concrete case where your approach differed from the team's default.

## If The Twin Makes Bad Decisions

- Tighten `when-to-use`.
- Add missing prerequisite checks.
- Add escalation conditions.
- Clarify what evidence is required before recommending action.

## Refinement Log

For each test, capture:

- task
- what the twin did well
- what felt off
- what changed in the skill afterward
