# Create my Career Dreamer Dashboard

Saves a personal, live Career Dreamer dashboard for one employee as an HTML file in the **Career Dreamer** folder in the signed-in user's own OneDrive. The employee is the person in the selected row of the Career Dreamers list, for example the row whose Quick Step button was clicked. The saved file reads six SharePoint lists live every time it opens: People Skills, Skills, Projects, ProjectSkills, Job Roles and RoleSkills. The employee is in the center, and projects and career roles sit on rings around them. The closer a node is, the more of its required skills the employee has.

![preview](./assets/preview.png)

Career Dreamer is a two-skill solution. This skill creates the dashboard. The companion skill [career-dreamer-join](../career-dreamer-join/README.md) adds the employee to the Career Dreamers list. The prerequisites below cover the whole solution.

## What you get

- A saved dashboard file, `Career Dashboard - <Employee Name>.html`, in the **Career Dreamer** folder in the signed-in user's own OneDrive. The file stays private. A rerun for the same employee replaces the same file. If the save fails with an edit conflict, delete the old file from that folder and run the skill again.
- A live dashboard: each time the file opens, it reads the lists fresh through a LiveData manifest. New projects, new roles and newly confirmed skills show up the next time it opens.
- The employee fixed in the file by a small preset block, so there is no "who are you" picker.
- A Projects / Careers toggle. Projects and career roles sit on rings around the employee: the inner ring is a strong match (85% and up), the next ring is 60% and up, and the outer ring is below 60%.
- A hover card and a detail panel for each project or role, with the description, the skills the employee has, the skills the employee is missing, and colleagues from the People Skills list who have a missing skill (suggested mentors).
- A Warm theme by default and an optional Night theme.
- A dashboard template that ships with setup placeholders instead of a site address and list IDs. The skill finds the six lists by name on the current site and fills in the placeholders before it saves the file.

## When to use

- Click the **Create my Career Dashboard** button in the Quick Steps column on a Career Dreamers row.
- Or ask Copilot in SharePoint, with a Career Dreamers row selected: *"Create my Career Dreamer dashboard for this employee"* or `/create-my-career-dreamer-dashboard`.

If no row is selected, or more than one row is selected, the skill asks which Career Dreamers row to use. It does not guess and does not fall back to the signed-in user.

## Prerequisites

### 1. Microsoft People Skills with inferencing on

People Skills must be set up for the organization, with skills inferencing allowed for the people who should appear in the People Skills list. People Skills suggests skills from everyday work in Microsoft 365, and each person can confirm, remove and add skills on their profile. The first inferences can take a few days after setup.

![People Skills profile with confirmed skills marked with a check](./assets/people-skills-profile.png)

*A People Skills profile. Skills the person has confirmed are marked with a check. Name and contact details are masked.*

### 2. The "People Skills daily sync" Power Automate flow

A scheduled cloud flow named **People Skills daily sync** keeps the People Skills list up to date. It runs once a day at 6:00 AM:

1. **Recurrence**: once a day at 6:00 AM.
2. **List users**: lists the enabled user accounts, with the name and location fields the People Skills list needs.
3. **Apply to each** user:
   - **Get skills**: reads the person's skills with Microsoft Graph (beta), `GET /beta/users/{id}/profile/skills`. The skills that come back are the skills People Skills inferred and the employee then confirmed. Inferred skills that nobody confirmed are not exported.
   - **Skill names**: a Select action that keeps just the skill names.
   - **Get items**: looks up the person's row in the People Skills list by user ID.
   - Writes to the People Skills list: updates the row if it exists, or creates it if it does not. The row gets the person's name, user ID, sign-in address, job title, department, city, country and office location, the skill names joined with "; ", the skill count, and the time of the run.

![People Skills daily sync flow run with Recurrence, List users, Apply to each and Get skills](./assets/flow-run.png)

*A successful run of People Skills daily sync. The Get skills request goes to the Microsoft Graph beta skills endpoint. The user ID in the request and the account name are masked.*

![Get skills output with skill names and sources](./assets/flow-get-skills-output.png)

*The Get skills output: skill names with their source. The source IDs, the skill ID and the account name are masked.*

### 3. The lists

