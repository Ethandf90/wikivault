# Process Weekly Dump

Read the current week's dump from `documents/weekly/` and create a structured weekly summary page in `wiki/pages/`.

## Input
The user says "process this week" or similar. The current week's file is in `documents/weekly/YYYY-MM-DD.md` (named by Monday date).

## Steps

1. **Determine the current week's Monday date.** Find the corresponding file in `documents/weekly/`.

2. **Read `SCHEMA.md`** and **`wiki/index.md`** for context.

3. **Read the weekly dump file** completely.

4. **Extract and categorize content** from the dump. The dump file has 4 main sections:
   - **Meeting Takeaways** — key points from meetings and conversations
   - **Accomplishments** — what was completed
   - **Notes** — observations, context, raw thoughts
   - **Learnings** — insights, lessons, things to remember
   
   Also extract:
   - **Action Items / TODOs** — tasks for next week
   - **Links & References** — Confluence links, Jira tickets, documents mentioned

5. **Create `wiki/pages/weekly-YYYY-MM-DD.md`** with:
   ```yaml
   ---
   title: "Week of YYYY-MM-DD"
   type: weekly
   tags: [weekly, status-update]
   sources: []
   created: YYYY-MM-DD
   updated: YYYY-MM-DD
   status: active
   ---
   ```
   Fill in all sections from the extracted content. Add `[[wikilinks]]` to any projects, contacts, or concepts mentioned.

6. **Update related pages.** For each project, contact, or concept mentioned:
   - If the page exists: add relevant updates (e.g., timeline changes, new decisions)
   - If the page doesn't exist: suggest creating it

7. **Extract action items** into relevant `todo-*.md` pages. Create new todo pages or append to existing ones.

8. **Extract any lessons learned** into `lesson-*.md` pages if the dump contains insights worth preserving.

9. **Extract any new facts/acronyms** into `fact-*.md` pages.

10. **Update `wiki/index.md`** — add the weekly note under Weekly Notes.

11. **Append to `wiki/log.md`:**
    ```
    ## [YYYY-MM-DD] ingest | Weekly summary for week of YYYY-MM-DD
    - Source: documents/weekly/YYYY-MM-DD.md
    - Pages created: <list>
    - Pages updated: <list>
    ```

12. **Report to user:**
    - Weekly page created (link)
    - Related pages updated
    - Action items extracted
    - Any follow-ups needed
