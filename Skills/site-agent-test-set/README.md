# Site Agent Test Set

Writes a test set for an agent that answers from the current SharePoint site, in the CSV format Copilot Studio imports for agent evaluations. Each question comes with its expected response, quoted from a named file, page or list item on the site, and a few questions on the same topic that the site does not answer test that the agent declines instead of guessing. The owner checks it once, imports it, and can run the same test again after every change to the site or the agent. It is read-only on the site's content and never creates or runs an evaluation itself.

![preview](./assets/preview.png)

## What you get

- A CSV file with the header `Question,Expected response`, ready for **Import** on the agent's Evaluation page in Copilot Studio
- By default 12 questions the site answers and 3 it should decline, or the number you ask for (at most 100 single responses)
- Expected responses quoted from the source, with numbers, amounts and dates exactly as written, and each fact tested once
- Archived, template and duplicate content left out
- In the chat answer: the source of every question, and what to check before importing (an old and a new version of the same policy, a source the agent may not use)
- On request, the conversation format (`conversationNumber,question,response`) instead of single responses, within its own import limits: 20 conversations, 6 question-and-answer pairs in each, 1,000 characters for each question and expected response, 5 MB
- If you ask for more than one file can hold, a file that fits and a note of what was left out and why

## When to use

Ask Copilot any of the following (or close variations) on the site the agent answers from:

- *"write a test set for an agent on this site"*
- *"evaluation questions for our site agent"*
- *"how do I test an agent built on this site"*
- *"create test questions with expected answers from this site"*

## Prerequisites

- A SharePoint site with the content the agent answers from.
- Read access to that content.
- To get the saved CSV: permission to add files in a document library on the site, and to create the `Agent Test Sets` folder the first time. Without it you get the CSV in the chat answer.
- To run the test set: a Copilot Studio agent that uses the site as knowledge.

## Limits

The skill writes the test set; importing and running it is done in Copilot Studio. Read the expected responses before importing: they are what the agent's answers are scored against. The format and limits come from [Create a single response test set](https://learn.microsoft.com/microsoft-copilot-studio/analytics-agent-evaluation-create#create-a-test-set-file-to-import) and [Create a test set for an agent (Microsoft Copilot)](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/analytics-agent-evaluation-create#test-set-limits).

## Demo

The preview uses the fictitious "Contoso Travel Desk" site from the [Site Agent Brief demo](../site-agent-brief/demo/README.md): a current policy, an archived one, a template, a duplicate and two lists. Install the skill from `site-agent-test-set/` and ask Copilot on the site: *"Run the site-agent-test-set skill on this site"*. The test set takes its questions from the 2026 policy, the expense guide and the lists, leaves out the archived policy and the copy, and names both under "Check before importing".

## SharePoint Skill

| Solution | Author(s) |
| --- | --- |
| site-agent-test-set | Elliot Margot &#124; [GitHub](https://github.com/OwnOptic) &#124; [Website](https://www.e-margot.ch) |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | December 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/site-agent-test-set" />
