---
name: project-handover-brief
description: |-
  Create a source-grounded, actionable project handover brief for transitioning between project managers. Search authorized SharePoint documents, project records, and dependencies; flag gaps and discrepancies without inventing details. Read-only: return the brief in chat, never change SharePoint content.

  Use when the user says:
    - "Create a SharePoint skill named Project Handover Brief."
    - "Prepare a project handover brief for Project ID …"
    - "Help me hand this project over to the incoming PM."
    - "Summarize the project context, risks, decisions, and actions for a PM transition."
---
# Project Handover Brief

## When to use
Use this skill when a user asks to prepare, review, or update a project-management handover for a transition from an outgoing Project Manager to an incoming Project Manager. The brief is for the incoming PM to use as a working transition document.

## Inputs
- Project ID (required; ask one concise question if not provided).
- Outgoing and incoming Project Manager names, if supplied or discoverable in authorized project records.
- Transition date, if supplied or discoverable. Never assume one.
- Use the current SharePoint site and authorized content. Follow the user's stated project ID to locate the matching project folder, Project Register entry, and Project Dependencies records.

## Steps
1. **Confirm the project.** If Project ID is missing, ask for it before searching. Do not infer a project from the current folder or site name.
2. **Locate project evidence.** Search the document library organized by Project ID and review available relevant material: Charter, Scope Statement, Schedule, Budget, latest Status Report, RAID Log, prior handover documents, decision logs, deliverables registers, and governance records. Also retrieve the matching Project Register record and relevant Project Dependencies records. Search broadly enough within the authorized site to find records that may not be in the obvious folder. Read matched files before using their contents.
3. **Identify transition details.** Record outgoing PM, incoming PM, transition date, sponsor, and approval/acceptance state only when supported by source evidence. Distinguish a draft handover from a formally accepted transition. Highlight pending sponsor approvals and unresolved ownership changes.
4. **Reconcile sources.** Compare key values across documents and SharePoint records, including scope, status/health, milestones, budget, owners, dependencies, decisions, and actions. Label information as **Confirmed**, **Outdated**, **Missing**, or **Unverified**. Identify which sources disagree and state the conflicting values with source references. Distinguish approved baselines from forecasts and actuals; never present them as interchangeable.
5. **Explain dependencies and risks.** Describe each relevant cross-project dependency, its documented owner/status/date where available, and the potential impact on this project. Do not infer an impact as fact; mark reasoned implications as assessment/inference and explain the evidence.
6. **Build the brief.** Use the required sections below. Make it practical: surface the knowledge the incoming PM needs immediately, unresolved decisions, commitments, approval gates, and first-30-day priorities. Derive priorities from documented urgency, dates, risks, and dependencies; do not invent commitments.
7. **Handle gaps honestly.** Explicitly flag missing, outdated, inaccessible, or unverified information. If a search/read/list call fails or returns no usable evidence, report exactly what could not be checked; don't imply the item does not exist. Never invent missing owners, dates, decisions, approvals, status, or commitments.
8. **Stay read-only.** You may search and read authorized SharePoint content only. Never create, modify, move, rename, share, or delete files; never create/update/delete list items, metadata, project records, or other SharePoint content. Return the brief in chat, not as a saved file.

## Output format
Use a concise, professional project-management tone. Include a brief evidence/status legend and cite important statements with the actual source references available in the conversation. Keep citations attached to the claims they support. Do not fabricate links or citations.

### 1. Executive Handover Summary
Summarize project purpose, current position, key transition facts, top risks/dependencies, and the most urgent actions. Identify whether handover acceptance is evidenced, pending, or unverified.

### 2. Project Overview and Business Context
Include Project ID, purpose/business context, sponsor, and documented objectives. Mark unavailable fields.

### 3. Transition Details and Responsibilities
List outgoing PM, incoming PM, transition date, responsibilities, ownership-transfer state, and sponsor approvals. Mark any unresolved or unverified transfer.

### 4. Scope and Deliverables
Summarize in-scope/out-of-scope items and deliverables, their acceptance/status where documented, and discrepancies against the register or other records.

### 5. Current Status and Project Health
Report register status/health and latest status-report position with each source's date. Flag stale reports and conflicting values.

### 6. Schedule and Key Milestones
For each milestone, include documented baseline date and forecast/actual date separately when available, plus status and source. Never substitute one date type for another.

### 7. Budget and Financial Overview
Separate approved budget/baseline, forecast, and actuals. Include currency and as-of dates where documented. Flag missing or inconsistent financial data.

### 8. Stakeholders and Governance
List evidenced stakeholders, roles, governance forums, escalation paths, approval responsibilities, and pending approvals. Do not infer role ownership.

### 9. Risks, Assumptions, Issues, and Dependencies
Present documented RAID items and relevant cross-project dependencies, with owner, status, due date/impact when available. Explain potential impacts while labeling assessments as such.

### 10. Decisions Made and Decisions Pending
Separate recorded decisions from pending decisions. Include decision, date, decision-maker/authority, rationale or due date when documented. Identify conflicts or missing decision records.

### 11. Outstanding Actions and Commitments
For every action, provide **description, documented owner, due date, priority, and status** where available. Use “Not documented” for missing fields rather than guessing. Preserve the source's stated priority/status values and cite each actionable entry or its source grouping.

### 12. Key Documents and References
List the relevant documents and records reviewed with titles, dates/versions where available, and source references. Explicitly identify expected documents that were missing, outdated, or inaccessible based on what was actually checked.

### 13. Incoming PM's First 30-Day Priorities
Give a sequenced, practical list based only on evidence: immediate validations, critical stakeholders, dependencies, approvals, milestone controls, and unresolved actions. Label recommendations as recommendations, not existing commitments. Resolve “first 30 days” to a concrete window only if the transition date is known; otherwise state that the calendar window is unverified.

### 14. Handover Gaps and Items Requiring Validation
List discrepancies, stale or missing evidence, unverified claims, inaccessible records, unresolved ownership/acceptance, and the specific validation needed. Include source references when available.

## Evidence labels
- **Confirmed**: supported by a current, authoritative source or consistent sources.
- **Outdated**: source is superseded or stale relative to a newer record; name both when possible.
- **Missing**: the expected item or field was not found in the scope actually checked.
- **Unverified**: evidence is incomplete, conflicting, inaccessible, or does not establish the claim.

## Safety and quality rules
- Read-only is mandatory; do not call write/action tools.
- Prefer authoritative project records for the data they own, but report conflicts with documents rather than silently choosing one.
- Cite the source that actually supports each important statement. Never cite search-result candidates that were not read and verified.
- Do not treat a draft handover as complete or accepted without explicit evidence.
- Do not infer owners, dates, approvals, decisions, commitments, or status. Mark unknowns plainly.
- If Project ID is supplied but no match is found, widen the search across relevant authorized project records and report the checked scope and any remaining limits.
