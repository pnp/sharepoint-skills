# Christmas 3D Dashboard View

Turn a SharePoint document library into a Nordic Christmas clearing. Files become wrapped gifts under a spruce tree, folders become wooden crates in the snow, and Santa's sleigh holds any overflow past the first 20 gifts in the folder you are looking at.

![preview](./assets/preview.png)

## What you get

- A single-file HTML template with the Nordic Christmas 3D library: gifts for files, crates for folders, and Santa's Overflow Toy Sack for extras
- Four camera jump points, search, file type filters, a light show and optional sound
- Live binding to the library where Copilot is open, with a sample-data fallback outside SharePoint
- Rules that keep the default All Documents view untouched and change only five placeholders in the template
- Screenshots of every main part of the experience

This skill adds a **new custom HTML view** on the library where Copilot is open. The library's default **All Documents** view stays untouched.

## Screenshots

### 1. Overview (Santa's eye level)

![Overview of the Christmas 3D Dashboard with Sample Library live data](assets/01-overview.png)

Default camera at Santa's eye level. The spruce, gifts, folder crates, cabin, and sleigh all fit in one frame. The jump bar sits at the bottom center.

### 2. Gift detail card

![Wrapped gift unwrapped with the document detail card open beside it](assets/02-gift-card.png)

Click a gift to unwrap it. The detail card opens right beside that gift, with a small leader line and dot tying the card to the gift, and follows it while the camera moves. It shows type, title, folder, author, modified date, size, and gift style, plus **Open in new tab** and **Copy Link**.

### 3. Santa's Sleigh and Overflow Toy Sack

