# Repository Structure

This repository is organized to be easy to browse on GitHub and easy to extend over time.

## Root Files

- `README.md`: public-facing overview and quick start
- `PHILOSOPHY.md`: stable principles, trade-offs, and communication defaults

## Core Directories

### `skills/`

The core of the digital twin.

- `skills/starter/`: generic starter skills and examples
- `skills/personal/`: your real personal skills

Each skill lives in its own folder and should usually contain a `SKILL.md`.

### `prompts/`

Reusable prompts for extracting your knowledge and working style.

### `templates/`

Reusable authoring structures for consistent new skills and supporting files.

### `workflows/`

Lightweight operating procedures for building, testing, and refining the twin.

### `docs/`

Human-facing documentation to make the repo easier to understand, publish, and maintain.

## Naming Conventions

Use consistent names so the repository stays easy to browse and extend.

### Folder Names

- Use `kebab-case` for normal folders.
- Keep folder names short and descriptive.
- Put each skill in its own folder.

Examples:

- `skills/personal/adaptive-full-stack-delivery/`
- `skills/starter/decision-framing/`
- `docs/`

### File Names

- Use `kebab-case.md` for most Markdown documents.
- Keep special entry-point files uppercase only when they are conventional root files.
- Use `SKILL.md` inside each skill folder.

Examples:

- `docs/getting-started.md`
- `docs/project-guidelines.md`
- `prompts/capability-interview.md`
- `templates/skill-template.md`
- `skills/personal/new-stack-ramp-planning/SKILL.md`

### Root-Level Special Files

These may remain uppercase because they act as repository entry points:

- `README.md`
- `PHILOSOPHY.md`
- `SKILL.md` inside skill folders

## Placement Rules

Put files where their purpose is immediately obvious.

- Put reusable skill logic in `skills/`
- Put human-facing explanation in `docs/`
- Put reusable elicitation or generation prompts in `prompts/`
- Put reusable authoring formats in `templates/`
- Put operating procedures and refinement loops in `workflows/`

Avoid placing random draft files at the repository root unless they are a true entry point.

## Skill Folder Rule

Each skill should usually follow this structure:

```text
skills/{starter|personal}/{skill-name}/
└── SKILL.md
```

Optional supporting files can be added later, but the main contract should stay simple and predictable.

## Recommended Content Boundaries

- `skills/`: how the twin behaves
- `docs/`: how humans understand the repository
- `prompts/`: how knowledge is extracted or generated
- `templates/`: how new assets are structured
- `workflows/`: how the twin is tested and refined

## Why The Skills Are Split

Separating `starter` and `personal` skills helps in two ways:

- it keeps examples from being confused with your real operating patterns
- it makes the repo easier to share publicly without losing the distinction between template and identity

## Suggested Growth Pattern

As the repository grows, keep the public structure simple:

- add new personal skills under `skills/personal/`
- move outdated or generic drafts out of the main path
- keep root-level files limited to the most important entry points
- use `docs/` for explanation instead of overloading the README
