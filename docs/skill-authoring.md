# Skill Authoring Guide

Use this guide when creating or refining a skill for the digital twin.

## What Makes A Good Skill

A good skill is:

- specific
- reusable
- tied to real behavior
- explicit about decisions and trade-offs
- clear about when to use it

## Minimum Structure

Each `SKILL.md` should include:

- `name`
- `description`
- `when-to-use`
- `principles` when relevant

Then it should define:

- purpose
- agent instructions
- heuristics
- guardrails
- failure modes
- output format

## File And Folder Rules

When adding a skill:

- create a folder in `skills/personal/` or `skills/starter/`
- use `kebab-case` for the folder name
- place the skill content in `SKILL.md`

Example:

```text
skills/personal/my-skill-name/SKILL.md
```

If a skill needs supporting assets later, keep them inside the same skill folder so related content stays grouped.

## What To Avoid

- vague advice that could describe anyone
- generic best practices with no personal signal
- over-broad titles like "software engineering"
- missing output expectations

## Best Sources For A Skill

- a real project you handled well
- a bug you resolved under pressure
- a planning workflow you naturally use
- a review pattern people ask you for repeatedly
- a communication style you rely on during complex work

## Recommended Build Loop

1. Pick one capability.
2. Capture a real example.
3. Write the first draft.
4. Test it on a real task.
5. Refine it until it sounds like you.
