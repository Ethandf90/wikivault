# Wiki Schema

## Identity
- **Path:** <!-- Set to your local vault path -->
- **Domain:** Software development architecture — project processes, technical decisions, release management, cross-team coordination, and accumulated engineering knowledge
- **Source types:** Confluence pages, .docx files, .md files, meeting notes, architecture diagrams, security review documents, Jira/ticket references, URLs, pasted text
- **Created:** 2026-04-05

## Directory Structure
```
documents/          → Source documents you write/dump (immutable inputs)
  weekly/           → Weekly dump notes (Mon–Fri, named by Monday date)
  projects/<name>/  → Per-project source files (flat inside each)
  inbox-archives/   → Processed inbox dumps moved here
inbox/              → Quick ad-hoc dump zone for raw thoughts
wiki/               → LLM-maintained structured knowledge
  index.md          → Content catalog organized by category
  log.md            → Append-only operation history
  overview.md       → Evolving synthesis of all knowledge
  pages/            → Individual wiki pages (flat, slug-named)
templates/          → Obsidian Templater templates
assets/             → Images, PDFs, attachments
```

## Page Frontmatter
Every wiki page in `wiki/pages/` must start with:
```yaml
---
title: <page title>
type: <see valid types below>
tags: [tag1, tag2]
sources: [source-slug1, source-slug2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active | completed | archived | draft
---
```

## Valid Page Types
| Type | Slug Prefix | Description |
|------|-------------|-------------|
| weekly | `weekly-YYYY-MM-DD` | Structured weekly summaries (Monday date) |
| project | `project-<name>-overview` | Project overviews (includes security reviews) |
| fact | `fact-<topic>` | Job knowledge, acronyms, technical concepts |
| release | `release-<project>-v<version>` | Release notes |
| meeting | `meeting-YYYY-MM-DD-<topic>` | Meeting notes |
| 1on1 | `1on1-<name>` | Per-person 1:1 page (ongoing) |
| analysis | `analysis-<topic>` | Deep-dive analyses |

### Living Documents (in `documents/`, not `wiki/pages/`)
These are user-editable files. The LLM can also edit them (e.g., adding a todo via chat).
| Type | File | Description |
|------|------|-------------|
| todo | `documents/todo.md` | Task list (Active / Done) |
| lesson | `documents/lessons.md` | Running log of all lessons learned |
| contact | `documents/contacts.md` | All key contacts and teams |

## Cross-References
Use `[[slug]]` where slug = filename without `.md`.
Example: `[[project-foo-overview]]` links to `wiki/pages/project-foo-overview.md`

## Log Entry Format
```
## [YYYY-MM-DD] <operation> | <title>
```
Valid operations: init, ingest, query, update, lint

## Index Categories
- Projects
- Releases
- Weekly Notes
- Meetings
- 1:1s
- Facts & Knowledge
- Analyses
- Maintenance

## Rules
1. All pages live as flat `<slug>.md` files in `wiki/pages/`. No subdirectories.
2. Source material in `documents/weekly/` and `documents/projects/` is immutable. Living documents (`documents/todo.md`, `documents/lessons.md`, `documents/contacts.md`) are editable by both user and LLM.
3. `log.md` is append-only — never rewritten, only appended.
4. `index.md` is updated on every operation that adds or changes pages.
5. `overview.md` reflects the current synthesis across all sources.
6. `inbox/` is a staging area — user dumps raw thoughts, LLM processes via ingest workflow.
7. `documents/weekly/` files are named by Monday date (e.g., `2026-04-06.md`) covering Mon–Fri.
8. `templates/` contains Obsidian Templater templates — LLM never modifies these.
9. The `type` frontmatter field enables Dataview queries in Obsidian.
10. The `status` frontmatter field tracks lifecycle (active/completed/archived/draft).
11. Every claim in a wiki page should be traceable to a source (via `sources` frontmatter or inline `[[slug]]` links).
12. Bidirectional linking is critical — when creating/updating a page, always check for and add cross-links to related pages.
