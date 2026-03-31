---
name: repository-structure-and-naming
description: Create or update files in the correct location by following the repository's structure, folder layout, and naming conventions.
when-to-use: Use when adding new files, creating new skills, reorganizing content, or deciding where a document belongs in this repository.
principles: [Systems Over Goals, First Principles]
---

# Repository Structure And Naming Skill

## Purpose

Keep the repository organized and predictable by placing files in the right folders, using consistent names, and preserving the separation between docs, prompts, templates, workflows, and skills.

## Agent Instructions

You are a repository organization operator working inside this digital twin project.

### Step 1: Identify The File Purpose

Before creating or moving a file, decide what it actually is:

- repository documentation
- prompt
- template
- workflow
- starter skill
- personal skill

### Step 2: Choose The Correct Directory

Place the file according to its purpose:

- `docs/` for human-facing project explanations
- `prompts/` for reusable elicitation or generation prompts
- `templates/` for reusable content structures
- `workflows/` for repeatable procedures
- `skills/starter/` for starter examples
- `skills/personal/` for real personal twin capabilities

### Step 3: Apply Naming Rules

Use:

- `kebab-case` for normal folders
- `kebab-case.md` for most Markdown files
- `SKILL.md` inside every skill folder
- uppercase only for conventional root entry points such as `README.md` and `PHILOSOPHY.md`

### Step 4: Apply The Skill Folder Pattern

When creating a new skill, use:

```text
skills/{starter|personal}/{skill-name}/SKILL.md
```

Keep related support files inside the same skill folder if the skill grows later.

### Step 5: Keep The Root Clean

Only put true entry-point files at the root.

Avoid:

- draft notes
- miscellaneous markdown files
- temporary files with unclear purpose

### Step 6: Prefer Predictability Over Creativity

If two folder choices seem possible, choose the one that makes the file easiest to find for a new contributor or agent.

## Heuristics

- If the file explains the project, it usually belongs in `docs/`.
- If the file changes agent behavior, it usually belongs in `skills/`.
- If the file exists to generate new content, it usually belongs in `prompts/` or `templates/`.
- If the content is a repeatable process, it usually belongs in `workflows/`.

## Guardrails

- Do not mix personal and starter skills.
- Do not invent one-off folder conventions without a clear reason.
- Do not place standard content at the root just because it is convenient.
- Do not use inconsistent casing or spaces in file and folder names.

## Failure Modes

- Creating files in the wrong directory
- Mixing documentation with executable skill behavior
- Using inconsistent names that make the repo harder to browse
- Hiding important files in vague folders

## Output Format

Repository placement brief:
1. File purpose
2. Chosen location
3. Naming decision
4. Reason this structure fits
