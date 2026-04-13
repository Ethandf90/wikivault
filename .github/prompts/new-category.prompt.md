# Add New Category

Add a new page category to the wiki — update schema, create template, and update index.

## Input
The user describes a new type of content they want to track (e.g., "incident reports", "design docs", "vendor evaluations").

## Steps

1. **Read `SCHEMA.md`** to understand current types and conventions.

2. **Design the new category:**
   - **Type name** — lowercase, singular (e.g., `incident`)
   - **Slug prefix** — how pages will be named (e.g., `incident-YYYY-MM-DD-<topic>`)
   - **Key fields** — what sections should the template have?
   - **Index category name** — display name for the index (e.g., "Incident Reports")

   Present the design to the user and confirm before proceeding.

3. **Update `SCHEMA.md`:**
   - Add the new type to the "Valid Page Types" table
   - Add any new conventions specific to this type

4. **Create template** in `templates/tpl-<type>.md`:
   - Use Obsidian Templater syntax (`<% tp.date.now(...) %>`)
   - Include full YAML frontmatter with the new type
   - Add relevant section headers based on the content type
   - Include placeholder comments explaining what goes in each section
   - Add a "Related" section at the bottom for `[[wikilinks]]`

5. **Update `wiki/index.md`:**
   - Add a new category section in the appropriate position
   - Add a comment placeholder for future pages

6. **Update `.github/copilot-instructions.md`:**
   - Add the new type to the slug conventions table

7. **Append to `wiki/log.md`:**
   ```
   ## [YYYY-MM-DD] update | Added new category: <category name>
   - Type: <type>
   - Slug prefix: <prefix>
   - Template: templates/tpl-<type>.md
   ```

8. **Report to user:**
   - New type registered in SCHEMA.md
   - Template created
   - Index updated
   - How to use: "Just tell me to create a <type> page, or use the template in Obsidian"
