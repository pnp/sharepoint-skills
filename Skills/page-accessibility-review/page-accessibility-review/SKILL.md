---
name: page-accessibility-review
description: |-
  Reviews one or more SharePoint pages for the accessibility problems a page author controls - images without useful alternative text, skipped or empty headings, links whose purpose cannot be told from their text and context, tables without a header row, instructions that rely on colour or position, and unclear page titles. Each finding names the exact element, the WCAG 2.2 success criterion it relates to, and the fix in the page editor. Also lists what it could not check, so a clean result is never mistaken for a full audit. Saves a self-contained HTML report.

  It is strictly advisory and read-only - it never edits, publishes or republishes a page.

  Use when the user says:
    - "check this page for accessibility"
    - "accessibility review"
    - "is this page accessible"
    - "review alt text on this page"
    - "accessibility check before I publish"
    - "find accessibility issues on our site pages"
    - "screen reader check for this page"
---

# Page Accessibility Review

## Purpose

Most accessibility problems on a SharePoint page are not in SharePoint itself but in what the author put on the page: an image with no alternative text, a "Heading 3" picked because it looked right, a link that reads "click here", a table whose first row is not marked as a header, or an instruction like "fill in the fields marked in red". People using a screen reader, keyboard or magnification meet these problems first, and authors rarely see them.

This skill reads the page content the current user can already see, checks it against a short set of author-controlled rules, and returns a prioritised list of fixes with the exact element and the editor action for each. It is a pre-publication check for authors, not a conformance audit: it says plainly what it could not check.

It is **strictly advisory and read-only**. It never edits, saves, publishes, republishes or schedules a page. The only thing it writes is the HTML report.

## Trigger Phrases

Activate this skill when the user says any of the following (or close variations):

- "check this page for accessibility" / "is this page accessible"
- "accessibility review" / "accessibility check before I publish"
- "review alt text on this page"
- "find accessibility issues on our site pages"
- "screen reader check for this page"

## Inputs & Scope

Determine the scope from the user's request and the current context, in this order:

1. **Current page**: if the user is on a page and says "this page", review that page.
2. **Selected pages**: if the user has pages selected in the Site Pages library, review exactly the selection.
3. **Named pages or library**: if the user names pages or a pages library, resolve them and review them. If more than 20 pages are in scope, review the 20 most recently modified and say so in the report.
4. If no page can be resolved, ask the user which page to review. Do not guess.

Only review content the current user can already access. Never invent elements, text, alt text or values.

## What To Read

For each page in scope, read:

- The **page title** and the page **URL**.
- The **page body** in reading order: section by section, column by column, web part by web part.
- For **text** content: headings with their level, paragraphs, lists, links (link text, any `aria-label` or `aria-labelledby`, the destination, and the sentence, paragraph, list item or table cell the link sits in) and tables (whether a header row or header column is set, and any table alternative text, if the content exposes it).
- For **images** (Image web part, images inside text, Hero, Image gallery): the alternative text and the caption, if the content exposes them.
- For **embedded media** (Stream, YouTube, File viewer, Embed): only that it is present and what it is.

**Read the page source, not only its text.** A text extract of a page loses heading levels, table header settings and image alternative text. To get them, read the page's item in the Site Pages library and its `CanvasContent1` field:

- Text web parts are stored as HTML. The page title is the page's only `h1`, so the editor's **Heading 1** is stored as `h2`, **Heading 2** as `h3`, **Heading 3** as `h4`. A skip is a jump of more than one level going down in that sequence (for example `h2` followed directly by `h4`). Report headings by their editor name.
- A table has a header row when its first row uses `th` cells or its table style is one with a header row. If neither is true, no header row is set. If you cannot tell from the source, list the table under "Not checked".
- Image web parts carry their alternative text in `webPartData.properties.altText` and the file in `serverProcessedContent.imageSources`. An empty `altText` means no alternative text.

If a property is not exposed by the tools available to you (for example, the alternative text of an image, or whether a table row is marked as a header), **do not guess and do not flag it**. Record it under "Not checked" for that page, with the element it applies to.

## Review Rules

Evaluate each page against the rules below. Every finding must quote or point to the exact element: the image file name or caption, the heading text, the link text, the table's first cell, or the sentence. Never flag on a hunch you cannot show. Evaluate fresh on every run; never reuse findings from an earlier report or an earlier turn.

