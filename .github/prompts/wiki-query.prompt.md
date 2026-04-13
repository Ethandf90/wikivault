# Wiki Query

Answer a question using the wiki as the authoritative source, with citations.

## Input
The user asks a question about something tracked in the wiki.

## Steps

1. **Read `wiki/index.md`** to identify candidate pages relevant to the question.

2. **Read `SCHEMA.md`** for wiki conventions.

3. **Deep-read candidate pages.** Read each relevant page in `wiki/pages/`. Follow one level of `[[slug]]` links — if a candidate page links to other pages, read those too for additional context.

4. **Synthesize an answer** using ONLY information found in the wiki. Include `[[slug]]` citations for every claim. Format:
   - Direct answer first
   - Supporting details with citations
   - Related pages for further reading
   - **If contradictions exist between pages**, flag them explicitly — contradictions are valuable signals, not errors to hide

5. **If the wiki doesn't have enough info**, say so explicitly. Do NOT supplement with external knowledge. Suggest what could be ingested to fill the gap.

6. **Offer to save the answer.** If the synthesized answer is substantive (more than a simple lookup), offer to save it as a new `analysis-*.md` page in `wiki/pages/`. If the user agrees:
   - Create the page with full frontmatter
   - Add it to `wiki/index.md` under Analyses
   - Append to `wiki/log.md`

7. **Always log the query.** Even if the answer is NOT saved as a page, append to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] query | <question summary>
   - Answer: <one-line summary>
   - Pages consulted: <list>
   - Saved as page: yes/no
   ```

## Important
The wiki is the source of truth. Never supplement with external knowledge — the whole point is that the wiki captures what you know. If something isn't in the wiki, that's a signal to ingest it. Contradictions between pages are valuable signals worth noting, not errors to silently resolve.
