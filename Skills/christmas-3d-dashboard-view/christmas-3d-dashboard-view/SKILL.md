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
- Canonical template: `templates/christmas-3d-dashboard-template.html`, relative to this skill's own folder wherever it was uploaded. Read it in full first, as raw text (see Template format). If it can't be read, stop before writing and say which file failed.
- Human guide and screenshots: `README.md` and `assets/*.png` (optional reading for the user; not required to create the view).
- Active library context: site URL, library title, list ID (GUID), and root folder server-relative URL.
- Default view name: `Christmas 3D Dashboard`, unless the user gives another name.

## Non-negotiable template rules
The template is the specification, not inspiration. Copy it exactly and change only the five placeholders below. Never redesign, trim, minify again, or "simplify" any part.
- Keep `<script type="application/json" class="ka-lib-manifest">["babylon"]</script>` before every other script. SharePoint hosts Babylon.js itself. Never inline or link Babylon.js, model loaders, the GUI package, or any CDN script, font or image.
- Keep the `[3D scene]` fallback warning and messages. Don't add a 2D or flat view toggle.
- Keep every scene feature: gifts under the tree (up to 20 per folder), Smart Folder crates and real subfolder crates with painted labels, active crate highlight, 3D Back signpost, breadcrumb with Back button, star topper bound to the newest file in the current folder, hover tooltip, click detail card anchored beside the clicked gift (leader line, follows the camera, bottom sheet on narrow screens) with Open in new tab and Copy Link, Santa's Overflow Toy Sack (per-folder overflow past 20), Find a gift search across the whole library, Sound toggle, Light Show, Reset View, and the four camera jump points (Overview, Under the Tree, Santa's Sleigh, Folders) with keys 1-4.
- The built-in sample library inside the template is preview data only. It shows only when the live host isn't present. In live SharePoint mode, an empty library stays in live mode (`Live · 0`) with an empty-state banner and never falls back to sample data.
- `.html`, `.htm`, and `.aspx` files are intentionally excluded from the 3D gift display so dashboard HTML files do not appear as gifts. When files are excluded, the `Live · N` badge displays a tooltip noting the count.

## Placeholders to fill (in the `ka-livedata-manifest` block only)
| Placeholder | Value |
|---|---|
| `{{WEB_URL}}` (appears twice) | Absolute URL of the site that owns the library, no trailing slash |
| `{{LIST_ID_DOCUMENTS}}` (appears twice) | The library's list ID GUID, no braces |
| `{{LIBRARY_TITLE}}` | The library's display title, JSON-escaped |
| `{{LIBRARY_SERVER_RELATIVE_URL}}` | The library root folder server-relative URL, for example `/sites/Contoso/Project Files` |

Keep the manifest `select` field list unchanged (it is for the template, not for the view's fields in step 5). After filling, no `{{` placeholder may remain anywhere in the file.

## Host-added manifest (expected, keep both)
When the view is created, SharePoint may put its own `ka-livedata-manifest` (`"spItemUrl":"list:current"`) and a rows helper script at the very top of the HTML. That is normal. Keep it, and also keep the template's own filled manifest below it unchanged. The template reads the filled manifest for the library title, site URL and root folder, and reads file rows from whichever key the host provides. Never delete the template's manifest or merge it into the host one, or the HUD falls back to `Documents` and Open in new tab and Copy Link lose their links.

## Template format (read this first)
- The template is plain, raw HTML. It starts with `<!DOCTYPE html>` and is already ready to use. It is not entity-encoded, not XML, not base64 and not JSON-wrapped.
- Do not unescape, decode, re-serialize, minify or parse it. Do not run JSON.parse on its script tags. Treat the whole file as one opaque text string.
- Fill the placeholders with a plain text replace on that string, then pass the string unchanged as the view's HTML.
- If the file reader shows `&lt;` or `&amp;` instead of `<` or `&`, that is only how the reader displays text. Still pass the string through as it is and do not hand-edit it. After the write, check step 6; if the saved HTML contains `&lt;script`, report that exact symptom and stop.

## Steps
Do these in order. Keep your own reasoning short and do each step once.
1. **Target.** Read the active library's title, list ID, root folder server-relative URL and site URL. It must be a document library (base template 101). If unsure, ask before writing.
2. **Existing view.** If a view with the target name exists, ask whether to update it or use a new name. Never duplicate, and never change other views, the default view, files, folders or columns.
3. **Read the template** in full as one string. Replace the placeholders in the table above. Change nothing else.
4. **Preflight.** No `{{` left; `<script type="application/json" class="ka-lib-manifest">["babylon"]</script>` is present and comes before any other script; the file is about 130 KB (only the filled values differ).
5. **Create the view first, with no HTML.** Add a new view named as above on the active library, type list, not the default view unless asked, with exactly these fields and no others, using these case-sensitive internal names: `DocIcon, LinkFilename, ID, Title, FileLeafRef, FileRef, FileDirRef, FSObjType, File_x0020_Size, Modified, Editor`. Write `ID` in capitals: `Id` fails with "Column 'Id' does not exist". Do not add, rename, translate or invent fields (no `Description`, no `FileSizeDisplay`, no `Name`, no `Created`), and do not drop any. Do not put the template in this first call. The template reads its own fields through its manifest, so this list is final even if the manifest select list looks different.
6. **Take the view ID from that create result** (the view's `Id` GUID in the response). Use it as is. If the response has no ID, look the view up by its exact name on this library and read its ID. Do not guess or infer it.
7. **Set the custom HTML in a second call** on that view ID, using the filled template string as the HTML. SharePoint may add its own `ka-livedata-manifest` (`"spItemUrl":"list:current"`) and a rows helper at the top of the HTML. Keep that, and keep the template's own filled manifest below it. Never merge them or delete either.
8. **Verify.** Re-read the view. Its HTML must still contain the ka-lib-manifest block, the template manifest with the filled `label`, `webUrl` (starting with `https://`) and `listServerRelativeUrl`, no `{{`, and no `&lt;script`. Then give the view link.
9. **Report honestly.** A successful write does not prove the 3D scene renders. Ask the user to open the view and check: the HUD shows the library title and a gift count that matches the library (excluding .html, .htm, .aspx files); a click shows the card beside the gift with Open in new tab and Copy Link enabled; crates open folders; the Back signpost and breadcrumb return to root; the Overflow Toy Sack lists extras past 20; Find a gift works; the jump bar (keys 1-4) and Reset View work; Sound toggles. Opening a `?viewid=...` link directly can land on the last-used view until the view tab is clicked. If the page shows the `[3D scene]` warning, quote it.

## If a step fails
Stop at the failing step. Do not retry in a loop and do not improvise a different design. Say which step number failed, quote the exact error text, and state whether the view exists (name and ID) and whether any HTML was written. If the view was created but the HTML call failed, leave the empty view in place, tell the user its name, and do not delete anything. Never fall back to a simplified template.

## Output
State the library, view name and view link, what was verified, and what still needs a look in the browser.