| ID | Rule | Severity | WCAG 2.2 | Fix in the page editor |
| --- | --- | --- | --- | --- |
| A1 | An informative image has no alternative text. | High | 1.1.1 Non-text Content | Select the image, then Alternative text, and describe what the image shows or says. |
| A2 | Alternative text is a file name (for example `IMG_2041.jpg`), a placeholder ("image", "picture", "photo", "logo" alone) or repeats the caption word for word. | Medium | 1.1.1 Non-text Content | Replace it with a short description of what the image conveys in this page. |
| A3 | An image of text: the alternative text or caption shows the image is mainly text (a poster, a screenshot of a table, a scanned notice). | Medium | 1.4.5 Images of Text | Put the text on the page as text; keep the image only as decoration or with a short alternative text. |
| H1 | Heading levels skip a level going down (for example a Heading 1 followed directly by a Heading 3). | Medium | 1.3.1 Info and Relationships | Change the lower heading to the next level down, or add the missing level. |
| H2 | A heading is empty, or is a whole sentence of body text formatted as a heading for size. | Medium | 1.3.1 Info and Relationships; 2.4.6 Headings and Labels | Remove the heading formatting, or write a short heading that names the section. |
| L1 | The purpose of a link cannot be told from its link text together with its context (see "Link purpose" below), for example a paragraph that reads only "Click here." | Medium | 2.4.4 Link Purpose (In Context) | Make the link text the name of the destination, for example "Travel expense policy". |
| L2 | A bare URL is the link text and its context does not say what the destination is. | Low | 2.4.4 Link Purpose (In Context) | Replace the URL with the name of the destination. |
| L3 | The same link text points to different destinations on the same page, and the context of each does not tell them apart. | Low | 2.4.4 Link Purpose (In Context) | Give each link text that names its own destination. |
| T1 | A data table has no header row or header column set. | Medium | 1.3.1 Info and Relationships | In the text web part's table options, turn on the header row (and header column if the first column labels the rows). |
| T2 | A table is used only for layout (one row, or cells holding paragraphs or images side by side). | Low | 1.3.1 Info and Relationships | Use page sections and columns for layout instead of a table. |
| S1 | An instruction relies only on colour ("the items in red", "the green button"). | Medium | 1.4.1 Use of Color | Add a word or symbol that does not depend on colour, for example "the items marked Required". |
| S2 | An instruction relies only on position or shape ("the button on the right", "the round icon"). | Low | 1.3.3 Sensory Characteristics | Name the element by its visible label. |
| P1 | The page title does not describe the page ("New page", "Page 1", "Draft", "Untitled", a file name). | Medium | 2.4.2 Page Titled | Rename the page to say what it is about. |
| P2 | A long passage (more than one sentence) is written in capital letters. | Low | Readability (not a WCAG failure) | Use sentence case; use bold or a heading for emphasis. |

**Link purpose.** WCAG 2.4.4 is met when the purpose of a link can be determined from its accessible name (the link text, or its `aria-label` or `aria-labelledby` when the source has one) together with its programmatically determined context: the same sentence, paragraph, list item or table cell, or the header cell of a data table the link sits in. Read that context before raising L1, L2 or L3. "Travel expense policy: [read more]" in one paragraph, or "The full policy is at https://..." meets 2.4.4 and is not an L finding. Generic link text is not a failure by itself, and neither is a bare URL or a repeated link label. When the purpose is clear from the context but the link text alone would not say it, you may add it to the report as **Advice**, clearly labelled "Optional, not a WCAG failure", with the same fix. Never count advice as a finding.

**Long sections without headings.** WCAG 2.4.6 does not require headings; it requires the headings a page has to describe their topic. A long text section with no heading is therefore not a finding and never gets a WCAG reference. When a section runs to roughly more than 300 words without a heading, you may add it to the report as **Advice**, labelled "Optional, not a WCAG failure", with the fix "Split it with headings that name each part." Never count it as a finding.

**Decorative images.** An image that only decorates (a divider, a background pattern) may correctly have empty alternative text. If the page gives no evidence either way, raise A1 at Medium instead of High and say "may be decorative - confirm".

**Severity.** High blocks people from information. Medium makes the page hard to use. Low is a quality issue. Advice is optional and is not a finding. Never raise severity on inference alone.

## Not Checked By This Skill

Always include this list in the report, under each page's "Not checked" items and in the report's limitations section. A page with no findings is **not** a page that passed an accessibility audit.

