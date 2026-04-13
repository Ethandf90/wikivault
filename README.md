# Personal Wiki — LLM-Powered Knowledge Base

A personal knowledge base maintained by you and an LLM together. You bring the raw thinking — meeting notes, project docs, quick thoughts, things you're learning. The LLM compiles them into structured, cross-linked wiki pages that accumulate over time.

Built on [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), with workflow design adapted from [wiki-skills](https://github.com/kfchou/wiki-skills) (reimplemented as **Copilot prompt files**). Uses **Obsidian** for visual browsing and **GitHub Copilot Chat** for automated ingestion, querying, and maintenance.

## Why This Exists

Most people take notes but never revisit them. Traditional RAG-based tools retrieve from scratch every time you ask a question — there's no memory, no accumulation, no synthesis across sessions. Your notes stay as scattered fragments.

This wiki takes a different approach. Every time you dump a thought, the LLM doesn't just store it — it **compiles** it into your existing knowledge graph. Facts get linked to projects. Decisions get tied to the people who made them. Lessons learned surface when you're working on something related. Knowledge compounds incrementally instead of starting from zero.

**What you do:**
- Dump raw thoughts, meeting notes, things you're learning
- Ask questions about your own knowledge
- Explore connections you didn't know existed

**What the LLM does:**
- Structures your dumps into consistent, searchable pages
- Maintains cross-references and detects contradictions
- Keeps indexes, logs, and dashboards current
- Surfaces related context when you ask questions

You stay in charge of what goes in and what questions to ask. The LLM handles the tedious work of organizing, linking, and maintaining it all.

> *"The human's job is to curate sources and direct analysis. The LLM's job is everything else."*
> — Andrej Karpathy

> **Note on wiki-skills:** This project does not use the wiki-skills plugin directly — it's a Claude Code plugin and won't work with Copilot. Instead, we studied its 5 skill workflows (init, ingest, query, lint, update) and rebuilt them as `.github/prompts/*.prompt.md` files that Copilot Chat can follow. The prompt files are also customized for this wiki's directory layout, frontmatter conventions, and additional workflows (process-inbox, process-weekly, new-category).

---

## How It Works

```
You dump raw thoughts          LLM processes into           You browse via
& documents into:              structured pages in:         Obsidian or query
                                                            via Copilot Chat
documents/weekly/         →    wiki/pages/weekly-*.md
documents/projects/       →    wiki/pages/project-*.md
inbox/                    →    wiki/pages/fact-*.md, etc.
```

**Two-layer model:**
- `documents/` = what YOU write and edit (dumps, source files, todo, lessons, contacts)
- `wiki/pages/` = what the LLM generates (structured, cross-linked, queryable)

Source material (`documents/weekly/`, `documents/projects/`) is immutable. Living documents (`documents/todo.md`, `documents/lessons.md`, `documents/contacts.md`) are editable by both you and the LLM.

---

## Quick Start

### Prerequisites
- [Obsidian](https://obsidian.md) (desktop app)
- [VS Code](https://code.visualstudio.com) with GitHub Copilot extension

### Setup Steps

1. **Clone or copy this folder to your machine**

2. **Open as Obsidian vault:**
   - Open Obsidian → "Open folder as vault" → select this folder
   - Go to Settings → Community plugins → Turn off Restricted Mode
   - Install these plugins: **Dataview**, **Templater**, **Calendar**, **Kanban** (see [Community Plugins](#community-plugins) for what each does)

3. **Configure Templater:**
   - Settings → Templater → Template folder location → `templates`
   - Enable "Trigger Templater on new file creation"

4. **Configure Dataview:**
   - Settings → Dataview → Enable JavaScript Queries → ON
   - Enable Inline Queries → ON

5. **Set SCHEMA.md path:**
   - Open `SCHEMA.md` → update the `Path:` field to your actual absolute path

6. **Open the dashboard:**
   - Navigate to `wiki/pages/dashboard.md` — this is your home page

### First Use
1. Drop some notes into `inbox/` (just a `.md` file with your raw thoughts)
2. In VS Code Copilot Chat, say: *"Process my inbox using the process-inbox prompt"*
3. Open Obsidian and check the graph view to see new connections

---

## Directory Structure

```
personal wiki/
├── .obsidian/                    Obsidian vault config
├── .github/
│   ├── copilot-instructions.md   Global Copilot Chat instructions (auto-loaded)
│   └── prompts/          Reusable prompt files (see "Copilot Prompts" below)
├── SCHEMA.md                     Wiki conventions, types, slug rules
├── CLAUDE.md                     Claude Code instructions (if ever used)
├── README.md                     This file
├── documents/                    Everything YOU write and edit
│   ├── todo.md                   Task list (Active / Done)
│   ├── lessons.md                Running log of lessons learned
│   ├── contacts.md               Key people and teams
│   ├── weekly/                   Weekly dump notes (Mon–Fri, named by Monday date)
│   ├── projects/<name>/          Per-project source files (flat)
│   └── inbox-archives/           Processed inbox dumps
├── inbox/                        Quick ad-hoc dump zone
├── wiki/
│   ├── index.md                  Content catalog by category
│   ├── log.md                    Append-only operation log
│   ├── overview.md               Evolving knowledge synthesis
│   └── pages/                    ALL wiki pages (flat, slug-named)
├── templates/                    Obsidian Templater templates
└── assets/                       Images, PDFs, attachments
```

---

## Workflows

### Daily Workflow
1. Throughout the day, dump thoughts into `inbox/quick-note.md` or the current week's file in `documents/weekly/`
2. When you have a moment, ask Copilot: *"Process my inbox"*
3. Copilot reads your dumps, asks clarifying questions, creates structured wiki pages

### Weekly Workflow
1. At week's start, create `documents/weekly/YYYY-MM-DD.md` (Monday date)
2. Dump notes throughout the week: accomplishments, blockers, decisions, meeting takeaways
3. At week's end, ask Copilot: *"Process this week's dump"*
4. Copilot creates a structured `wiki/pages/weekly-YYYY-MM-DD.md` with cross-links
5. Periodically ask Copilot: *"Lint the wiki"* to check health

### Ad-Hoc: New Project
1. Drop project docs (confluence exports, requirements, arch docs) into `documents/projects/<name>/`
2. Ask Copilot: *"Ingest the documents in documents/projects/alpha/ into the wiki"*
3. Copilot creates project overview, extracts entities, adds cross-links

### Ad-Hoc: Quick Question
1. Ask Copilot: *"What do I know about the API gateway migration?"*
2. Copilot searches wiki pages, synthesizes an answer with `[[citations]]`
3. Optionally saves the answer as an analysis page

### Ad-Hoc: Release Tracking
1. Ask Copilot: *"Create a release page for project-alpha v2.1"*
2. Fill in features, bug fixes, regressions
3. Link to project and related pages

---

## Copilot Prompt Files

These are reusable workflows in `.github/prompts/`. Reference them in Copilot Chat for one-command automation:

| Prompt File | What It Does | Example Usage |
|-------------|-------------|---------------|
| `wiki-ingest` | Ingest a source into structured wiki pages | *"Ingest documents/projects/alpha/requirements.md"* |
| `wiki-query` | Answer a question from wiki content | *"What did we decide about caching?"* |
| `wiki-lint` | Health check: broken links, orphans, stale content | *"Run a wiki lint check"* |
| `wiki-update` | Update existing pages with new info | *"Update project-alpha with the new Q3 timeline"* |
| `process-inbox` | Process all inbox dumps into wiki pages | *"Process my inbox"* |
| `process-weekly` | Create structured weekly summary from dump | *"Process this week's dump"* |
| `new-category` | Add a new page category to the wiki | *"Add a category for incident reports"* |

### How to use prompt files in Copilot Chat
In VS Code Copilot Chat, you can reference prompt files to guide Copilot through the full multi-step workflow. The instructions in `copilot-instructions.md` are automatically loaded for every chat session.

---

## Templates

Create new pages in Obsidian using Templater (Cmd/Ctrl+T or create a new file in `wiki/pages/`):

| Template | Type | Use For |
|----------|------|---------|
| `tpl-weekly` | weekly | Weekly note (Mon–Fri date range + 4 sections) |
| `tpl-project` | project | Project overview with stakeholders, arch, timeline, security |
| `tpl-release` | release | Release notes: features, bugs, regressions, rollback |
| `tpl-meeting` | meeting | Meeting notes with agenda, decisions, action items |
| `tpl-1on1` | 1on1 | Per-person 1:1 page — meeting log, action items, notes |
| `tpl-fact` | fact | Job knowledge: what it is, why it matters, how it works |

### Living Documents (in `documents/` — just append)
These are pre-created files you edit directly. The LLM can also edit them via chat:
| Page | Purpose |
|------|---------|
| `documents/todo.md` | Task list — add `- [ ]` items, check them off when done |
| `documents/lessons.md` | Running log of lessons learned |
| `documents/contacts.md` | Key people and teams, who to reach for what |

---

## Adding New Categories

You can add new page categories at any time using natural language:

**Just ask Copilot:**
> "I want to start tracking incident reports. Create a new category for it."

**What happens behind the scenes:**
1. Copilot updates `SCHEMA.md` — adds the new type, slug convention
2. Creates `templates/tpl-incident.md` — with relevant sections
3. Updates `wiki/index.md` — adds "Incident Reports" section
4. Updates `.github/copilot-instructions.md` — adds new slug convention
5. Logs the change in `wiki/log.md`

**Then to use it:**
> "We had a database outage today, the primary RDS instance ran out of connections..."

Copilot recognizes this as an incident and creates a structured page.

**You can also do it manually:**
1. Add the type to the table in `SCHEMA.md`
2. Create a template in `templates/tpl-<type>.md` (copy an existing one as a starting point)
3. Add a section in `wiki/index.md`

---

## Natural Language Cheat Sheet

Common things you can say to Copilot Chat:

| What you say | What happens |
|-------------|-------------|
| *"Process my inbox"* | Reads `inbox/`, creates structured pages, suggests archiving |
| *"Process this week's dump"* | Creates weekly summary from `documents/weekly/` |
| *"Ingest this document"* | Creates wiki pages from a source file |
| *"New todo, set meeting with ABC tmr"* | Adds task to `todo.md` Active section |
| *"Create a new project for Alpha"* | Creates project overview page |
| *"What do I know about X?"* | Queries wiki, synthesizes answer with citations |
| *"Who do I talk to about X?"* | Checks `contacts.md` |
| *"What does CQRS mean?"* | Checks/creates fact page |
| *"What happened with X last week?"* | Checks weekly notes and related pages |
| *"Add a new category for X"* | Updates schema, creates template, updates index |
| *"Lint the wiki"* | Runs health check, creates lint report |
| *"Update project-alpha with..."* | Updates existing page with new info, checks cross-links |

---

## Community Plugins

Four Obsidian community plugins power the wiki's interactive features. The wiki's markdown files work fine without them, but these plugins turn static files into a dynamic knowledge system.

### Dataview
**What it does:** Treats your vault like a database. Lets you write queries inside any page that dynamically list, filter, and aggregate content based on frontmatter fields (like `type`, `status`, `tags`, `updated`).

**How this wiki uses it:**
- The `dashboard.md` page uses Dataview to show active projects, open TODOs, recent weekly notes, and meetings — all auto-updating
- You can add queries to any page, e.g., "show all releases for this project" or "list all lessons from Q1"

**Example query (already in dashboard.md):**
```
```dataview
TABLE status, updated
FROM "wiki/pages"
WHERE type = "project" AND status = "active"
SORT updated DESC
```​
```

Without Dataview, dashboard.md would just show the raw query text instead of live results.

### Templater
**What it does:** Lets you create new pages from templates with auto-filled fields — dates, cursor positions, dynamic values. More powerful than Obsidian's built-in templates.

**How this wiki uses it:**
- All 10 templates in `templates/` use Templater syntax (e.g., `<% tp.date.now('YYYY-MM-DD') %>` auto-fills today's date)
- When you create a new file in `wiki/pages/`, Templater can prompt you to pick a template
- Cursor placeholders (`<% tp.file.cursor(1) %>`) put your cursor right where you need to type the title

**Setup:** Settings → Templater → Template folder → `templates`

Without Templater, you'd need to manually copy template files and fill in dates/titles by hand.

### Calendar
**What it does:** Adds a calendar sidebar that lets you navigate to notes by date. Click a day to jump to or create that day's/week's note.

**How this wiki uses it:**
- Navigate weekly notes visually — click a week to open `weekly-YYYY-MM-DD.md`
- Quickly see which weeks have notes (dots on the calendar)
- Useful for reviewing "what was I doing 3 weeks ago?"

Without Calendar, you'd need to search or scroll through `wiki/pages/` to find weekly notes by date.

### Kanban
**What it does:** Turns a markdown file into a drag-and-drop board (like Trello). Columns and cards are stored as plain markdown lists, so they work with the rest of the wiki.

**How this wiki uses it:**
- Optional — create a `todo-board.md` page for visual task management
- Columns could be: Backlog | This Week | In Progress | Blocked | Done
- Cards can contain `[[wikilinks]]` to project pages, contacts, etc.
- The underlying file is still markdown, so Copilot and Dataview can read it

Without Kanban, you can still track TODOs with checkboxes and Dataview queries — Kanban just adds a visual board option.

---

## Obsidian Tips

- **Graph View** (Cmd/Ctrl+G) — visualize connections between projects, decisions, contacts
- **Quick Open** (Cmd/Ctrl+O) — jump to any page by slug name
- **Search** (Cmd/Ctrl+Shift+F) — full-text search across all pages
- **Dataview** — the dashboard page has pre-built queries; add your own to any page
- **Templater** — insert templates when creating new pages in `wiki/pages/`
- **Backlinks** — every page shows what links to it (right sidebar)
- **Tags** — click any tag to see all pages with that tag

---

## Maintenance

| Task | Cadence | How |
|------|---------|-----|
| Process inbox | Daily or every 1–2 days | *"Process my inbox"* |
| Process weekly dump | End of each week | *"Process this week's dump"* |
| Lint the wiki | Weekly or every 5–10 ingests | *"Lint the wiki"* |
| Archive old weekly notes | Quarterly | Set status to `archived` |
| Review overview | Monthly | Read `wiki/overview.md`, update if stale |

---

## Git & Sharing

This repo is designed as a **shareable template**. The `.gitignore` is set up so that:

- **Tracked (the template):** schema, prompts, templates, Obsidian config, README, structural pages (`dashboard.md`)
- **Ignored (your content):** everything in `documents/`, `inbox/`, `assets/`, and all wiki pages you create in `wiki/pages/`

To use this as a template:
1. Clone or fork the repo
2. Your personal notes, dumps, and wiki pages will never be committed
3. Empty directories are preserved via `.gitkeep` files

If you want to version-control your personal wiki content too (e.g., for backup), you can remove the relevant lines from `.gitignore` — but be careful not to push sensitive work notes to a public repo.

## Credits

- [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the LLM Wiki concept
- [wiki-skills](https://github.com/kfchou/wiki-skills) by kfchou — the 5-skill workflow design (init, ingest, query, lint, update) that our Copilot prompt files are adapted from
