# Career Dreamer Join

Opens the Join Career Dreamer form, a single-card HTML form in Copilot's interactive preview. The signed-in user sees their name, picks an optional goal, submits the form and confirms in chat. Only then does the skill add one row for them to the Career Dreamers list. Nothing is written when the preview opens.

![preview](./assets/preview.png)

Career Dreamer is a two-skill solution. This skill adds employees to the Career Dreamers list. The companion skill [create-my-career-dreamer-dashboard](../create-my-career-dreamer-dashboard/README.md) saves each employee's personal dashboard from their row. The full prerequisites, with the lists, the daily People Skills flow and screenshots, are in that skill's README.

## What you get

- A Join Career Dreamer form in Copilot's interactive HTML preview, built from `reference.html`
- The signed-in user's name shown read-only, and an optional goal: Grow in my role, Move to a new role or Explore
- A duplicate check: if the signed-in user already has a row in Career Dreamers, the form shows "You are already part of Career Dreamer" and has no Join button
- One Career Dreamers item, created only after the user submits the form and confirms the card in chat, with Title, Dreamer (person), Email, JoinedOn, Goal and Status (Active)
- Answers sent to chat without any list address

## When to use

Ask Copilot in SharePoint:

- *"Join Career Dreamer"*
- `/career-dreamer-join`

Or add a button, such as a Button web part or a Quick Step, that sends the same prompt.

## Prerequisites

- The **Career Dreamers** list on the current site, with these columns: Title (the person's display name), Dreamer (Person), Email (single line of text), JoinedOn (date), Goal (Choice: Grow in my role, Move to a new role, Explore) and Status (Choice: Active, Paused, default Active).
- Item-level permissions on Career Dreamers set so each person reads and edits only the items they created (read own items).
- Permission for employees to add items to the Career Dreamers list.
- The dashboard part of the solution also needs People Skills with inferencing on, the "People Skills daily sync" Power Automate flow, the People Skills, Skills, Projects, ProjectSkills, Job Roles and RoleSkills lists, a OneDrive for each employee (the dashboard is saved in a Career Dreamer folder there) and the Quick Steps column. See [Prerequisites in the dashboard skill](../create-my-career-dreamer-dashboard/README.md#prerequisites).

![Career Dreamers list advanced settings with item-level permissions set to read and edit own items](./assets/career-dreamers-item-level-permissions.png)

*Career Dreamers list: item-level permissions set so each person reads and edits only the items they created. The site address is masked.*

## How it works for an employee

1. The employee asks to join Career Dreamer. The skill reads the Career Dreamers list and opens the Join Career Dreamer form with the employee's name.
2. The employee picks an optional goal and selects Join. The answers go to the Copilot chat.
3. The employee confirms the card in chat. The skill reads the list again, and if the employee has no row yet, it adds one row for them.
4. The employee can then use the **Create my Career Dashboard** button on their row to get their personal dashboard.

![Join Career Dreamer form in the Copilot HTML preview](./assets/join-career-dreamer-form.png)

*The Join Career Dreamer form in the preview, with the optional goal choices. The name and the site address are masked.*

## SharePoint Skill

| Solution | Author(s) |
| --- | --- |
| career-dreamer-join | Anand Vijayaragavan &#124; [GitHub](https://github.com/anandragav) &#124; [LinkedIn](https://www.linkedin.com/in/anand-vijayaragavan-89443012/) |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | December 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/career-dreamer-join" />
