# Project Guidelines

This document defines the working structure of the repository so both humans and agents can add content consistently.

## Structure Overview

```text
.
├── README.md
├── PHILOSOPHY.md
├── docs/
├── prompts/
├── skills/
│   ├── personal/
│   └── starter/
├── templates/
└── workflows/
```

## Directory Purposes

### Root

Use the root only for primary entry-point files.

- `README.md`: project overview
- `PHILOSOPHY.md`: stable operating principles

### `docs/`

Use for repository documentation and contributor-facing explanations.

Examples:

- setup guides
- structure guides
- authoring rules
- publishing notes

### `prompts/`

Use for reusable prompts that help generate or extract knowledge.

Examples:

- interview prompts
- extraction prompts
- analysis prompts

### `skills/`

Use for the actual capabilities of the digital twin.

- `skills/personal/`: your real personal operating skills
- `skills/starter/`: starter examples and generic seed skills

Each skill should normally live in its own folder with a `SKILL.md`.

### `templates/`

Use for reusable content structures such as:

- skill templates
- plan templates
- evaluation templates

### `workflows/`

Use for step-by-step procedures.

Examples:

- testing loops
- refinement workflows
- authoring procedures

## Naming Rules

### Folders

- Use `kebab-case`
- Keep names concise and descriptive
- Avoid spaces

### Files

- Use `kebab-case.md` for normal Markdown files
- Use uppercase only for conventional special files
- Use `SKILL.md` inside every skill folder

### Examples

- `docs/project-guidelines.md`
- `docs/repository-structure.md`
- `prompts/capability-interview.md`
- `templates/skill-template.md`
- `skills/personal/agent-assisted-bug-resolution/SKILL.md`

## Skill Placement Rules

Put a skill in `skills/personal/` if it reflects your distinct working style.

Put a skill in `skills/starter/` if it is only a generic example or seed capability.

## Do Not Do This

- do not place random draft files at the root
- do not mix personal and starter skills in the same folder
- do not use unclear folder names like `misc`, `temp`, or `new-folder`
- do not name standard docs with spaces or inconsistent casing

## Recommended Rule Of Thumb

If a file explains the repository, it belongs in `docs/`.

If a file changes how the twin behaves, it belongs in `skills/`.

If a file helps create new content, it belongs in `prompts/` or `templates/`.

If a file describes a repeatable operating procedure, it belongs in `workflows/`.
