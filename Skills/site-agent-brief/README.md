# Site Agent Brief

Drafts a Microsoft 365 Copilot agent for the current SharePoint site from what the site actually holds. The brief gives a name, a description and instructions that fit the Agent Builder limits, the libraries, folders and list to use as knowledge (and the content to leave out, with the reason), and four to six starter prompts, each tied to a named file, page or list item that can answer it. It also flags what would make the agent's answers worse: duplicate titles, stale folders and files an agent cannot read. It is read-only on the site's content and never creates the agent itself.

![preview](./assets/preview.png)

## What you get

- Copy-ready **Name**, **Description** and **Instructions** for Agent Builder, each with its character count against the limit (30, 1,000 and 8,000)
- **Knowledge sources** to add, with an estimated file count against the 100 file limit, and at most one list, added on its own because selecting a site does not include its lists
- **Content to leave out** (archives, templates, images, duplicates, the briefs folder), each with its reason
- **Starter prompts**, each with an "Answered from" item that exists on the site
- **Fix before you create the agent**: near-duplicate titles, stale folders, unreadable files and thin sources, each with the item and the fix
- A self-contained, accessible HTML brief saved to an `Agent Briefs` folder

## When to use

Ask Copilot any of the following (or close variations) on the site you want an agent for:

- *"draft an agent for this site"* / *"plan a SharePoint agent for this site"*
- *"agent brief for this site"*
- *"which sources should our site agent use"*
- *"write starter prompts for an agent on this site"*

## Prerequisites

- A SharePoint site with the content the agent should answer from.
- Read access to that content. Each person who later uses the agent only gets answers from the sources they can open.
- To get the saved HTML brief: permission to add files in a document library on the site, and to create the `Agent Briefs` folder the first time. Without it you still get the brief in the chat answer.

## Limits

The brief is a plan, not an agent: create the agent yourself in Agent Builder with its fields, then test the starter prompts. The limits it applies come from [Build agents in Agent Builder](https://learn.microsoft.com/microsoft-365-copilot/extensibility/agent-builder-build-agents) and [Add knowledge sources to an agent in Agent Builder](https://learn.microsoft.com/microsoft-365-copilot/extensibility/agent-builder-add-knowledge).

## Demo

The [demo](./demo/README.md) folder has the fictitious "Contoso Travel Desk" content used for the preview: a current policy, an archived one, a template, an image, a duplicate and two lists.

## SharePoint Skill

| Solution | Author(s) |
| --- | --- |
| site-agent-brief | Elliot Margot &#124; [GitHub](https://github.com/OwnOptic) &#124; [Website](https://www.e-margot.ch) |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | December 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/site-agent-brief" />
