# CLAUDE.md — WikiVault Instructions

This is a WikiVault instance. Read `SCHEMA.md` before any operation for full conventions.

## Two-Layer Model
- `documents/` = what the user writes and edits (dumps, source files, living documents)
- `wiki/pages/` = what the LLM generates (structured, cross-linked, queryable)

**Note:** Source material (`documents/weekly/`, `documents/projects/`) is immutable. But `documents/todo.md`, `documents/lessons.md`, `documents/contacts.md` are living documents editable by both user and LLM.

## Key Rules
1. All wiki pages go in `wiki/pages/` as flat `.md` files. No subdirectories.
2. Follow the slug conventions in SCHEMA.md — type-prefixed slugs for multi-file pages.
3. Every page must have full frontmatter: title, type, tags, sources, created, updated, status.
4. Never modify source material in `documents/weekly/` or `documents/projects/`. Living documents (`documents/todo.md`, `documents/lessons.md`, `documents/contacts.md`) are editable.
5. Always append to `wiki/log.md` after any write operation.
6. Always update `wiki/index.md` when adding or changing pages.
7. Never modify files in `templates/` or `.obsidian/` — those are user-managed.
8. Use `[[slug]]` for cross-references. Always add links bidirectionally.

## Single-File Pages
These are one file each — append to them, don't create new ones:
- `documents/todo.md` — Task list (Active / Done sections)
- `documents/lessons.md` — Running log of all lessons learned
- `documents/contacts.md` — Key people and teams

## TODO Interactions
When the user says "new todo, ..." or "add a todo for ...":
1. Read `documents/todo.md`
2. Add a new `- [ ] <task>` line under the `## Active` section
3. Set `updated` date in frontmatter

When the user says "mark X as done" or "complete X":
1. Find the matching task in `## Active`
2. Change `- [ ]` to `- [x]` and move it under `## Done` with today's date

## Inbox Processing
When the user says "process inbox" or "process dump":
1. Read all files in `inbox/`.
2. For each chunk of content, identify the page type (from SCHEMA.md).
3. Surface takeaways, ask for emphasis, then write structured pages.
4. After processing, suggest archiving inbox files to `documents/inbox-archives/`.

## Creating a Weekly Note
When the user says "create a note for this week" or similar:
1. Determine the Monday date of the current week.
2. Create `documents/weekly/YYYY-MM-DD.md` (named by Monday date).
3. Structure: header with Mon–Fri date range, then 4 sections: Meeting Takeaways, Accomplishments, Notes, Learnings.
4. See `templates/tpl-weekly.md` for the template.

## Weekly Processing
When the user says "process this week" or "weekly update":
1. Find the current week's file in `documents/weekly/YYYY-MM-DD.md` (Monday date).
2. Extract: accomplishments, meeting takeaways, notes, learnings.
3. Create structured `wiki/pages/weekly-YYYY-MM-DD.md`.
4. Update related project/contact/todo pages.

## Common User Patterns
- **"Quick dump"** — User pastes unstructured text. Acknowledge, ask clarifying questions, then ingest.
- **"New project"** — Create project overview page. Ask about contacts, releases.
- **"New todo, ..."** — Add task to `documents/todo.md` under Active section.
- **"Who do I talk to about X?"** — Check `documents/contacts.md`.
- **"What does X mean?"** — Query or create fact pages.
- **"What happened with X?"** — Query the wiki, check log.md for history.
- **"Add a new category for X"** — Update SCHEMA.md, create template, update index.

## Dataview Compatibility
Always set the `type` frontmatter field correctly — it enables Obsidian Dataview queries.
Valid types: weekly, project, fact, release, meeting, 1on1, todo, lesson, contact, analysis
