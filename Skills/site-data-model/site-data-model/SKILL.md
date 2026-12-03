---
name: site-data-model 
description: Generates an interactive data model diagram (tables, custom columns, lookup relationships) of this site's lists and libraries as a single self-contained HTML file. Use when asked for a data model, ERD, schema diagram, or relationships between lists and libraries.
---

# SharePoint site ERD (lookup data model) 

## Goal
Read the schema of every list and document library on this site and produce one
self-contained HTML file (`Site-Data-Model.html`) that shows each list/library as a 
table card with its **custom columns only**, and draws lookup relationships between them. 

## Steps 

1. **Enumerate** all lists and document libraries on the current site. 
   By default, include **every user-created list and library** and always generate the 
   report; never skip or refuse because a list looks unimportant. Exclude hidden lists 
   and system/built-in lists and libraries (Agent Assets, Site Assets, Site Pages, Style 
   Library, Form Templates, Master Page Gallery, Solution Gallery, Theme Gallery, Web Part 
   Gallery, Composed Looks, User Information List, Workflow History, Converted Forms, 
   Preservation Hold Library, appdata, appfiles, anything starting with `_` or  
   `fpdatasources`) **unless the user explicitly asks** for hidden or system lists 
   (for example "include hidden", "include system lists"). Do not ask the user about 
   this; just apply the rule. Always exclude the `Reports` output library from the model 
   (it holds this skill's output, not business data).

2. **Read the columns** of each list/library and keep **custom columns only**.
   Exclude every out-of-the-box/built-in column, for example: ID, Title (keep it only 
   if it was renamed or is the lookup display field), Created, Modified, Created By, 
   Modified By, Author, Editor, Attachments, Content Type, Version, Compliance Asset Id, 
   Item Child Count, Folder Child Count, App Created By, App Modified By, Name, File Size, 
   Checked Out To, Color Tag, Label setting, Retention label, Sensitivity, Edit, 
   Type, Item Type, Path, Check In Comment, Document ID, Sharing/Shared With columns, 
   and any hidden or read-only column.
  Treat a column as custom when it was added by a user or app (not part of the base 
  content types of the list template). 

3. **Classify each custom column** into a `type`:
   `Text, MultilineText, Number, Currency, DateTime, Boolean, Choice, MultiChoice,
   Person, MultiPerson, Lookup, MultiLookup, Url, Image, ManagedMetadata, Calculated, 
   Location, Other`.
   Mark `required: true` when the column is required. 

4. **Detect relationships.** Only real lookup columns are relationships: 
   - For every `Lookup` / `MultiLookup` column, record the **target list/library** and the 
     **target field** it shows, using its internal name (for example `Title` or `ID`). 
     The diagram automatically adds that parent column to the parent table (even though 
     it is a built-in column such as ID or Title), marks it PK, and points the arrow to it.
   - `multi: true` when multiple values are allowed (many-to-many style).
   - Do not invent relationships from column names. If a column looks like a reference 
     (for example `ProjectId` of type Number) but is not a lookup, list it in 
     `notes` and do not draw an edge.
   - Person/MultiPerson columns are lookups to the User Information List under the hood. 
     Classify them as `Person`/`MultiPerson`, never as `Lookup`, and draw no edge.
   - If a lookup targets a list on another site, mark `external: true`. The viewer shows a 
     grey placeholder card labelled "other site".
   - If a lookup targets a hidden or system list on this site (excluded in step 1), keep the 
     column, set `lookupTo` to that list's title and do not set `external`. The viewer shows 
     a grey placeholder card labelled "not in model". Do not add that list to `tables`.
   - Lists/libraries with no lookup in or out are **unlinked**. Still include them in
     `MODEL` (the viewer hides them by default and offers a "Show unlinked" button), and 
     mention the unlinked count in your reply. 
5. **Build the JSON model** exactly in this shape: 

```json 
{
  "site": "Site title", 
  "siteUrl": "https://tenant.sharepoint.com/sites/x",
  "generatedOn": "YYYY-MM-DD",
  "tables": [
    {
      "id": "Projects",
      "title": "Projects",
      "kind": "list",
      "url": "https://.../Lists/Projects", 
      "itemCount": 120,
      "columns": [
        { "name": "Status", "internalName": "Status", "type": "Choice", "required": true },
        { "name": "Client", "internalName": "Client", "type": "Lookup", "required": false, "lookupTo": "Clients", "lookupField": "Title", "multi": false }
      ]
    }
  ],
  "notes": ["Optional strings for the user, such as possible references that are not lookups"] 
}
```
   - `kind` is `list` or `library`. `id` must be unique and equal to the list title. 
   - `lookupTo` must match another table `id` (or name an off-site/system list as in step 4). 
   - Always include `internalName`. `lookupField` is an internal name and the viewer matches 
     it against `name` or `internalName`; without it a renamed target column is drawn twice.

6. **Generate the HTML (snapshot template).**
   - Open the skill's `template.html` file (in this skill's folder).
   - Replace the single line `const MODEL = /*__MODEL__*/ null;` with 
     `const MODEL = <the JSON from step 5>;`.
   - Change nothing else in the template. Do not add external scripts, fonts, images, 
     or any network calls (no `fetch`, XMLHttpRequest or REST calls: the HTML writer 
     rejects them). Do not rewrite, simplify, "improve" or regenerate the template code, 
     and do not build your own HTML. The template draws the relationship lines and 
     arrows, so it must be used as is. 
   - The page is a **snapshot** of the schema as of the generation date, shown in the 
     toolbar. It does not read live data. `MODEL` must therefore contain the complete, 
     current schema (all tables, custom columns, lookups). 
7. **Save** the result as `Site-Data-Model.html`. 
   - If the user gave a location, use it.
   -  If the user did not give a location, **always save to the site's "Reports" library**.
      Do not ask which library to use and do not default to Documents. 
   - If no library named "Reports" exists, **create a document library named "Reports"** 
     (default settings, no extra columns, no confirmation needed), then save the file there. 
     If the library cannot be created (for example, no permission), tell the user and 
     stop without saving elsewhere. 
   - If the file already exists in that location, ask before overwriting. 
  
8. **Reply** with the link, a count of tables and relationships, and the `notes`.
   Tell the user the diagram is a snapshot as of today and must be re-generated after 
   schema changes. If the browser downloads the file instead of rendering it, tell the 
   user the tenant blocks scripts in library HTML files. 
   
   ## Relationship check before saving
   - Every `lookupTo` value must equal the `id` of another table in `tables`  
     (same spelling and case), unless it is an off-site or system-list target (step 4). 
     Fix mismatches before generating.
   - Confirm the line `const MODEL = /*__MODEL__*/ null;` was found and replaced exactly once. 
     If the token is missing, stop and tell the user the template is out of date.
   - Report to the user how many relationships (lookup columns) you found. If it is 0, 
     say so explicitly rather than implying the diagram is complete. 
   
   ## Rules
   - Read only. Never change lists, columns or items. The only allowed writes are creating 
     the output file and, if missing, creating the "Reports" library (step 7).
     The generated HTML contains no network calls.
   - Do not read list items. Schema only (item count is fine).
   - Never fabricate columns, tables or relationships.
   - If you cannot read some list's columns, include the table with an empty `columns` 
     array and add a note.
   - Insert the model with a JSON serializer. If any string contains `</script`, write it 
     as `<\/script`.