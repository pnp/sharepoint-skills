# Site Data Model

This Copilot skill generates a self-contained HTML entity-relationship diagram (ERD) for SharePoint lists and document libraries on the current site.

![preview](./assets/preview.png)

## What you get

- User-created lists and libraries with custom columns and required-field markers.
- Relationships based on actual SharePoint lookup columns.
- A searchable, zoomable diagram with automatic layout and CSV export.
- Notes for unlinked lists and possible references that are not lookup columns.

The report is a schema snapshot; it does not read list items or make network requests from the generated HTML. Generate it again after the site's schema changes.

## Use

Ask Copilot to create a SharePoint site data model, ERD, schema diagram, or diagram of relationships between the site's lists and libraries.

By default, the generated `Site-Data-Model.html` is saved to the site's **Reports** library. If that library does not exist, the skill creates it. If the output file already exists, the skill asks before overwriting it.

## SharePoint Skill

| Solution | Author(s) |
| --- | --- |
| site-data-model | Dikesh Gandhi &#124; [GitHub](https://github.com/d-gandhi) &#124; [LinkedIn](https://www.linkedin.com/in/dikesh-gandhi-6489322a) |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | November 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/site-data-model" />