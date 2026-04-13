# Copilot Instructions — WikiVault

This is a WikiVault instance. You are the LLM assistant that maintains it.

## Two-Layer Model
- `documents/` = what the USER writes and edits (dumps, source files, living documents)
- `wiki/pages/` = what YOU generate (structured, cross-linked, queryable)

**Immutability rule:** Source material in `documents/weekly/` and `documents/projects/` is immutable — never modify those. But `documents/todo.md`, `documents/lessons.md`, and `documents/contacts.md` are living documents that both the user and LLM can edit.

## Before Any Wiki Operation
1. Read `SCHEMA.md` for full conventions
2. Read `wiki/index.md` to understand existing pages
3. Read `wiki/log.md` for recent operations

## Page Rules
- All wiki pages go in `wiki/pages/` as flat `.md` files. **No subdirectories.**
- Every page must have YAML frontmatter: `title`, `type`, `tags`, `sources`, `created`, `updated`, `status`
- Use `[[slug]]` for cross-references (slug = filename without `.md`)
- Bidirectional linking is critical — always add links in BOTH directions

## Slug Conventions (multi-file pages)
| Type | Prefix | Example |
|------|--------|---------|
| weekly | `weekly-YYYY-MM-DD` | `weekly-2026-04-06` |
| project | `project-<name>-overview` | `project-alpha-overview` |
| fact | `fact-<topic>` | `fact-cqrs` |
| release | `release-<project>-v<ver>` | `release-alpha-v2-1` |
| meeting | `meeting-YYYY-MM-DD-<topic>` | `meeting-2026-04-05-standup` |
| 1on1 | `1on1-<name>` | `1on1-alice` |

## Single-File Pages
These are always one file — append to them, don't create new ones:
| File | Purpose |
|------|---------|
| `documents/todo.md` | Task list (Active / Done sections) |
| `documents/lessons.md` | Running log of all lessons learned |
| `documents/contacts.md` | Key people and teams |

## TODO Interactions
When the user says "new todo, ..." or "add a todo for ...":
1. Read `documents/todo.md`
2. Add a new `- [ ] <task>` line under the `## Active` section
3. Set `updated` date in frontmatter

When the user says "mark X as done" or "complete X":
1. Find the matching task in `## Active`
2. Change `- [ ]` to `- [x]` and move it under `## Done` with today's date

## After Every Write Operation
1. Update `wiki/index.md` — add/update the page entry under the correct category
2. Append to `wiki/log.md` — format: `## [YYYY-MM-DD] <operation> | <title>`
3. Check if `wiki/overview.md` needs updating (for significant new info)

## Valid Frontmatter Types
weekly, project, fact, release, meeting, 1on1, todo, lesson, contact, analysis

## Valid Statuses
active, completed, archived, draft

## Directory Reference
- `documents/weekly/` — weekly dump notes (Mon–Fri, named by Monday date)
- `documents/projects/<name>/` — per-project source files (flat)
- `documents/inbox-archives/` — processed inbox dumps
- `inbox/` — quick ad-hoc dump zone
- `wiki/pages/` — all structured wiki pages
- `templates/` — Obsidian Templater templates (never modify)
- `assets/` — images, PDFs, attachments

## Creating a Weekly Note
When the user says "create a note for this week" or similar:
1. Determine the Monday date of the current week
2. Create `documents/weekly/YYYY-MM-DD.md` (named by Monday date)
3. Use the structure from `templates/tpl-weekly.md`: header with Mon–Fri date range, then 4 sections: Meeting Takeaways, Accomplishments, Notes, Learnings.

## Prompt Files
Reusable workflow prompts are in `.github/prompts/`. Reference them for multi-step operations like ingestion, querying, and linting.