Create these lists on the same site. The dashboard skill finds them by display name, so keep the names exactly as written. Column names below are display names.

**People Skills** (one row per person, written by the daily flow)

| Column | Type | Notes |
| --- | --- | --- |
| Title | Single line of text | The person's display name. |
| UserId | Single line of text | Used by the flow to find the person's row. |
| UserPrincipalName | Single line of text | The person's sign-in address. The dashboard uses it to match the employee preset, and never shows it. |
| JobTitle | Single line of text | If it equals a Job Roles title, that role is marked "Your current role". |
| Department | Single line of text | |
| City | Single line of text | Shown with a suggested mentor. |
| Country | Single line of text | |
| OfficeLocation | Single line of text | |
| Skills | Multiple lines of text | Skill names joined with "; ". |
| SkillCount | Number | Number of skills in the row. |
| LastSynced | Date and time | Time of the flow run. The dashboard footer shows it as "People Skills synced". |

**Skills** (the skill catalog)

| Column | Type | Notes |
| --- | --- | --- |
| Title | Single line of text | Skill name. Keep skill names unique. |
| Active | Yes/No, default Yes | No hides the skill. |
| Aliases | Multiple lines of text | Optional. Other spellings of the skill, separated by semicolons, so People Skills names match. |

**Projects** (the projects employees can join)

| Column | Type | Notes |
| --- | --- | --- |
| Title | Single line of text | Project name. |
| Description | Multiple lines of text | Shown in the project detail. |
| Active | Yes/No, default Yes | No hides the project. |

**ProjectSkills** (the skills each project needs, one row per project and skill)

| Column | Type | Notes |
| --- | --- | --- |
| Project | Lookup to Projects (Title) | |
| Skill | Lookup to Skills (Title) | |
| RequiredLevel | Number 1 to 5 | Optional. Stored for list owners. The dashboard counts required skills and does not use the level. |

**Job Roles** (the career roles employees can grow into)

| Column | Type | Notes |
| --- | --- | --- |
| Title | Single line of text | Role name. |
| Description | Multiple lines of text | Shown in the role detail. |
| Department | Single line of text | Shown under the role name. |
| Active | Yes/No, default Yes | No hides the role. |

**RoleSkills** (the skills each role needs, one row per role and skill)

| Column | Type | Notes |
| --- | --- | --- |
| Role | Lookup to Job Roles (Title) | |
| Skill | Lookup to Skills (Title) | |
| RequiredLevel | Number 1 to 5 | Optional. Stored for list owners. The dashboard counts required skills and does not use the level. |

**Career Dreamers** (one row per employee who joined, added by the career-dreamer-join skill)

| Column | Type | Notes |
| --- | --- | --- |
| Title | Single line of text | The person's display name. |
| Dreamer | Person | The employee. |
| Email | Single line of text | The employee's sign-in address. |
| JoinedOn | Date and time, date only | |
| Goal | Choice: Grow in my role, Move to a new role, Explore | Optional. |
| Status | Choice: Active, Paused, default Active | A Paused row stops the dashboard skill. |

Set the Career Dreamers list to **read own items**: in **List settings > Advanced settings > Item-level Permissions**, set Read access to "Read items that were created by the user" and Create and Edit access to "Create items and edit items that were created by the user". Each employee then sees only their own row. Site owners still see all rows.

![Career Dreamers list advanced settings with item-level permissions set to read and edit own items](./assets/career-dreamers-item-level-permissions.png)

*Career Dreamers list: item-level permissions set so each person reads and edits only the items they created.*

### 4. OneDrive for the dashboard file

No document library is needed for the dashboards. The skill saves each employee's dashboard in the signed-in user's own OneDrive, in a folder named **Career Dreamer**. If that folder does not exist yet, for example in a OneDrive that has never been used, the skill creates the folder before it saves the file. The file stays private. The skill never saves the dashboard to a SharePoint site library.

### 5. The Quick Steps column

On the Career Dreamers list, add a **Quick steps** column with an **Ask Copilot** action. Name the button **Create my Career Dashboard**, and set the prompt so Copilot runs the dashboard skill for the selected row, for example `/create-my-career-dreamer-dashboard`.