![Santa's Sleigh jump point with the Overflow Toy Sack card listing three extra files](assets/03-sleigh-overflow-sack.png)

When the current folder has more than 20 files, extras go into Santa's Overflow Toy Sack beside the sleigh. Click the sack to browse them. The hover tip says "Click to browse extra files" when there are extras, or "Click to see library summary" when every file already fits under the tree.

### 4. Folders view

![Folders jump point raised over the spruce showing Q1 Planning and Campaigns crates](assets/04-folders-view.png)

Jump point 4 raises the camera so every outer-ring folder crate is clear. Click a crate (or a folder chip) to step into that folder. Nested subfolders work the same way, with a breadcrumb and a 3D Back signpost to climb back up.

## How the skill works

### What Copilot does with this skill

1. Reads `templates/christmas-3d-dashboard-template.html` in full.
2. Fills only the `ka-livedata-manifest` placeholders with the active library's site URL, list ID, title, and root folder URL.
3. Creates a new custom HTML (dashboard) view on that library. Name defaults to **Christmas 3D Dashboard**.
4. Leaves **All Documents** as the default view unless the user asks otherwise.

The template is the specification. Copilot must not redesign, trim, minify again, or replace Babylon.js with a CDN.

### How Babylon.js loads (no CDN)

The template starts with:

```html
<script type="application/json" class="ka-lib-manifest">["babylon"]</script>
```

SharePoint hosts Babylon.js from its own library manifest. The scene uses Babylon **core APIs only** (no model loaders, no GUI package). There are **zero external CDN scripts, fonts, or images**. If Babylon is missing, the page shows a clear `[3D scene]` console warning and never silently falls back to a flat view.

### How live library data binds

When SharePoint creates the view, it may inject its own `ka-livedata-manifest` with `"spItemUrl":"list:current"` plus a rows helper at the top of the HTML. That is expected. Keep it, and also keep the filled template manifest below it.

- The host header supplies the current library's file and folder rows.
- The template manifest supplies the library title, site URL, and root folder for Open in new tab and Copy Link.
- Deleting or merging either block breaks the HUD title and the open/copy links.

Live mode never falls back to the built-in sample library. An empty live library shows `Live · 0` with an empty-state banner. `.html`, `.htm`, and `.aspx` files are excluded from gifts so the dashboard page itself does not appear as a gift.

## How the 3D experience works

### Files under the tree

- Up to **20 files in the current folder** render as color-coded wrapped gifts by file type (Word, Excel, PowerPoint, PDF, Image, Archive).
- Hover shows a tooltip with the file name and type.
- Click unwraps the gift and opens the detail card anchored next to that gift (it flips to whichever side has room and stays inside the screen, below the top bar). On narrow screens (720 px or less) it becomes a bottom sheet. Santa's Overflow Toy Sack card anchors to the sack the same way. **Open in new tab** opens the real SharePoint file. **Copy Link** copies its URL.
- The star topper tracks the newest file in the folder you are in.

### Folders and nested subfolders

- Real SharePoint folders appear as **wooden crates** in the outer clearing, with painted labels and file counts.
- Flat libraries without real folders get Smart Category crates (Documents, Decks, Workbooks, PDFs, Images, Archives) instead.
- Click a crate (or double-click) to open that folder. Nested subfolders work the same way.
- A 3D Back signpost and the breadcrumb bar return you one level at a time.
- Bottom-left folder chips still filter by folder. When that folder also has a crate in the current view, clicking the chip gently glides the camera to face it.

### Overflow files (Santa's Toy Sack)

- The 20-gift cap is **per folder**, not global. Drilling into a quiet subfolder still shows its files as gifts even when the library root is full.
- Files past 20 in the **current** folder go into Santa's Overflow Toy Sack beside the sleigh.
- The sack name, count, summary, and hover tip update every time you change folders.
- Click the sack to open the overflow card (or a short library summary when nothing overflows). Click empty sky or press Esc to close it.

### Search, sound, and motion

- **Find a gift...** searches the whole library: tree gifts, overflow files, and nested folders. The dropdown shows matches, and the search covers the whole library even while you are inside a folder. Enter or a click opens the file's card. If the file lives in another folder, or in the library root, that folder opens first, the breadcrumb updates, and the card appears beside the gift once it is on the tree. Files in the overflow sack open their card at the right edge.
- The "No matching files" banner only appears when there is truly no match. A hit in the overflow sack or another folder does not trigger a false empty banner.
- **Sound** toggles a short Web Audio winter chime (off by default).
- **Light Show** runs a short festive animation when reduced motion is not preferred.
- When `prefers-reduced-motion: reduce` is on, camera jumps snap instantly instead of gliding.

### Camera jump points

A compact glass pill bar sits at the bottom center:

| Key | Preset | What you see |
|---|---|---|
| 1 | Overview | Santa's eye-level default framing of the whole clearing |
| 2 | Under the Tree | Close, low view of gifts around the spruce |
| 3 | Santa's Sleigh | Eye-level beside Santa, the sleigh, and the Overflow Toy Sack |
| 4 | Folders | Raised clearing angle so every outer-ring crate is clear |

- Click a pill or press `1`-`4` (ignored while typing in a field, or while holding Ctrl, Cmd, or Alt).
- **Reset View** returns to Overview and highlights that pill.
- Gift focus, sack focus, and folder focus also sit at the lower eye level.

## Tests and verification

### Automated Playwright suites

All suites run headless in Chrome against the final build of the template (or a srcdoc iframe that mirrors the SharePoint host). Every row below was re-run on the same final build that ships in this package.

| Suite | What it covers | Result on the final build |
|---|---|---|
| Suite: jump points | Jump bar visibility, 4 distinct camera presets, active pill, keys 1-4, typing digits in search does not jump, Reset View, reduced-motion snap, no overlap with folder chips | **18 / 18 pass**, 0 page errors |
| Suite: search scope | Inside a folder (Q1 Planning), search finds a file in a nested subfolder and a file in a sibling folder, selecting a result from a nested folder, sibling folder, deeper folder or the library root switches to the right folder and checks breadcrumb, folder state, gifts, anchored card, leader line and live link every time, the empty state message shows in the dropdown and banner, root search behaves as before | **75 checks pass**, 0 page errors |
| Suite: nested overflow | 23-file library (21 root, 1 in a folder, 1 in a nested subfolder): 20 gifts at root, sack shows 1 overflow file, each folder shows its own gift, library-wide search finds overflow and nested files without a false empty banner, sack open and close | **16 / 16 pass**, 0 page errors |
| Suite: sack click | Sack hover tip, card opens for 20-file and 32-file libraries, overflow rows open their file card, Esc and empty-sky click close the card | **24 / 24 pass**, 0 page errors |
| Suite: qa hardening | 5 scenarios: live binding, empty library, excluded HTML count, filters, refresh | **5 / 5 scenarios pass**, page errors empty in all 5 |
| Suite: v41 | Flat and nested library walk: root crates and gifts, open a folder, star topper, breadcrumb, Back signpost, nested folder gifts | **Run clean**: every walk step returned the expected folder and gifts, 0 console errors, 0 external requests |
| Suite: ux fixes | Hover tooltip, side search results, Office and PDF open links, drag does not select, Reset View state | **Run clean**: all checks returned expected values, 0 console errors, 0 external requests |
| Suite: srcdoc links | Open in new tab and Copy Link inside a SharePoint-style srcdoc iframe, for the live view HTML, the raw template, and the previous live copy | **3 / 3 cases pass** (correct title, folder, link, new-tab target, buttons enabled). Note: the raw-template case logs one setup-only error (a host helper script spliced in by the test runs outside SharePoint); the live-view cases log 0 errors |

### Live SharePoint validation (generic)

Validated on real multi-folder document libraries (not the sample Contoso set above):

- Nested folders and subfolders open as crates and show their own gifts under the tree.
- Uploading new files raised the live count (for example 20 to 23) and Refresh picked them up without leaving live mode.
- Root overflow used the per-folder sack (1 extra at root) while nested folders with few files showed gifts and a summary-only sack.
- Library-wide search found overflow and nested files without a false "No matching files" banner.
- All 4 camera jump points, Reset View, Sound, and the gift detail card (Open in new tab / Copy Link) worked on the live views.
- **All Documents** stayed the default view on every library that received the dashboard view.

## Template placeholders

Fill only these in the `ka-livedata-manifest` block:

| Placeholder | Value |
|---|---|
| `{{WEB_URL}}` (twice) | Absolute site URL, no trailing slash |
| `{{LIST_ID_DOCUMENTS}}` (twice) | Library list ID GUID, no braces |
| `{{LIBRARY_TITLE}}` | Library display title, JSON-escaped |
| `{{LIBRARY_SERVER_RELATIVE_URL}}` | Library root folder server-relative URL |

After filling, no `{{` placeholder may remain. Keep the manifest `select` field list unchanged. The view's own fields in step 5 use a separate, pinned list.

## Files in this skill

| Path | Role |
|---|---|
| `christmas-3d-dashboard-view/SKILL.md` | Copilot skill instructions (when to use, placeholders, steps) |
| `README.md` | This human guide |
| `christmas-3d-dashboard-view/templates/christmas-3d-dashboard-template.html` | Exact HTML template Copilot must copy |
| `assets/01-overview.png` | Overview screenshot |
| `assets/02-gift-card.png` | Gift detail card screenshot |
| `assets/03-sleigh-overflow-sack.png` | Sleigh and overflow sack screenshot |
| `assets/04-folders-view.png` | Folders jump point screenshot |
| `assets/preview.png` | Gallery thumbnail (same as the overview) |
| `assets/sample.json` | Gallery metadata |

## Non-negotiables (short)

- Copy the template exactly. Change only the five placeholders.
- Keep `ka-lib-manifest` for Babylon first. Never add a CDN.
- Never make the dashboard the default view unless the user asks.
- Never redesign the scene, drop the `[3D scene]` fallback, or fall back to sample data in live mode.

## SharePoint Skill

| Solution | Author(s) |
| --- | --- |
| christmas-3d-dashboard-view | Anand Vijayaragavan &#124; [GitHub](https://github.com/anandragav) &#124; [LinkedIn](https://www.linkedin.com/in/anand-vijayaragavan-89443012/) |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | December 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/christmas-3d-dashboard-view" />
