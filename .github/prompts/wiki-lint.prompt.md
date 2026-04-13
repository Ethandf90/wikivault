# Wiki Lint

Audit the wiki for health issues: broken links, orphans, stale content, missing frontmatter.

## Steps

1. **Build page inventory.** List every `.md` file in `wiki/pages/`. Read frontmatter from each.

2. **Run all checks:**

   ### Errors (Critical)
   - **Broken links:** Find all `[[slug]]` references across all pages. Check that each slug corresponds to an existing file in `wiki/pages/`.
   - **Missing frontmatter:** Every page must have: title, type, tags, sources, created, updated, status. Flag any missing fields.
   - **Invalid types:** Check that every `type` field matches a valid type from SCHEMA.md.

   ### Warnings (Important)
   - **Orphan pages:** Pages with no incoming `[[slug]]` links from any other page. These are disconnected from the knowledge graph.
   - **Stale content:** Pages where `updated` date is more than 90 days old. May need review.
   - **Conflicting claims:** Look for pages that make contradictory statements about the same topic (e.g., different timelines, conflicting decisions).
   - **Empty sections:** Pages with section headers but no content beneath them.

   ### Info (Suggestions)
   - **Missing cross-links:** Pages that discuss similar topics but don't link to each other.
   - **Coverage gaps:** Categories in `wiki/index.md` with no pages listed.
   - **Missing concept/fact pages:** Terms or acronyms mentioned in pages that don't have their own `fact-*.md` page.

3. **Write lint report** as `wiki/pages/lint-YYYY-MM-DD.md` with:
   ```yaml
   ---
   title: "Lint Report: YYYY-MM-DD"
   type: analysis
   tags: [lint, maintenance]
   sources: []
   created: YYYY-MM-DD
   updated: YYYY-MM-DD
   status: completed
   ---
   ```
   Organize findings by severity (Errors → Warnings → Info). For each finding, include the affected page and a concrete fix suggestion.

4. **Offer to fix** the most critical issues immediately. Ask the user which ones to address.

5. **Append to `wiki/log.md`:**
   ```
   ## [YYYY-MM-DD] lint | Wiki Health Check
   - Errors: N, Warnings: N, Info: N
   - Report: [[lint-YYYY-MM-DD]]
   ```

## Recommended Cadence
Run every 5–10 ingests, or weekly.