![Career Dreamers list with the Quick Step button on the row](./assets/career-dreamers-list-quick-step.png)

*The Career Dreamers list. The Quick Step button on the row starts the dashboard skill for that employee. Names, email and the site address are masked.*

### 6. The skills

Upload the two inner package folders to the site's **Agent Assets > Skills** folder:

- `create-my-career-dreamer-dashboard/create-my-career-dreamer-dashboard/` (SKILL.md and reference.html)
- `career-dreamer-join/career-dreamer-join/` (SKILL.md and reference.html)

Do not upload the README or `assets/` folders as skill content.

## Setup placeholders in the dashboard template

The LiveData manifest in `reference.html` ships with placeholders instead of a real site and list IDs, so the package works on any site. The skill replaces them with values from the current site before it saves the file:

| Placeholder | Replaced with |
| --- | --- |
| `{{WEB_URL}}` | The current site's absolute web URL, with no trailing slash. |
| `{{LIST_ID_PEOPLE_SKILLS}}` | The ID of the People Skills list on the current site. |
| `{{LIST_ID_SKILLS}}` | The ID of the Skills list on the current site. |
| `{{LIST_ID_PROJECTS}}` | The ID of the Projects list on the current site. |
| `{{LIST_ID_PROJECT_SKILLS}}` | The ID of the ProjectSkills list on the current site. |
| `{{LIST_ID_JOB_ROLES}}` | The ID of the Job Roles list on the current site. |
| `{{LIST_ID_ROLE_SKILLS}}` | The ID of the RoleSkills list on the current site. |

The skill finds the six lists by display name. If one of them is missing, it says which one and stops. If a saved file still has placeholders, the page shows "This page still has setup placeholders."

## How it works for an employee

1. The employee joins Career Dreamer with the [career-dreamer-join](../career-dreamer-join/README.md) form. After they submit and confirm in chat, one row is added to the Career Dreamers list.
2. On their row, the employee clicks **Create my Career Dashboard**. The Quick Step asks Copilot to run this skill for that row.
3. The skill reads the employee from the selected row, finds the six lists by name on the current site, fills in the manifest placeholders and the employee preset, and saves `Career Dashboard - <Employee Name>.html` in the **Career Dreamer** folder in the signed-in user's own OneDrive.
4. The employee opens the file. They are in the center with their skills from the People Skills list. Projects or career roles sit on rings around them, closer when their skills cover more of what is needed.
5. Hovering or clicking a project or role shows what it is about, the skills they have, the skills they are missing, and colleagues who have a missing skill and could help as mentors.

The match is a count of required skills: required skills the employee has, divided by required skills, shown as "3 of 3 skills". The employee's skills come only from the Skills field of their People Skills row, matched to the Skills list by title or alias.

Employees are matched only by sign-in address, not display name, so people with the same name keep separate skills, matches and mentor records. The Career Dreamers row must have Email filled in with that sign-in address. People Skills rows with missing or duplicate UserPrincipalName values are excluded with a warning until the list owner corrects them; the dashboard never substitutes a same-name colleague.

## Sharing and permissions

Each dashboard is saved privately in the employee's own OneDrive. The read-own-items setting on the Career Dreamers list applies only to that list. It does not set permissions on the People Skills list or the lookup lists.

### Intended readers

- **Saved dashboard files:** each employee has their own dashboard, `Career Dashboard - <Employee Name>.html`, in the **Career Dreamer** folder in their own OneDrive. The file's sharing stays Private, so other employees cannot open it. If the folder does not exist yet, for example in a OneDrive that has never been used, the skill creates the folder before it saves the file.
- **People Skills list:** site members need read access, because the dashboard reads it live to show the employee's skills and the colleagues who have a missing skill (suggested mentors). Besides names and profile details, it holds only the confirmed skills that the daily sync has written (see below).
- **Skills, Projects, ProjectSkills, Job Roles and RoleSkills:** site members need read access, because the dashboard reads these lists live. They hold role, project and skill catalog data, not personal data.
- **Career Dreamers:** each employee sees only their own row, through the read-own-items setting in the prerequisites.

### View-only links when the file is saved

