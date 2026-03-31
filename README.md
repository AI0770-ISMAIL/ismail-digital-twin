# Personal Digital Twin Starter

A GitHub-ready starter for building a personal digital twin on top of an Agent Kernel style structure.

This repository is designed to help one person capture how they actually work:
how they think, how they make trade-offs, how they debug, how they plan, and how they communicate.

## What This Repository Is

This repo is a practical starter kit for turning personal operating patterns into reusable agent-ready assets.

It includes:

- `skills` that encode repeatable ways you create value
- `prompts` that help extract your working style from interviews or past work
- `templates` that make new skills consistent
- `workflows` for testing and refining the twin
- `docs` that explain the structure and authoring approach
- `PHILOSOPHY.md` to capture the stable principles behind your decisions

## Who This Is For

This repository is useful if you want to:

- build a personal digital twin from scratch
- publish a clean public starter on GitHub
- separate generic starter skills from your personal skills
- turn real working habits into reusable operating instructions

## Repository Layout

```text
.
├── README.md
├── PHILOSOPHY.md
├── docs/
│   ├── getting-started.md
│   ├── project-guidelines.md
│   ├── repository-structure.md
│   └── skill-authoring.md
├── prompts/
│   └── capability-interview.md
├── skills/
│   ├── README.md
│   ├── personal/
│   └── starter/
├── templates/
│   └── skill-template.md
└── workflows/
    └── test-and-refine.md
```

See [docs/repository-structure.md](docs/repository-structure.md) for a more detailed walkthrough.

## Skill Organization

The `skills/` directory is split into two groups:

- `skills/starter/` contains reusable seed skills that act as examples and placeholders
- `skills/personal/` contains skills based on your own working style

See [skills/README.md](skills/README.md) for the full index.

## Current Personal Skills

- [adaptive-full-stack-delivery](skills/personal/adaptive-full-stack-delivery/SKILL.md)
- [agent-assisted-bug-resolution](skills/personal/agent-assisted-bug-resolution/SKILL.md)
- [complex-task-breakdown-and-approval](skills/personal/complex-task-breakdown-and-approval/SKILL.md)
- [first-principles-30-60-90-planning](skills/personal/first-principles-30-60-90-planning/SKILL.md)
- [new-stack-ramp-planning](skills/personal/new-stack-ramp-planning/SKILL.md)
- [work-review-and-doubt-resolution](skills/personal/work-review-and-doubt-resolution/SKILL.md)

## Starter Skill Set

- [architecture-tradeoff-review](skills/starter/architecture-tradeoff-review/SKILL.md)
- [debugging-under-uncertainty](skills/starter/debugging-under-uncertainty/SKILL.md)
- [decision-framing](skills/starter/decision-framing/SKILL.md)
- [delivery-risk-triage](skills/starter/delivery-risk-triage/SKILL.md)
- [repository-structure-and-naming](skills/starter/repository-structure-and-naming/SKILL.md)
- [stakeholder-translation](skills/starter/stakeholder-translation/SKILL.md)

## Quick Start

1. Read [PHILOSOPHY.md](PHILOSOPHY.md) and customize the default principles so they sound like you.
2. Use [prompts/capability-interview.md](prompts/capability-interview.md) to extract one real capability from your own work.
3. Draft or refine a skill with [templates/skill-template.md](templates/skill-template.md).
4. Save the finished version under `skills/personal/`.
5. Run the skill on a small real task.
6. Capture what felt accurate and what felt generic in [workflows/test-and-refine.md](workflows/test-and-refine.md).

## Recommended Build Strategy

Start with five skills only.

Each one should be:

- specific to you
- grounded in real examples
- narrow enough to test
- explicit about heuristics, guardrails, and output expectations

The goal is not to capture everything you know.
The goal is to capture the parts of your judgment that are distinct and reusable.

## Suggested Authoring Flow

1. Pick one task people already rely on you for.
2. Describe a real example where you did it well.
3. Extract the exact signals you notice first.
4. Document the decisions, trade-offs, and anti-patterns you follow.
5. Convert that into a `SKILL.md`.
6. Test it on real work and refine it.

## Docs

- [Getting Started](docs/getting-started.md)
- [Repository Structure](docs/repository-structure.md)
- [Project Guidelines](docs/project-guidelines.md)
- [Skill Authoring Guide](docs/skill-authoring.md)
- [Skill Index](skills/README.md)

## Publishing Notes

Before publishing this repository on GitHub, you may want to:

- replace starter skills you do not plan to keep
- refine `PHILOSOPHY.md` so it reflects your real voice
- add a license if you want public reuse
- remove any personal or private examples you do not want exposed

## Current Status

This repository is already usable as a personal digital twin starter.
It now has:

- a clearer public-facing layout
- separated starter and personal skills
- GitHub-friendly relative links
- supporting docs for onboarding and contribution
