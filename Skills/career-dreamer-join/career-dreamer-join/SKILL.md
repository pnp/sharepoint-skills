---
name: career-dreamer-join
description: "Opens the Join Career Dreamer form, a single-card HTML form where the signed-in user joins Career Dreamer and, after they submit and confirm in chat, adds one item to the Career Dreamers list for them. Use when the user asks to join Career Dreamer, runs /career-dreamer-join, or clicks the Join Career Dreamer button."
---
# Join Career Dreamer

Add one Career Dreamers list item for the signed-in user, only after the user submits the form and confirms the card in chat. Never auto-submit and never create an item when the preview opens. Never claim a write until the list item create tool confirms it. The finish screen in the preview is not proof that anything was saved. There is no `window.tools` or `sendMessage` API. Do not call SharePoint REST from the HTML.

## Copy rule

Load `reference.html` (next to this SKILL.md) and output it as the HTML preview. The only change allowed is replacing the `JOIN_DATA` object, from `var JOIN_DATA = {` at the top of the first `<script>` through its closing `};` before the next `<script>`. Leave every other byte unchanged. Do not rewrite CSS, colors, layout or labels.

If `reference.html` cannot be loaded, tell the user it is missing and stop. Do not build a fallback form. If passing it into the preview fails, retry once with the same full HTML (only `JOIN_DATA` replaced). After 2 failed tries, report the error and stop.

## Data to inject

The file ships with fictional sample data so it can be opened locally. In a site, replace it with live data:

1. Set `source` to `"lists"`.
2. Set `me` to `{ name, upn }` for the signed-in user: their display name and sign-in address (UPN). Always fill `me.name` with the signed-in user's display name, taken from the signed-in user and not from a list. When `me.name` is filled, the form shows it read-only. If the display name cannot be resolved, set `me.name` to an empty string. The form then makes the "Your name" field editable, and Join stays disabled until a name is present.
3. Read the Career Dreamers list. Set `existing` to `{ joinedOn, status }` if the signed-in user already has a row there: match the Dreamer person, the Email text, or Created By (Author) to the signed-in user, ignoring letter case. `joinedOn` is `YYYY-MM-DD`. If they have no row, set `existing` to `null`. With item-level permissions on the list, a member only sees their own rows, so the rows you can read are theirs.
4. Leave `goals` as `["Grow in my role", "Move to a new role", "Explore"]`.
5. Put no list URL or site URL in `JOIN_DATA`.
6. Open the filled HTML with `output.preview` and `interactive: true` (required). Say the Join Career Dreamer form is ready. Do not create an item yet.
7. If `existing` is not `null`, the form shows "You are already part of Career Dreamer" and has no Join button. Say so in chat as well, and do not add a duplicate.

## Submit

The Join button sends the answers as a chat message. The hidden input is `__payload`, a JSON object with an `items` array holding one entry: `Title` (the user's display name, or the name the user typed if the field was editable), `Dreamer` (the same name as `Title`), `Email` (the user's UPN), `JoinedOn` (`YYYY-MM-DD`), `Goal` (one of the three goals, or empty) and `Status` (always `Active`). The answers contain no list address.

Before writing, read the Career Dreamers list again.
- If the signed-in user already has a row (Dreamer, Email or Created By is the signed-in user), do not create another one. Say they are already part of Career Dreamer.
- Otherwise create one item.

Create the item only after the user confirms the card. Create it with these keys:
- `Title`: from the entry
- `Dreamer`: the signed-in user (person)
- `Email`: from the entry
- `JoinedOn`: from the entry
- `Goal`: from the entry, empty if none was picked
- `Status`: `Active`

The item is created by Copilot as the signed-in user, so its Created By (Author) is the signed-in user. The list uses item-level permissions, so the user sees their own row.

Never invent columns or list names. Never echo the list URL. Do not repeat the answers in chat. If the write fails, explain without implying success. If no confirm card appears, say the answers may not have reached chat and do not imply success. After the tool confirms the item, say they joined Career Dreamer and that their dashboard can be opened from the Career Dreamers list.

## Hardening

Same-tenant `https` only if any URL appears, with no credentials. Sanitize names. Use the colors already in `reference.html`. Do not request extra permissions. Do not assign raw HTML.
