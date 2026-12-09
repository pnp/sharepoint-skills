# Policy Conflict Finder

Reads all the policies, SOPs, and handbooks in a SharePoint library and finds where they contradict each other, such as different deadlines, amounts, approvers, or eligibility rules for the same topic. It saves a self-contained HTML report that quotes both sides of every conflict.

![preview](./assets/preview.png)

When one policy is updated, the related documents usually are not. The Travel Policy now says expense claims are due in 15 days, but the Finance SOP still says 30, and the Employee Handbook still names the old approver. Staff follow whichever document they find first, and nobody notices the contradiction until an audit or a dispute.

Policy Conflict Finder extracts the concrete rules each document states (numbers, amounts, deadlines, approvers, "must" and "may" requirements), groups rules on the same topic across documents, and reports every place where they disagree. Each conflict quotes both statements exactly, links both sources, shows which document is newer, and is rated High, Medium, or Low severity. Rules with different scopes, such as relocation travel versus standard business travel, are not reported as conflicts. The skill never decides which document is correct, and it is strictly read-only: it only saves the report.

## What you get

- Conflicts across documents on deadlines, amounts, limits, approvers, eligibility, and requirements
- Both conflicting statements quoted exactly, with document links and locations
- The newer document identified from effective date, version, or last modified date
- High, Medium, or Low severity and a one-line practical effect for each conflict
- Possible conflicts listed separately, for example when an older document allows something a newer one no longer mentions
- A by-document view showing which documents most need updating
- A self-contained HTML report saved to a Policy Conflict Reports folder with a timestamped filename
- Strictly read-only behavior: no documents, metadata, or settings are changed

## When to use

Ask Copilot:

- "find conflicting policies"
- "check our policies for contradictions"
- "are our SOPs consistent"
- "which documents disagree with the travel policy"
- "policy consistency check"

## Prerequisites

- A SharePoint library or folder containing policies, SOPs, handbooks, or guidelines (.docx, .doc, .pdf with a text layer, .md, .txt, or SharePoint pages)
- Read access to the documents and permission to create the HTML report file in a document library on the current site

## SharePoint Skill

| Solution | Author(s) |
|---|---|
| policy-conflict-finder | Abhinav Yadav &#124; [GitHub](https://github.com/Yadui) &#124; [LinkedIn](https://www.linkedin.com/in/abhinavyadav88/) |

## Version history

| Version | Date | Comments |
|---|---|---|
| 1.0 | December 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/policy-conflict-finder" />
