---
name: create-my-career-dreamer-dashboard
description: "Saves a live Career Dreamer dashboard HTML file for one employee into the Career Dashboards document library. The employee comes only from the selected row of the Career Dreamers list (Dreamer, Email, Title). Use when a Quick Steps column on the Career Dreamers list runs this skill for the selected row, for example with the prompt Run the create-my-career-dreamer-dashboard for this employee, when the user says create my Career Dreamer dashboard for this employee, or runs /create-my-career-dreamer-dashboard. The saved file reads People Skills, Skills, Projects, ProjectSkills, Job Roles and RoleSkills live every time it opens. It is a saved file, not a chat preview."
---
# Create my Career Dreamer Dashboard

Saves one live dashboard file for the employee in the selected Career Dreamers row, into the **Career Dashboards** document library on the current site. The file name is `Career Dashboard - <Employee Name>.html`.

The file is live: each time it opens, it reads the lists fresh through the LiveData manifest in its head. Copilot does not put any list data into the file. The only things Copilot writes into the file are the employee preset and the site address and list IDs that replace the manifest placeholders.

Never create, update or delete any list item. Never claim a file was saved unless the file save tool confirmed it.

## 1. Find the employee from the selected row

1. Use the Career Dreamers row that was selected, for example the row whose Quick Step button was clicked. Find the list by its display name, Career Dreamers, on the current site.
2. If no row was selected, or more than one row was selected, ask which Career Dreamers row to use and stop. Do not use the signed-in user, do not guess, and do not pick a row yourself.
3. Read these columns of the selected row: Dreamer (person), Email, Title and Status.
4. The employee name is the Dreamer display name. If Dreamer is empty, use Title. The employee email is Email. If both the name and the email are empty, say the row has no employee and stop.
5. If Status is `Paused`, say that this Career Dreamer is paused and stop. If Status is empty, treat it as Active.

## 2. Check the library

Check that the document library **Career Dashboards** exists on the current site. If it does not exist, tell the user that the Career Dashboards library is missing and that it needs to be created first, then stop. Do not create a library, and do not save the file anywhere else.

## 3. Resolve the six lists on the current site

The LiveData manifest in `reference.html` ships with setup placeholders instead of a real site and list IDs. Fill them in from the current site before you save the file.

1. Find these six lists on the current site by their display names: **People Skills**, **Skills**, **Projects**, **ProjectSkills**, **Job Roles** and **RoleSkills**. Match the display name exactly, ignoring letter case.
2. If any of the six lists is missing, tell the user which list is missing and stop. Do not save a file that still has placeholders.
3. In the `<script type="application/json" class="ka-livedata-manifest">` block, replace the placeholders:

   | Placeholder | Replace with |
   | --- | --- |
   | `{{WEB_URL}}` | The current site's absolute web URL, with no trailing slash. It appears 12 times in the manifest. |
   | `{{LIST_ID_PEOPLE_SKILLS}}` | The ID of the People Skills list. It appears 2 times. |
   | `{{LIST_ID_SKILLS}}` | The ID of the Skills list. It appears 2 times. |
   | `{{LIST_ID_PROJECTS}}` | The ID of the Projects list. It appears 2 times. |
   | `{{LIST_ID_PROJECT_SKILLS}}` | The ID of the ProjectSkills list. It appears 2 times. |
   | `{{LIST_ID_JOB_ROLES}}` | The ID of the Job Roles list. It appears 2 times. |
   | `{{LIST_ID_ROLE_SKILLS}}` | The ID of the RoleSkills list. It appears 2 times. |

   Write each list ID as a plain GUID with no braces. Replace every occurrence.
4. Keep each entry's `label`, `kind`, `select` and `listServerRelativeUrl` unchanged. The exception is `listServerRelativeUrl`: if a list's real server-relative address is not `/Lists/<list name>`, for example on a subsite, set that entry's `listServerRelativeUrl` to the real address.
5. Do not add or remove manifest entries, and do not add a second manifest.
6. After replacing, confirm that no placeholder remains in the manifest block.

## 4. Build the file

1. Load `reference.html` (next to this SKILL.md). If it cannot be loaded, say it is missing and stop. Do not build a dashboard from scratch.
2. Only two changes are allowed: the manifest placeholders in section 3, and the employee preset. For the preset, replace the JSON between these two markers:
   - `<!-- PRESET_EMPLOYEE: start ... -->`
   - `<!-- PRESET_EMPLOYEE: end -->`
   Replace the JSON inside `<script type="application/json" id="preset-employee">` with:
   ```
   {
     "name": "<Employee Name>",
     "email": "<Employee Email>"
   }
   ```
   Use double quotes, no trailing comma, and exactly one closing `}`. Keep both markers and the `<script>` tags.
3. Leave every other byte unchanged. In particular:
   - In the LiveData manifest (`<script type="application/json" class="ka-livedata-manifest">`), change only the placeholders listed in section 3. Do not add, remove or rewrite manifest entries.
   - Do not add list data, a data block, a form, a data-ka-prompt attribute or a person picker.
   - Do not rewrite CSS, colors, layout, labels or JavaScript.
4. When the file is saved, SharePoint shows a "Share linked content" confirmation that asks to create view-only links for the lists in the LiveData manifest. Never accept this confirmation on the user's behalf, and never grant any new access without the user's explicit confirmation.
   - Explain in one sentence that the file needs view-only links to the six lists to read them live each time it opens.
   - Wait for the user to choose Continue or cancel.
   - If the user chooses Continue, carry on and save the file as described in section 5.
   - If the user cancels or declines, stop without saving. Say that the dashboard can't show live data without the view-only links, so no file was saved.

## 5. Save the file

1. Save the file to the **Career Dashboards** library with the name `Career Dashboard - <Employee Name>.html`.
2. If a file with that name already exists in the library, try to replace it. Never create a second copy with a suffix such as `(1)`. If the save fails with an edit conflict, tell the user to delete the old file from Career Dashboards and run the skill again.
3. If the save fails, retry once with the same full HTML. After 2 failed tries, report the error and stop. Do not say it was saved.

## 6. Reply

After the save tool confirms the save, reply with:
- the employee name
- a link to the saved file
- one line saying the dashboard reads the lists live, so new projects, roles and updated skills show up the next time it opens

If the tool did not confirm the save, say it was not saved and give the error.

## Hardening

Read lists only; never write to any list. The only file this skill writes is the one dashboard file in Career Dashboards. Sanitize names before putting them in the preset JSON (plain text, no quotes inside). Do not request extra permissions. Do not echo list URLs. Do not open the HTML as a chat preview.
