---
name: site-agent-brief
description: |-
  Drafts a Microsoft 365 Copilot agent for the current SharePoint site from what the site actually holds: a name, a description and instructions that fit the Agent Builder limits, the libraries, folders and list to use as knowledge (and the ones to leave out, with the reason), and four to six starter prompts, each tied to a named item on the site that can answer it. Flags content that would make the agent's answers worse, such as stale files, duplicate titles and file types an agent cannot read. Saves a self-contained HTML brief.

  It is read-only on the site's content: it never creates the agent, never edits a page, file or list, and never changes permissions. The only thing it writes is the brief.

  Use when the user says:
    - "draft an agent for this site"
    - "plan a SharePoint agent for this site"
    - "what should an agent on this site do"
    - "agent brief for this site"
    - "which sources should our site agent use"
    - "write starter prompts for an agent on this site"
---

# Site Agent Brief

## Purpose

Most site agents are created in a minute with the default settings: the whole site as knowledge, a generic description and no starter prompts. They then answer from archived drafts, miss the one list people actually ask about (selecting a site does not include its lists), and greet users with nothing that shows what they are for.

This skill reads the current site the way an agent builder should before creating one, and writes a brief the site owner can paste into Agent Builder field by field: what the agent is for, what it answers from, what it must leave out, how it should answer, and the first questions users will see. Every recommendation points at something that exists on the site.

It is **read-only on the site's content**. It never creates, edits or publishes an agent, a page, a file or a list item, and never changes permissions or sharing. The only thing it writes is the HTML brief.

## Trigger Phrases

Activate this skill when the user says any of the following (or close variations):

- "draft an agent for this site" / "plan a SharePoint agent for this site"
- "what should an agent on this site do"
- "agent brief for this site"
- "which sources should our site agent use"
- "write starter prompts for an agent on this site"

## Inputs & Scope

- The scope is the **current site**. If the user names a library, a folder or a topic ("an agent for our travel policies"), keep the site as the scope and focus the brief on that part of it.
- If the user is not on a SharePoint site and none is named, ask which site to use. Do not guess.
- Only read content the current user can already access. Say in the brief that people who use the agent will only get answers from the sources they themselves can open.

## Agent Builder Limits