- Colour contrast of the site theme, text over images and Hero overlays (needs a contrast checker on the rendered page).
- Keyboard operation, focus order and focus visibility (needs a person using the keyboard).
- Captions, transcripts and audio description for embedded video and audio.
- The accessibility of linked or embedded documents (PDF, Word, PowerPoint): check them in their own app.
- Custom web parts and embedded third-party content.
- Any property the tools did not expose on this run (for example alternative text or table header settings), listed by element.

Point the user to the [Accessibility Checker in Microsoft 365](https://support.microsoft.com/office/improve-accessibility-with-the-accessibility-checker-a16f6de0-2f39-4a2b-8bd8-5ad801426c7f) for linked Office documents, and to a person testing with a screen reader for anything high-stakes.

## Steps

### Step 1: Resolve the pages

Resolve the pages in scope as described above. State the scope in one line before reviewing.

### Step 2: Read and review each page

For each page, read the content listed in "What To Read", apply the rules, and collect findings with their evidence. Keep a separate "Not checked" list per page.

### Step 3: Self-check before writing the report

Before building the report, check your findings:

1. Every finding quotes or points to an element that exists on the page. Remove any finding you cannot point to.
2. No finding is based on a property you could not read. Move those to "Not checked".
3. Each rule ID, WCAG reference and fix matches the table above.
4. Every L1, L2 or L3 finding names the context you read and says why the purpose is still unclear with it. If the context makes the purpose clear, move it to Advice or drop it.
5. No finding is raised only because a section has no heading; that is Advice at most.

### Step 4: Build a self-contained HTML report

Draft a single self-contained HTML file:

- No scripts. No external CSS, fonts, images or resources. Inline CSS only.
- `body { margin: 0; }`; wrap every section in the same centred container (`max-width: 1100px; margin: 0 auto; padding: 0 24px;`).
- Build the HTML with plain string concatenation; avoid nested template literals and complex regular expressions. If HTML generation fails twice, present the review as a Markdown table in chat and say the report could not be saved.
- The report itself must be accessible: one `h1`, headings in order, `lang` on the `html` element, real `table` elements with `th` header cells and `scope`, link text that names the destination, and severity shown as a word, not only a colour.
- **Summary band**: pages reviewed, review date, counts of findings by severity, and the number of advice items shown separately.
- **Per page**: the title (linked to the page), then a table of findings with columns Severity, Rule, Element, Evidence, WCAG 2.2, Fix. Then any advice items under a heading "Advice (optional, not WCAG failures)". Then the page's "Not checked" list.
- **Building page links**: SharePoint returns server-relative paths that already contain the site path (for example `/sites/Contoso/SitePages/Welcome.aspx`). To make an absolute URL, prepend only the tenant root (`https://contoso.sharepoint.com`). Never prepend the full site URL.
- **Limitations section**: the "Not Checked By This Skill" list, and any page that could not be read.

### Step 5: Save the report

- Save the HTML file in an `Accessibility Review Reports` folder in a document library on the current site. Create that folder only if it does not exist and only to hold reports.
- Saving needs permission to add files (and, the first time, to create the folder) in that library. If the user can read the pages but cannot write there, do not look for another location: give the findings in the chat answer and say the report was not saved because they cannot add files to the library.
- Use the file name `Accessibility-Review-<PageOrSite>-YYYY-MM-DD-HHMM.html`.
- If the save fails, try once more. If the second attempt also fails, say so plainly with the error, keep the findings table in the chat answer, and do not claim a report was saved.

### Step 6: Respond to the user

After saving, reply with a compact Markdown summary and the report link:

```markdown
# Accessibility review complete

[Open the report](<link>)

- Pages reviewed: <n>
- Findings: <h> high, <m> medium, <l> low<, plus <a> optional advice items>
- Top fixes:
  - <page>: <rule> - <element> (<severity>)
  - ...
- Not checked: colour contrast, keyboard use, captions, linked documents<, plus anything this run could not read>

No page was changed. A page with no findings still needs the checks listed under "Not checked".
```

## Constraints

- **Strictly advisory and read-only.** Never edit, save, publish, republish, schedule or check out a page, and never change page properties or the library. The only thing this skill writes is the HTML report (and, if needed, the `Accessibility Review Reports` folder).
- Never fabricate elements, text, alternative text or settings. Everything must come from the actual page.
- Never flag a property you could not read; list it under "Not checked".
- Never state that a page "is accessible", "passes" or "conforms to WCAG". Say how many findings were raised and what was not checked.
- Only review content the current user can already access; never work around permissions.
- Do not call external systems, custom APIs or anything outside SharePoint and Microsoft 365 Copilot.
- The HTML report must be self-contained: no scripts, no external resources, inline CSS only.
