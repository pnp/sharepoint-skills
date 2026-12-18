# Demo: a page with one example of each problem

This demo builds a fictitious Contoso news page that contains one example of most rules the skill checks, so you can see every kind of finding in one run. All names and content are fictitious.

## Setup

1. On a test site, create a new page from the blank template and give it the title **New page** (rule P1).
2. Add a **Text** web part and paste the content of [sample-files/contoso-travel-update.md](./sample-files/contoso-travel-update.md), applying the formatting described in square brackets. Remove the bracketed notes afterwards.
3. Add an **Image** web part, upload any photo, rename nothing, and leave **Alternative text** empty (rule A1). Add a second **Image** web part with an image whose alternative text is its file name, for example `IMG_2041.jpg` (rule A2).
4. In the text web part, insert a table of two columns (Destination, Daily allowance) with three rows of data and leave **header row** off (rule T1).
5. Publish the page.

## Run

On the page, open Copilot in SharePoint and say: *"check this page for accessibility"*.

## What to expect

Findings for P1, A1, A2, H1, T1, S1, S2 and P2, each with its element, WCAG 2.2 criterion and fix. The two links ("To book, click here." and the bare URL after "The full policy is at") get their purpose from their sentence, so they meet WCAG 2.4.4 and appear only as optional advice to make the link text say it on its own. Then a "Not checked" list that names colour contrast, keyboard use and linked documents, and an HTML report in the `Accessibility Review Reports` folder. The skill reads heading levels, table header cells and image alternative text from the page source (`CanvasContent1`); if the tools on your tenant do not return it, those rules are listed under "Not checked" instead of as findings.

If Copilot answers without the skill (no "Used site skill" line above the answer), ask for it by name: *"Run the page-accessibility-review skill on this page"*.
