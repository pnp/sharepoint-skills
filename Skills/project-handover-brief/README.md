# Project Handover Brief

Generate a comprehensive, evidence-based project handover brief using SharePoint project documents and records.

The skill helps an incoming Project Manager understand the project's current situation, commitments, risks, dependencies, decisions, and immediate priorities.

![preview](./assets/preview.png)

## What you get

A structured project handover brief generated directly in chat, covering

- Executive Handover Summary — overall situation and critical continuity concerns.
- Project Overview — objectives, business context, scope, and deliverables.
- Transition Details — outgoing and incoming Project Managers, transition date, and acceptance status.
- Project Health — current status and alignment across available sources.
- Schedule and Financial Overview — baselines, forecasts, milestones, and financial concerns.
- Stakeholders and Governance — key roles, approvals, and governance information.
- RAID and Dependencies — open risks, assumptions, issues, and cross-project dependencies.
- Decisions and Actions — pending decisions and outstanding commitments with documented owners and due dates.
- First 30-Day Priorities — practical recommendations for the incoming Project Manager.
- Handover Gaps — missing, outdated, conflicting, or unverified information.

The skill distinguishes confirmed information, outdated information, missing information, and items requiring validation.

## Example use cases

- Prepare a handover when a Project Manager is leaving or changing responsibilities.
- Help an incoming Project Manager take ownership of an active project.
- Review an existing draft handover and identify missing information.
- Consolidate project information from multiple SharePoint documents and lists.
- Identify unresolved commitments, approvals, risks, and dependencies before a transition.

## Prerequisites

A SharePoint site with authorized access to relevant project information.

Recommended sources

- Project document library organized by Project ID.
- Project Charter and Scope Statement.
- Project Schedule and Budget.
- Latest Status Report.
- RAID Log.
- Existing handover or transition documents.
- Project Register list.
- Project Dependencies list.

The skill can work with incomplete documentation and will identify information that was not found in the reviewed sources.

## How to use

1. Open the SharePoint site where the skill is available.
2. Invoke Project Handover Brief.
3. Provide the Project ID when prompted.
4. Review the generated handover brief and its source references.
5. Validate outstanding gaps and transition requirements with the relevant stakeholders.

## Example prompt

```text
Generate a comprehensive Project Handover Brief for PRJ-002.

The transition is from Emily Wilson (outgoing Project Manager)
to David Chen (incoming Project Manager), effective 16-Nov-2026.

Review all available project documents, the Project Register
entry, and relevant Project Dependencies records.

Identify the current project situation, outstanding commitments,
open risks and issues, pending decisions, financial and schedule
concerns, and immediate priorities for the incoming Project Manager.

Pay particular attention to the existing draft handover document
and identify any gaps or information that still requires validation.

Generate the complete structured handover brief.
Do not modify any SharePoint content.
```

## SharePoint Skill

| Solution | Author(s) |
|---|---|
| project-handover-brief | Antonio Villarruel &#124; [GitHub](https://github.com/a-villarruel) |

## Version history

| Version | Date | Comments |
| --- | --- | --- |
| 1.0 | December 2026 | Initial Release |

## Disclaimer

**THIS CODE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

<img src="https://m365-visitor-stats.azurewebsites.net/sharepoint-skills/skills/project-handover-brief" />
