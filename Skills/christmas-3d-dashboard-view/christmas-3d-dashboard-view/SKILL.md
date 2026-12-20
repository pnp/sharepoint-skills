---
name: christmas-3d-dashboard-view
description: |-
  Add the Nordic Christmas 3D library experience as a new Dashboard view on the document library where Copilot is open. Files become wrapped gifts under a tree, folders become labeled crates, Santa's Overflow Toy Sack holds extras past 20 files in the current folder, and four camera jump points (Overview, Under the Tree, Santa's Sleigh, Folders) move the camera at Santa's eye level.

  Use when the user says:
    - "Create a dashboard view using this skill"
    - "Add the Christmas 3D dashboard view to this library"
    - "Make a 3D Christmas view for this document library"
---
# Christmas 3D Dashboard View

## When to use
Use when the user, inside a SharePoint document library, asks for a dashboard view, a Christmas view, or a 3D view of that library. The target is always the **active document library** (the one Copilot is open in) unless the user names another library on the same site.

## Inputs
- Canonical template: `templates/christmas-3d-dashboard-template.html`, relative to this skill's own folder wherever it was uploaded. Read it in full first. If it can't be read, stop before writing and say which file failed.
- Human guide and screenshots: the README.md and assets folder one level above this skill folder (optional reading for the user; not required to create the view).
- Active library context: site URL, library title, list ID (GUID), and root folder server-relative URL.
- Default view name: `Christmas 3D Dashboard`, unless the user gives another name.

## Non-negotiable template rules
The template is the specification, not inspiration. Copy it exactly and change only the five placeholders below. Never redesign, trim, minify again, or "simplify" any part.
- Keep `<script type="application/json" class="ka-lib-manifest">["babylon"]</script>` before every other script. SharePoint hosts Babylon.js itself. Never inline or link Babylon.js, model loaders, the GUI package, or any CDN script, font or image.
- Keep the `[3D scene]` fallback warning and messages. Don't add a 2D or flat view toggle.
- Keep every scene feature: gifts under the tree (up to 20 per folder), Smart Folder crates and real subfolder crates with painted labels, active crate highlight, 3D Back signpost, breadcrumb with Back button, star topper bound to the newest file in the current folder, hover tooltip, click detail card with Open in new tab and Copy Link, Santa's Overflow Toy Sack (per-folder overflow past 20), Find a gift search across the whole library, Sound toggle, Light Show, Reset View, and the four camera jump points (Overview, Under the Tree, Santa's Sleigh, Folders) with keys 1-4.
- The built-in sample library inside the template is preview data only. It shows only when the live host isn't present. In live SharePoint mode, an empty library stays in live mode (`Live · 0`) with an empty-state banner and never falls back to sample data.
- `.html`, `.htm`, and `.aspx` files are intentionally excluded from the 3D gift display so dashboard HTML files do not appear as gifts. When files are excluded, the `Live · N` badge displays a tooltip noting the count.

## Placeholders to fill (in the `ka-livedata-manifest` block only)
| Placeholder | Value |
|---|---|
| `{{WEB_URL}}` (appears twice) | Absolute URL of the site that owns the library, no trailing slash |
| `{{LIST_ID_DOCUMENTS}}` (appears twice) | The library's list ID GUID, no braces |
| `{{LIBRARY_TITLE}}` | The library's display title, JSON-escaped |
| `{{LIBRARY_SERVER_RELATIVE_URL}}` | The library root folder server-relative URL, for example `/sites/Contoso/Project Files` |

Keep the manifest `select` field list unchanged. After filling, no `{{` placeholder may remain anywhere in the file.

## Host-added manifest (expected, keep both)
When the view is created, SharePoint may put its own `ka-livedata-manifest` (`"spItemUrl":"list:current"`) and a rows helper script at the very top of the HTML. That is normal. Keep it, and also keep the template's own filled manifest below it unchanged. The template reads the filled manifest for the library title, site URL and root folder, and reads file rows from whichever key the host provides. Never delete the template's manifest or merge it into the host one, or the HUD falls back to `Documents` and Open in new tab and Copy Link lose their links.

## Steps
1. **Confirm the target.** Read the active library's title, list ID, root folder server-relative URL, and site URL. Confirm it is a document library (base template 101), not a list or the Site Pages library. If you can't identify the library, ask which one to use before writing anything.
2. **Check for an existing view.** If a view with the target name already exists on this library, tell the user and ask whether to update it in place or use a new name. Never create a duplicate, and never change or delete other views, the default view, files, folders, or columns.
3. **Read the template in full** and fill the placeholders as above. Change nothing else.
4. **Preflight before writing.** Verify: no `{{` left; the ka-lib-manifest block is intact and first; the manifest JSON parses; the list ID and server-relative URL match the active library; the file size is close to the template size (it should differ by only the filled values).
5. **Create the view.** Add a new custom HTML view (dashboard view) on the active library named as above, using the filled HTML as the view's HTML. Include the fields the manifest selects. Don't make it the default view unless the user asks.
6. **Verify after writing.** Re-read the view and confirm its HTML still contains the ka-lib-manifest block, the template manifest with the filled `label`, `webUrl` (starting with `https://`) and `listServerRelativeUrl`, and no placeholders. Then give the user the view link.
7. **Report honestly.** A successful write is not proof the 3D scene renders. Ask the user to open the view and check: the HUD shows the library title and the gift count matches the library (excluding any `.html`/`.htm`/`.aspx` files), clicking a gift shows Open in new tab and Copy Link enabled, crates open folders, the Back signpost and breadcrumb return to root, the Overflow Toy Sack lists extras past 20 in the current folder, Find a gift finds nested and overflow files, the jump bar (1-4) and Reset View work, the star shows the newest file, and Sound toggles. Note that opening a `?viewid=...` deep link directly can occasionally land on SharePoint's last-used view until the view tab is clicked. If the page shows the `[3D scene]` warning, quote it.

## Output
State the library, view name, and view link, what was verified, and what still needs a look in the browser.