The brief must fit these limits from [Build agents in Agent Builder](https://learn.microsoft.com/microsoft-365-copilot/extensibility/agent-builder-build-agents) and [Add knowledge sources to an agent in Agent Builder](https://learn.microsoft.com/microsoft-365-copilot/extensibility/agent-builder-add-knowledge):

| Field or source | Limit |
| --- | --- |
| Name | 30 characters |
| Description | 1,000 characters |
| Instructions | 8,000 characters |
| SharePoint files, folders or sites | 100 files for each agent |
| SharePoint lists | 1 list for each agent |
| Lists and sites | Selecting a site does not include its lists; a list must be selected on its own |
| List attachments | The Attachments column is not used for answers |

Count characters exactly. Do not claim any other limit or behaviour; if a question about agent settings is not covered above, say so in the brief and link those two pages.

## What To Read

Read, using read-only methods:

1. The **site**: title, description, and the home page's title and first section.
2. **Document libraries**: name, item count, the date of the most recent change, and the top-level folders with their item counts. Skip hidden and system libraries (Site Assets, Style Library, Form Templates); Site Pages is read in item 3.
3. **Site Pages**: title, last modified date and whether each page is published, for up to the 50 most recently modified pages.
4. **Lists**: name, item count and the column names. Skip hidden and system lists.
5. For the libraries and folders you may recommend, a sample of up to 30 files: name, file type and last modified date.

Never open or quote the body of files beyond what is needed to name what they are about. Never invent a library, folder, list, page or file.

## Steps

### Step 1: Inventory the site

Collect what is listed under "What To Read". State the scope in one line before going on.

### Step 2: Choose the agent's job

From the inventory, decide the one job the agent does best on this site: the topic most of the current content is about, and the questions it can answer from it. Prefer content changed in the last 12 months. If the site holds two unrelated topics, pick the larger and name the other under "Not in scope". One focused agent beats one that answers everything badly.

### Step 3: Choose the knowledge sources

- **Recommend** the libraries, folders and pages that hold the agent's job, with an estimated file count for each, and keep the total under 100 files. If the total is above 100, recommend specific folders instead of whole libraries and say which were dropped.
- **At most one list.** If a list holds what people will ask about (a FAQ list, a contacts or service catalogue list), recommend it as a separate source, because selecting the site does not include it. If two lists qualify, recommend the more used one and name the other.
- **Leave out**, with a one-line reason each: archive, old or draft folders; templates; folders where most files have not changed in over two years; files an agent cannot use for answers (images, videos, ZIP files, executables); and any `Agent Briefs` folder this skill created.
- Never recommend content the user cannot open.

### Step 4: Flag what would make answers worse

List, each with the items it applies to:

- **Stale**: recommended folders where most files are over two years old.
- **Duplicates**: the same or nearly the same file or page title in two places, so the agent may answer from the wrong one.
- **Unreadable**: file types in recommended sources that the agent cannot use for answers.
- **Thin**: a recommended library or list with fewer than three items.

Each flag names the item and the fix the owner can make (archive it, rename it, move it, remove it from the sources). Never flag on a hunch you cannot show.

### Step 5: Write the agent fields

- **Name**: at most 30 characters, says what the agent is for (for example `Travel Policy Helper`), no product names.
- **Description**: at most 1,000 characters, in plain words: what it answers, from which sources, and who it is for.
- **Instructions**: at most 8,000 characters, written to the agent in the second person, with these parts in order:
  1. Role and audience, in two sentences.
  2. What to answer from: name each recommended source.
  3. How to answer: short answers first, then the detail; cite the file or page each answer comes from; quote numbers, dates and amounts exactly as the source gives them.
  4. When the sources do not have the answer: say so, and name who or where to ask if the site says it (a contact list, a page), never an invented person.
  5. What not to do: no answers from outside the sources on the job's topic, no guessing, no legal or HR advice beyond what the source says.
- **Starter prompts**: four to six, each with a short title (a few words) and the prompt text a user would type, and an **Answered from** line naming the exact file, page or list that holds the answer. Drop any prompt you cannot tie to a named item.

### Step 6: Self-check before writing the brief

1. Every recommended or left-out source exists in the inventory with its exact name.
2. Every starter prompt's "Answered from" item exists and is inside a recommended source.
3. The name, description and instructions are within their character limits; write the counts in the brief.
4. The recommended file estimate is at most 100 and at most one list is recommended.
5. No flag is raised without the items it applies to.

Fix anything that fails before going on.

### Step 7: Build a self-contained HTML brief

Draft a single self-contained HTML file:

- No scripts. No external CSS, fonts, images or resources. Inline CSS only.
- `body { margin: 0; }`; wrap every section in the same centred container (`max-width: 1100px; margin: 0 auto; padding: 0 24px;`).
- Build the HTML with plain string concatenation; avoid nested template literals and complex regular expressions. If HTML generation fails twice, give the brief in chat as Markdown and say it could not be saved.
- One `h1`, headings in order, `lang` on the `html` element, real `table` elements with `th` header cells, link text that names the destination.
- Dark text on a light background everywhere, the summary band included. If a band has a coloured background, set the colour of every element inside it (headings, paragraphs, bold text) so all of it stays readable; never leave an element to inherit a dark default on a dark band.
- Sections, in order:
  1. **Summary band**: site name, date, the agent's job in one sentence, recommended sources and estimated files (of 100), list used (of 1), number of flags.
  2. **Agent fields**: name, description and instructions, each in its own box ready to copy, with its character count and limit.
  3. **Knowledge sources**: a table of recommended sources (source, type, estimated files, last change, why) and a table of left-out content (source, reason).
  4. **Starter prompts**: a table with title, prompt and answered from.
  5. **Fix before you create the agent**: the flags from step 4.
  6. **Create it**: the steps to create the agent in Agent Builder with these fields, linking the two Microsoft Learn pages above, and a note that each user only gets answers from the sources they can open.
- **Building links**: SharePoint returns server-relative paths that already contain the site path (for example `/sites/Contoso/Shared Documents/Policies`). To make an absolute URL, prepend only the tenant root (`https://contoso.sharepoint.com`). Never prepend the full site URL.

### Step 8: Save the brief

- Save the HTML file in an `Agent Briefs` folder in a document library on the current site. Create that folder only if it does not exist and only to hold briefs.
- Address the folder by its server-relative URL, never by the library's display name: the default library shown as **Documents** lives at `Shared Documents` (for example `/sites/Contoso/Shared Documents/Agent Briefs`). Take the path from the folder you found or created, and save the file there.
- Saving needs permission to add files in that library. If the user cannot write there, do not look for another location: give the brief in the chat answer and say it was not saved because they cannot add files to the library.
- Use the file name `Agent-Brief-<SiteName>-YYYY-MM-DD-HHMM.html`.
- If the save fails, try once more. If it fails again, say so plainly with the error and give the brief in chat. Never claim a brief was saved when it was not.

### Step 9: Respond to the user

```markdown
# Agent brief ready

[Open the brief](<link>)

- Agent: <name> - <the job in one sentence>
- Knowledge: <n> sources, about <f> files of 100<, plus the <list> list>
- Left out: <n> (<top reason>)
- Starter prompts: <n>, each tied to an item on the site
- Fix first: <n> flags<, for example: <one flag>>

Nothing on the site was changed and no agent was created. Create it in Agent Builder with the fields in the brief.
```

## Constraints

- **Read-only on the site's content.** Never create, edit, publish or delete an agent, page, file, folder or list item, and never change permissions or sharing. The only things this skill writes are the HTML brief and, if needed, the `Agent Briefs` folder.
- Never invent sources, files, pages, lists, people or contacts. Everything must come from the inventory.
- Keep the fields within the Agent Builder limits in this skill, and do not state any other limit as fact.
- Only read content the current user can already access; never work around permissions.
- Do not call external systems, custom APIs or anything outside SharePoint and Microsoft 365 Copilot.
- The HTML brief must be self-contained: no scripts, no external resources, inline CSS only.
