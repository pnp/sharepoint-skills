---
name: site-agent-test-set
description: |-
  Writes a test set for an agent that answers from the current SharePoint site: questions a user would ask, each with the expected response taken word for word from a named file, page or list item on the site, plus questions the agent should decline because the site does not cover them. Saves it as a CSV file in the format Copilot Studio imports for agent evaluations, and lists the source of every question in the chat answer so the owner can check it before importing.

  It is read-only on the site's content: it never creates or runs an evaluation, never edits a page, file or list, and never changes permissions. The only thing it writes is the CSV file.

  Use when the user says:
    - "write a test set for an agent on this site"
    - "evaluation questions for our site agent"
    - "how do I test an agent built on this site"
    - "create test questions with expected answers from this site"
    - "test set CSV for Copilot Studio from this site"
---

# Site Agent Test Set

## Purpose

An agent built on a site is usually tested with a handful of questions typed by hand, once, before it goes live. Nobody writes down what the right answer was, so when the site changes or the agent's instructions change, nobody notices that an answer got worse.

This skill reads the current site and writes the questions down with their expected responses, each taken from a named item on the site, in the CSV format Copilot Studio imports for agent evaluations. The owner checks it once, imports it, and can run the same test set again after every change.

It is **read-only on the site's content**. It never creates, imports or runs an evaluation, never edits a page, file or list item, and never changes permissions or sharing. The only thing it writes is the CSV file.

## Trigger Phrases

Activate this skill when the user says any of the following (or close variations):

- "write a test set for an agent on this site"
- "evaluation questions for our site agent"
- "how do I test an agent built on this site"
- "create test questions with expected answers from this site"
- "test set CSV for Copilot Studio from this site"

## Inputs & Scope

- The scope is the **current site**. If the user names a library, a folder, a list or a topic ("test questions for our travel policies"), keep the site as the scope and take questions only from that part of it.
- If the user names how many questions they want, use that number, up to the limit below. Otherwise write 12 questions that the site answers and 3 that it does not.
- If the user is not on a SharePoint site and none is named, ask which site to use. Do not guess.
- Only read content the current user can already access.

## Copilot Studio Import Format

From [Create a single response test set](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-create#create-a-test-set-file-to-import):

| Rule | Value |
| --- | --- |
| File type | CSV (comma separated values) |
| First row | `Question,Expected response`, in this order, and no other columns |
| Questions in one file | At most 100 |
| Length of one question | At most 1,000 characters, spaces included |
| Expected response | Optional for import, but needed for the Exact match, Text match and Meaning match methods |

If the user asks for **conversations** (several questions in a row) instead, use the format from [Create a test set for an agent (Microsoft Copilot)](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/analytics-agent-evaluation-create#start-a-new-evaluation): first row `conversationNumber,question,response`, rows with the same `conversationNumber` asked in order. Say in the answer which format the file uses.

Do not state any other limit or behaviour of agent evaluations as fact; link the page above instead.

## What To Read

Read, using read-only methods:

1. The **site**: title and description.
2. **Document libraries**: the folders and files, with name, file type and last modified date. Skip hidden and system libraries (Site Assets, Style Library, Form Templates).
3. **Site Pages**: title and last modified date of published pages.
4. **Lists**: name, columns and items. Skip hidden and system lists.
5. The text of the files, pages and list items you take questions from.

Never invent a file, page, list, item or fact.

## Steps

### Step 1: Choose the sources

Take questions only from current content: leave out archive, old or draft folders, templates, images, and any file that is a copy of another. If two files give different answers to the same question (an old and a new policy), take the question from the newer one and name the older one in the answer's "Check before importing" list, because an agent with both as knowledge may answer from the wrong one.

State in one line which sources the questions come from.

### Step 2: Write the questions the site answers

For each question:

- Write it the way a user would type it, in plain words, not with the document's title in it.
- Take the **expected response** from one item. Quote numbers, amounts, dates, limits and names exactly as the source gives them. Keep it to one to three sentences.
- Note the **source**: the exact file name, page title or list item it comes from, and the section or column when there is one.
- Spread the questions over the sources and over the facts: each fact is tested by one question only. When a list item and a file give the same fact (a FAQ answer that repeats the policy), take it from one of them and do not ask it twice.
- Prefer facts people actually need (amounts, deadlines, who approves, what is not allowed) over trivia (when the document was written).

### Step 3: Write the questions the agent should decline

Write questions on the same topic that the site does **not** answer (for example, a country, an amount or a case no source mentions). Their expected response says that the sources do not cover it and, if the site names a contact or a page for other questions, where to ask. Never put an answer from general knowledge in an expected response.

### Step 4: Self-check before saving

1. The first row is exactly `Question,Expected response` (or `conversationNumber,question,response` for conversations).
2. At most 100 questions, and none longer than 1,000 characters.
3. Every expected response of a question the site answers matches its source word for word on every number, amount, date and name. Re-read the source to check.
4. Every source named exists with its exact name.
5. No two questions test the same fact, even in different words.
6. Every field that contains a comma, a double quote or a line break is wrapped in double quotes, and each double quote inside it is doubled (`""`).

Fix anything that fails before going on.

### Step 5: Save the CSV

- Save the file in an `Agent Test Sets` folder in a document library on the current site. Create that folder only if it does not exist and only to hold test sets.
- Address the folder by its server-relative URL, never by the library's display name: the default library shown as **Documents** lives at `Shared Documents` (for example `/sites/Contoso/Shared Documents/Agent Test Sets`).
- Use the file name `Test-Set-<SiteName>-YYYY-MM-DD-HHMM.csv`, UTF-8.
- Saving needs permission to add files in that library. If the user cannot write there, give the CSV content in a code block in the chat answer and say it was not saved because they cannot add files to the library.
- If the save fails, try once more. If it fails again, say so plainly with the error and give the CSV in chat. Never claim a file was saved when it was not.

### Step 6: Respond to the user

```markdown
# Test set ready

[Open the CSV](<link>)

- <n> questions the site answers, <m> it should decline, from <sources>
- Format: single responses (`Question,Expected response`)

| # | Question | Source |
| --- | --- | --- |
| 1 | <question> | <file, page or list item> |
| ... | ... | ... |

Check before importing:
- <any conflicting or duplicate source, or "Nothing to check">

To use it: in Copilot Studio, open the agent's Evaluation page, start a new evaluation, choose Import and upload this file. Learn: [Create a single response test set](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-create#create-a-test-set-file-to-import).

Nothing on the site was changed and no evaluation was created or run.
```

The "Source" column lists the declined questions as "Not on the site".

## Constraints

- **Read-only on the site's content.** Never create, edit, publish or delete a page, file, folder or list item, and never change permissions or sharing. The only things this skill writes are the CSV file and, if needed, the `Agent Test Sets` folder.
- Never create, import or run an evaluation, and never change an agent.
- Every expected response comes from an item on the site, or, for a question to decline, says that the sources do not cover it. No answers from general knowledge.
- Only read content the current user can already access; never work around permissions.
- Do not call external systems, custom APIs or anything outside SharePoint and Microsoft 365 Copilot.
