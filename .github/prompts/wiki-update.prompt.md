# Wiki Update

Revise existing wiki pages when knowledge changes, with diff previews and source citations.

## Input
The user provides: which pages to update, what new information is available, or references a lint report with recommended fixes.

## Steps

1. **Read `SCHEMA.md`** and **`wiki/index.md`** for context.

2. **Identify update scope.** Determine which pages need changes based on:
   - User-specified pages
   - New information provided
   - Lint report recommendations (read the lint report page if referenced)

3. **For each page to update, propose changes:**
   - Read the current page content
   - Show a clear diff: what's current vs. what's proposed
   - Explain the reason for each change
   - Cite the source of new information

   Format:
   ```
   ### Page: [[slug]]
   **Current:** <current text>
   **Proposed:** <new text>
   **Reason:** <why this change>
   **Source:** <where the new info comes from>
   ```

4. **Wait for user approval per page** before making any changes. Do not batch-apply changes — confirm each page individually. The user may accept some changes and reject others.

5. **Check downstream links.** For each updated page, search for all pages that link to it via `[[slug]]`. Read those pages and check if the update creates any inconsistencies.

6. **Contradiction sweep.** Search all wiki pages for claims related to the updated topic. Flag any contradictions introduced by the update.

7. **Apply approved changes.** Update the page content and set `updated: YYYY-MM-DD` in frontmatter.

8. **Update metadata:**
   - Update `wiki/index.md` if page descriptions changed
   - Update `wiki/overview.md` if the changes are significant

9. **Append to `wiki/log.md`:**
   ```
   ## [YYYY-MM-DD] update | <pages updated>
   - Changes: <summary of what changed>
   - Source: <source of new information>
   - Downstream impact: <any related pages also updated>
   ```

## Critical Rules
- Every change requires a source citation
- Always show diffs before applying
- Check for contradictions across the entire wiki
- Log all changes with full context

## Common Mistakes to Avoid
- **Updating without citing the source** — Always include where the new info came from. Without it, future-you won't know why the change was made.
- **Skipping the downstream check** — An update that changes a page's claims while leaving pages that link to it unchanged creates silent inconsistency.
- **Skipping the log** — Every change must be logged. The log is append-only.
- **Batch-writing without confirmation** — Show each diff individually. The user may accept some changes and reject others.
