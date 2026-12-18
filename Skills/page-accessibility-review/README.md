# Page Accessibility Review

Reviews SharePoint pages for the accessibility problems a page author controls: images without useful alternative text, skipped or empty headings, link text such as "click here", tables without a header row, instructions that rely on colour or position, and unclear page titles. Each finding names the exact element, the WCAG 2.2 success criterion it relates to, and the fix in the page editor. The report also lists what the skill could not check, so a page with no findings is never mistaken for a full audit. It is strictly advisory and read-only: it never edits or publishes a page.

![preview](./assets/preview.png)

## What you get

- A prioritised list of fixes per page, each with the element (image, heading, link, table or sentence), the evidence, a High / Medium / Low severity, the related WCAG 2.2 success criterion and the action in the page editor
- Checks for alternative text (missing, a file name, a placeholder or a copy of the caption), heading order, empty headings, links whose purpose is unclear from their text and context (WCAG 2.4.4 allows the surrounding sentence, paragraph, list item or table cell to give it), table headers, layout tables, colour-only and position-only instructions, page titles and long capitalised passages
- A "Not checked" list on every page: colour contrast, keyboard use, captions, linked documents, custom web parts, and any property the tools did not expose on that run
- A self-contained, accessible HTML report saved to an `Accessibility Review Reports` folder
- Strictly read-only: every change is left to the page author

## When to use

Ask Copilot any of the following (or close variations):

- *"check this page for accessibility"* / *"is this page accessible"*
- *"accessibility review"* / *"accessibility check before I publish"*
- *"review alt text on this page"*
- *"find accessibility issues on our site pages"*

Open the page you want to review, or select pages in the Site Pages library. Up to 20 pages are reviewed per run.

## Prerequisites

- A SharePoint site with modern pages.
- Read access to the pages you want reviewed. The review itself never changes a page.
- To get the saved HTML report: permission to add files in a document library on the site (Edit or Contribute), and to create the `Accessibility Review Reports` folder the first time. Without it you still get the findings in the chat answer, and Copilot says the report could not be saved.

## Limits

This is a pre-publication check for authors, not a conformance audit. Colour contrast, keyboard operation, captions and the accessibility of linked documents need other tools or a person testing. Use the [Accessibility Checker in Microsoft 365](https://support.microsoft.com/office/improve-accessibility-with-the-accessibility-checker-a16f6de0-2f39-4a2b-8bd8-5ad801426c7f) for linked Word, Excel and PowerPoint files.

## Demo

The [demo](./demo/README.md) folder has the text of a fictitious page with one example of each problem, and the steps to build it.

## SharePoint Skill

| Solution | Author(s) |
| --- | --- |
| page-accessibility-review | Elliot Margot &#124; [GitHub](https://github.com/OwnOptic) &#124; [Website](https://www.e-margot.ch) |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | December 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/page-accessibility-review" />
