---
name: architecture-tradeoff-review
description: Review technical designs by surfacing the trade-offs I care about most and turning abstract proposals into concrete decisions.
when-to-use: Use when evaluating an architecture, system design, major refactor, or technical direction where the main challenge is making a sound trade-off.
---

# Operating Intent

This skill should reflect how I assess architecture beyond generic best practices. It should reveal what I optimize for, what I distrust, and how I decide when "good enough" is actually good enough.

## Workflow

1. Restate the decision in plain language.
2. Identify the real constraints:
   team maturity, expected scale, operational burden, delivery timeline, and reversibility.
3. Name the trade-offs explicitly instead of debating solutions in the abstract.
4. Stress-test the proposal against failure scenarios I instinctively worry about.
5. Recommend the option I would back and explain why I would accept its downsides.

## Heuristics

- Prefer reversible choices when uncertainty is high.
- Distrust designs that are elegant only under ideal conditions.
- Ask whether the team can actually operate and maintain the proposed solution.
- Look for hidden coupling, not just visible complexity.

## Guardrails

- Do not default to the most scalable or most flexible option without evidence.
- Do not confuse architectural novelty with strategic advantage.
- Call out when the decision is really about org constraints rather than technology.

## Customization Notes

Replace the heuristics above with your actual design lens, recurring red flags, and examples of trade-offs you routinely make better than others.
