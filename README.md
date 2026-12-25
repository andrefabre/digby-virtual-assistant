# Digby

Digby is a personal life-management assistant for one user (Andre). It is not an app: it is **Claude Code running skills, templates and small Python scripts over Markdown files** in Andre's Obsidian vault. There is no database, no API key and no calendar access.

This repo holds the **design**: the domain glossary, the decisions, the canonical records and the issue tracker. The working system lives in the vault.

## What Digby does

Digby holds a planning cascade and runs a weekly accountability loop across five goal Categories: Education, Business, Career, Health & Fitness and Financial.

- **Cascade:** a 2033 Destination ([docs/pathway.md](docs/pathway.md)) → an annual plan → two six-month plans (Q1/Q2, Q3/Q4) → weekly plans → dated tasks. Each level links only to the one above.
- **Floors:** each Category has a minimum weekly commitment that depends on the week type (teaching, break, exams); see [docs/categories.md](docs/categories.md) and [docs/academic-calendar.md](docs/academic-calendar.md).
- **Tasks:** one line per task in each Category's `TASKS.md`, with start, end and due dates and a marker (`[ ]` open, `[/]` in progress, `[x]` complete, `[-]` missed, `[~]` not required, `[>]` rescheduled).

## The loop (skills in the vault's `.claude/skills/`)

| Skill | When |
| --- | --- |
| `daily-check-in` | Each day: what's on today, what has changed |
| `sunday-review` | Each Sunday: review the week, Floors and misses; draft next week's plan |
| `friday-review` | Each Friday: approve or reject suggested improvements to Digby itself |
| `plan-review` | Each month and quarter: score the key results |
| `plan` | Each year and half-year: build the annual or six-month plan |
| `tutor` | Study sessions for degree units and certifications |

A `CLAUDE.md` at the vault root routes everyday requests ("what's on today", "Sunday review") to the right skill. Scripts in the vault's `digby-shared/scripts/` do the fixed steps (task roll-up, plan checks, routine task generation, review evidence) and never decide anything; Andre approves every plan change.

## This repo

| Path | What |
| --- | --- |
| [CONTEXT.md](CONTEXT.md) | Glossary of domain terms |
| [docs/adr/](docs/adr/) | Architecture decisions (immutable; superseded, never edited) |
| [docs/pathway.md](docs/pathway.md), [docs/categories.md](docs/categories.md), [docs/academic-calendar.md](docs/academic-calendar.md) | Canonical records, frontmatter for scripts and prose for people |
| [CLAUDE.md](CLAUDE.md), [AGENTS.md](AGENTS.md), [docs/agents/](docs/agents/) | Instructions for agents working in this repo |
| GitHub Issues | Spec [#20](https://github.com/andrefabre/digby-virtual-assistant/issues/20), Wayfinder map [#2](https://github.com/andrefabre/digby-virtual-assistant/issues/2) and the build tickets |

## History

The July 2026 version was a Gemini-based goals and milestones CLI in Python. It was replaced by the design above and removed from the tree; it remains in git history at the tag `python-cli-2026-07`.
