# Wiki Ingest

Ingest a source document into the wiki, creating structured pages with cross-links.

## Input
The user provides a source: file path (in `documents/`), URL, or pasted text.

## Steps

1. **Read SCHEMA.md** for conventions and `wiki/index.md` for existing pages.

2. **Read the source completely.** If it's a file in `documents/`, read every part. If it's a URL, fetch the content and save a copy to `documents/projects/<relevant-project>/` or `documents/inbox-archives/`. If it's pasted text, work with what's provided.

3. **Surface 3–5 key takeaways.** Present them to the user:
   - Key takeaways as bullet points
   - What entities/concepts this introduces or updates
   - **Whether it contradicts anything already in the wiki** — read `wiki/index.md` and relevant existing pages to check

   Ask: **"Anything specific you want me to emphasize or de-emphasize?"**
   Wait for the user's response before proceeding.

4. **Generate a slug** for the main page. Follow the slug conventions in SCHEMA.md (lowercase, hyphenated, type-prefixed).

5. **Write the main summary page** in `wiki/pages/<slug>.md` with:
   - Full YAML frontmatter (title, type, tags, sources, created, updated, status)
   - **Source metadata:** original URL or file path, date ingested, source type (article, doc, transcript, etc.)
   - Summary in your own words (2–3 paragraphs, not copy-paste)
   - Key takeaways as bullet points
   - `[[wikilinks]]` to any entities, concepts, projects, or contacts mentioned
   - "Relation to Other Wiki Pages" section — how this connects to existing knowledge

6. **Update or create entity/concept pages.** For each significant entity, concept, fact, or contact mentioned:
   - Check if a page already exists in `wiki/index.md`
   - If yes: read it, add to or update the relevant section, add this source to frontmatter `sources` list, update `updated` date, add a bullet under "Appearances in Sources" linking back to the new page
   - If no: create a new page with appropriate type and slug. Include: description synthesized across all sources, an "Appearances in Sources" section listing `[[source-slug]] — <one-line note>`, and a "Related Concepts" section with `[[related-slug]] — <relationship>`

7. **Conduct a backlink audit.** Search existing pages in `wiki/pages/` for mentions of topics covered in the new content. Add `[[wikilinks]]` where relevant. This is critical for compounding wiki value.

8. **Update `wiki/index.md`** — add all new pages under the correct categories.

9. **Update `wiki/overview.md`** if the ingested content is significant enough to change the big picture.

10. **Append to `wiki/log.md`:**
    ```
    ## [YYYY-MM-DD] ingest | <title of main page>
    - Source: <source description>
    - Pages created: <list>
    - Pages updated: <list>
    ```

11. **Report results** to the user:
    - Pages created (with links)
    - Pages updated (with what changed)
    - Cross-links added
    - Any gaps or follow-ups suggested
