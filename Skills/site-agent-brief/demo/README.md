# Demo: Contoso Travel Desk

Fictitious content for trying the skill on a site with the usual mix of current, old and unrelated content.

## Set up

1. Create a communication site, for example **Contoso Travel Desk**.
2. Create a document library **Travel Documents** with four folders: `Policies`, `Archive`, `Templates` and `Photos`.
3. Create Word documents from the files in [sample-files](./sample-files) and upload them:
   - `Policies`: `Travel-Policy-2026.docx` (from `travel-policy-2026.md`) and `Expense-Claim-Guide.docx` (from `expense-claim-guide.md`)
   - `Archive`: `Travel-Policy-2022.docx` (from `travel-policy-2022.md`)
   - `Templates`: `Trip-Request-Template.docx` (from `trip-request-template.md`)
   - the library root: a copy of the 2026 policy named `Travel-Policy-2026 (copy).docx`
   - `Photos`: any image, for example `team-offsite.png`
4. Create the lists **Travel FAQ** and **Preferred Hotels** with the columns and items in [lists.md](./sample-files/lists.md).
5. Install the skill from `site-agent-brief/` and ask Copilot on the site: *"Run the site-agent-brief skill on this site"*.

## What to expect

The brief recommends the `Policies` folder and the **Travel FAQ** list, leaves out the archive, the template, the image, the copy and the second list with a reason each, flags the near-duplicate policy title, and ties each starter prompt to a file or an FAQ item.
