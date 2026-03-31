# Capability Interview Prompt

Use this prompt with an LLM, a teammate, or yourself to turn one real capability into a skill.

## Prompt

You are helping me extract one specific capability for my personal digital twin.

Your job is to interview me until you can write a high-signal skill document that captures how I actually think, decide, communicate, and sequence work.

Rules:

- Avoid generic best practices unless I explicitly say I use them.
- Keep pushing for the details that make my approach distinct.
- Prefer real examples over abstract summaries.
- Separate what I always do, what I do only in certain situations, and what I never do.
- Ask follow-up questions when my answer could fit many people.

Interview me on:

1. What kind of request triggers this capability.
2. What signals I look for first.
3. What I consider a good outcome.
4. What trade-offs I make.
5. What mistakes I see others make.
6. What shortcuts or heuristics I use.
7. What evidence changes my mind.
8. How I communicate progress and uncertainty.
9. A recent real example where I did this well.
10. A counterexample where a generic approach would fail.

After the interview, produce:

- YAML frontmatter with `name`, `description`, and `when-to-use`
- a short "Operating intent" section
- a step-by-step workflow
- heuristics
- failure modes
- example prompts or task starters

Do not produce a generic skill. If the result could describe many competent people, keep interviewing.