When Copilot saves a dashboard, SharePoint shows a "Share linked content" confirmation. It asks to create view-only links for the six lists in the LiveData manifest, so the file can read them live when it opens. The card is part of SharePoint, and the skill does not suppress it or accept it in advance. The skill tells Copilot to explain this in one sentence and wait. The user chooses Continue or cancel. If the user declines, no file is saved, and Copilot says the dashboard can't show live data without the links.

In testing, the card listed the six lists (People Skills, Skills, Projects, ProjectSkills, Job Roles and RoleSkills) with Continue and Cancel. After the user chose Continue, the dashboard was saved privately in the user's own OneDrive and showed live data.

![Share linked content card in Copilot listing the six lists, with Continue and Cancel](./assets/share-linked-content-card.png)

*The "Share linked content" card that SharePoint shows before the dashboard is saved. It asks to create view-only links for the six lists, and the user chooses Continue or Cancel. Names, email and the site address are masked.*

### How the daily sync preserves employee choices

The "People Skills daily sync" flow reads each person's skills with Microsoft Graph (beta), `GET /beta/users/{id}/profile/skills`. This endpoint returns only skills the person has confirmed. Inferred skills that nobody confirmed are not returned. If a person turns off "Share your skills on your profile", the endpoint returns an empty list. So unconfirmed or hidden skills never reach the People Skills list. When the flow writes a person's row, it writes the skill names it got from Graph, so skills the person later removes or hides drop out of the list at the next daily run.

### Check access with a separate account

Use a second test user who is a site member and has joined Career Dreamer, so they have their own row. Also have one dashboard file that belongs to another employee.

1. In a separate browser profile, sign in as the second test user.
2. Open the Career Dreamers list. Confirm that the second user sees only their own row.
3. In the second user's OneDrive, open Shared. Confirm that no dashboard file that belongs to another employee is listed there.
4. Create the second user's own dashboard with the **Create my Career Dashboard** button, and confirm the "Share linked content" card. Open that file and confirm it shows live data.
5. Confirm that the second user's dashboard is in the **Career Dreamer** folder in their own OneDrive, and that its sharing is Private.

In testing, two other test users joined Career Dreamer and created their dashboards. Each saw only their own row in the Career Dreamers list, and each dashboard was saved privately in that user's own OneDrive. Neither could see another employee's dashboard. One of them had no skills in People Skills, and that dashboard showed the empty state "No skills found on this person's People Skills profile yet." with 0 of N for each project and role, which is expected.

## Screenshots

![Dashboard, Projects view](./assets/dashboard-projects.png)

*Projects view in the Warm theme. The employee is in the center, and projects sit on rings by match. The site address is masked.*

![Dashboard, Careers view with a hover card](./assets/dashboard-careers-hover.png)

*Careers view. The hover card on Digital Workplace Lead shows 4 of 5 skills, the skills the employee has and the skill they are missing. The site address is masked.*

![Dashboard zoomed in on a project with the detail panel](./assets/dashboard-zoom-detail.png)

*Clicking a node zooms in and opens the detail panel with the description and the required skills. The site address is masked.*

![Dashboard in the Night theme](./assets/dashboard-night.png)

*Careers view in the Night theme. The employee name and the site address are masked.*

![Job Roles list](./assets/job-roles-list.png)

*The Job Roles list: Title, Description, Department and Active. The site address is masked.*

![RoleSkills list](./assets/roleskills-list.png)

*The RoleSkills list: Role and Skill lookups, and RequiredLevel. The site address is masked.*

![Projects list](./assets/projects-list.png)

*The Projects list: Title, Active and Description. The site address is masked.*

![Share linked content card in Copilot listing the six lists, with Continue and Cancel](./assets/share-linked-content-card.png)

*The "Share linked content" card that SharePoint shows before the dashboard is saved. It asks to create view-only links for the six lists, and the user chooses Continue or Cancel. Names, email and the site address are masked.*

## SharePoint Skill

| Solution | Author(s) |
| --- | --- |
| create-my-career-dreamer-dashboard | Anand Vijayaragavan &#124; [GitHub](https://github.com/anandragav) &#124; [LinkedIn](https://www.linkedin.com/in/anand-vijayaragavan-89443012/) |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | December 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/create-my-career-dreamer-dashboard" />
