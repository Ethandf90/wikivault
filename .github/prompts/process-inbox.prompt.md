# Process Inbox

Read all files in `inbox/`, categorize each chunk of content, and ingest them into structured wiki pages.

## Steps

1. **Read `SCHEMA.md`** and **`wiki/index.md`** for current wiki state.

2. **Read all files in `inbox/`.** List them and show the user what's there.

3. **For each file (or distinct chunk within a file):**
   a. Identify what type of content it is (use the `type` field from SCHEMA.md):
      - Project-related? → project, release, security-review
      - Knowledge/learning? → fact, lesson, concept
      - People/team info? → contact
      - Task/action? → todo (or add to existing todo page)
      - Meeting notes? → meeting
      - General thought? → could be multiple types

   b. Surface 2–3 key points from the chunk. Ask the user for any clarification or emphasis.

   c. Follow the **wiki-ingest** workflow for each chunk:
      - Create/update appropriate wiki pages in `wiki/pages/`
      - Add cross-links bidirectionally
      - Update index and log

4. **After processing all inbox content:**
   - Suggest archiving each processed inbox file to `documents/inbox-archives/`
   - Rename with date prefix: `YYYY-MM-DD-<original-name>.md`
   - Ask user for confirmation before moving

5. **Report summary:**
   - Total items processed
   - Pages created (with links)
   - Pages updated (with what changed)
   - Items archived
   - Any items that need follow-up

## Tips
- Multiple chunks in one inbox file can become multiple wiki pages
- If content references an existing project, update that project's page rather than creating a new one
- Extract any action items into todo pages
- Extract any people/team mentions into contact pages
