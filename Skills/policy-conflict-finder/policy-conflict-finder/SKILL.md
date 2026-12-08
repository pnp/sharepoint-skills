---
name: policy-conflict-finder
description: >-
  Reads all the policies, SOPs, handbooks, and guidelines in a SharePoint library and finds places where they contradict each other: different deadlines, amounts, limits, approvers, eligibility rules, or "must" versus "may" for the same topic. Quotes both conflicting statements with their sources, shows which document is newer, and saves a self-contained HTML conflict report. Strictly read-only. Use when the user says: - "find conflicting policies" - "check our policies for contradictions" - "are our SOPs consistent" - "which documents disagree with the travel policy" - "policy consistency check"
---

# Policy Conflict Finder

## Purpose

When one policy is updated, the related documents usually are not. The travel policy now says expense claims are due in 15 days, but the finance SOP still says 30, and the HR handbook still names the old approver. Staff follow whichever document they find first, and nobody notices the contradiction until an audit or a dispute.

This skill reads every policy-type document in a library, extracts the concrete rules each one states, groups rules that cover the same topic, and reports every place where two documents disagree. Each conflict quotes both statements exactly, names both sources, and shows which document is newer, so the owner can decide which one is right. Comparing across many documents at once is the point of this skill; it is not a single-document version compare.

It is strictly read-only. It never edits, moves, or deletes documents, never changes metadata, and never decides which document is correct. It writes only the final report.

## Trigger Phrases

Activate this skill when the user says any of the following (or close variations):

- "find conflicting policies" / "find contradictions in our policies"
- "check our policies / SOPs / handbooks for conflicts"
- "are our policies consistent" / "policy consistency check"
- "which documents disagree with <document>"
- "did we update everything after changing <policy>"

## Inputs & Scope

- **Library (default)** — the current document library or folder, including subfolders.
- **Named library, folder, or set of files** — if the user names them, scope to those.
- **Anchor document (optional)** — if the user names one document ("which documents disagree with the Travel Policy"), compare every other document against that one only, and list conflicts between other documents separately or not at all, as the user asked.
- **Topic focus (optional)** — if the user names a topic ("approvals", "leave", "expenses"), report only conflicts on that topic, but still read every document.

In scope: policies, procedures, SOPs, handbooks, standards, guidelines, and FAQs (.docx, .doc, .pdf with a text layer, .md, .txt, and SharePoint pages). Skip templates, forms, drafts clearly marked as drafts, and unrelated files, and report how many were skipped and why. If the library holds more than about 100 in-scope documents, say which folders were read fully and which were sampled.

## Required output (read first)

A run is complete only when the HTML conflict report has been **saved** (Step 6) and the reply uses the format in Step 7 with the report link. A plain chat summary is not a valid result. Do not call any built-in single-document "compare versions" tool; this skill compares **different documents** with each other, and does the comparison itself.

## Steps

### Step 1 — Resolve scope and list documents

Confirm the library or folder, anchor document, and topic focus. List every in-scope document with its name, link, last modified date, and, when stated in the document or its metadata, its version, effective date, and owner. Read the current version of each document only.

### Step 2 — Extract rules from each document

Read each document in full and extract every **concrete, checkable rule**: a statement that sets a number, amount, percentage, deadline, duration, limit, threshold, approver, responsible role, eligibility condition, or a requirement or permission ("must", "must not", "may", "is not allowed", "is required").

For each rule, record:

- **Topic** — a short normalized label, for example "Expense claim deadline", "International travel approver", "Domestic meal allowance".
- **Value** — the specific value or requirement ("15 days after return", "department head", "USD 50 per day", "must use the travel portal").
- **Conditions and scope** — who and what the rule applies to ("international travel", "employees and contractors", "relocation only").
- **Location** — the heading path or table row and column.
- **Quote** — the exact sentence or table cell, kept short.

Ignore general statements of intent ("travel should be cost-effective") that cannot conflict with anything specific. Treat different wording for the same idea as the same topic: "expense claims", "expense reports", and "reimbursement requests" with a submission deadline are one topic.

### Step 3 — Group and compare

Group rules from different documents that share a topic. Within each group, compare the values **only where the conditions and scope overlap**:

| Finding | When to use it |
|---|---|
| **Conflict** | Same topic, overlapping scope, incompatible values (15 days vs 30 days; department head vs line manager; "must" vs "may"; USD 50 vs USD 40) |
| **Possible conflict** | One document permits or requires something that another newer document on the same topic no longer mentions, or the scopes overlap only partly, or the wording is ambiguous |
| **Consistent** | Same topic, same value. Count these but do not list them individually |

Use **Conflict**, not Possible conflict, in these cases:

- Two documents set different thresholds or limits for the same permission or requirement ("premium economy for flights over 6 hours" versus "over 8 hours"). A reader in the gap between the values gets different answers.
- Two deadlines apply to the same items but count from different starting events ("15 days after returning" versus "30 days after the expense"). Note the different starting points in the practical effect.

Keep Possible conflict for real uncertainty about whether the scopes overlap, or for silence in one document.

Do **not** report a conflict when the scopes differ and both rules can be true at once, for example business class for relocation travel versus economy for standard business travel. If unsure whether scopes overlap, report it as a Possible conflict and say why.

### Step 4 — Add context for the owner

For each Conflict and Possible conflict:

- Show both (or all) statements side by side with document name, link, location, and exact quote.
- Mark which document is **newer**, using effective date, then version number, then last modified date, and say which of these was used. Do not state which one is correct; newer is a hint, not a ruling.
- Assign a **severity**:

| Severity | Criteria |
|---|---|
| **High** | Money (amounts, allowances, limits), deadlines, approvals and sign-off authority, legal, safety, security, or compliance requirements |
| **Medium** | Eligibility, scope of who the rule covers, process steps, required tools or channels |
| **Low** | Contact details, team or role names, minor procedural detail |

- Write one plain sentence on the practical effect, for example "An employee following the Finance SOP would submit claims 15 days late under the Travel Policy."

### Step 5 — Build a self-contained HTML report

Draft a single self-contained HTML file:

- No scripts. No external CSS, fonts, images, or other resources. Inline CSS only.
- A **summary band** with the library and scope, report date, documents read, documents skipped, rules extracted, and counts of Conflicts and Possible conflicts by severity, plus the count of Consistent topics.
- A **conflicts table** sorted by severity (High first), then topic. Columns: topic, severity, finding (Conflict or Possible conflict), statement A (document, location, quote), statement B (document, location, quote), newer document, practical effect. Use red for High, orange for Medium, and gray for Low.
- A **by-document view**: for each document, the number of conflicts it is involved in and the topics, so owners can see which documents most need updating.
- A **skipped and unreadable** section listing files that were not read and why.
- A **method and limitations** section: what counts as a rule, how topics were matched, how "newer" was decided, that the skill does not decide which document is correct, and that every finding must be checked against the source documents.

### Step 6 — Save the report

Save the HTML file to a **Policy Conflict Reports** folder in the same library, or another suitable document library on the current site.

- If the folder does not exist, create only that folder, and only when needed to save the report.
- Use a clear filename: `Policy-Conflict-Report-YYYY-MM-DD-HHMM.html`

Also save a JSON companion with the same name and a `.json` extension, so other tools (such as the Policy Conflict Board Copilot component) can act on the findings. Use exactly this shape, with one entry in `conflicts` for each Conflict and Possible conflict:

```json
{
  "library": "<library or folder path>",
  "generated": "<ISO 8601 date and time>",
  "documentsRead": 0,
  "documentsSkipped": 0,
  "rulesExtracted": 0,
  "consistentTopics": 0,
  "reportUrl": "<link to the HTML report>",
  "conflicts": [
    {
      "id": "<topic in lowercase with hyphens>",
      "topic": "<topic>",
      "severity": "High | Medium | Low",
      "finding": "Conflict | Possible conflict",
      "a": { "document": "<name>", "url": "<link>", "location": "<location>", "quote": "<exact quote>" },
      "b": { "document": "<name>", "url": "<link>", "location": "<location>", "quote": "<exact quote>" },
      "newer": "A | B | Unknown",
      "newerBasis": "<effective date, version, or last modified, with the value>",
      "effect": "<one-sentence practical effect>"
    }
  ]
}
```

### Step 7 — Respond to the user

After saving, reply with a compact Markdown summary and the report link:

```
# Policy conflict report complete

[Open the report](<link>)

- Documents read: <n> (skipped: <n>)
- Conflicts: <n> (High <n>, Medium <n>, Low <n>)
- Possible conflicts: <n>
- Consistent topics: <n>

Top conflicts:
- <topic>: <Doc A> says <value>; <Doc B> says <value>. Newer: <Doc>.
- ...
```

## Example

**User:** "Check the HR Policies library for conflicting policies."

**Agent response after processing:**

I read 12 documents (2 skipped: a blank template and a draft) and extracted 148 rules. I found 6 conflicts and 2 possible conflicts.

| Severity | Conflicts | Possible conflicts |
|---|---|---|
| High | 4 | 1 |
| Medium | 2 | 1 |
| Low | 0 | 0 |

Top conflicts:

- **Expense claim deadline (High):** Travel Policy 4.3 says within 15 days of returning; Finance Expense SOP 2.1 says within 30 days. Newer: Travel Policy (version 2.0, effective 18 November 2026).
- **International travel approver (High):** Travel Policy 5.1 says department head; Employee Handbook 6.2 says line manager. Newer: Travel Policy.
- **Domestic meal allowance (High):** Travel Policy says USD 50 per day; Finance Expense SOP table says USD 40. Newer: Travel Policy.

I saved the report to Policy Conflict Reports/Policy-Conflict-Report-2026-12-01-1015.html.

## Constraints

- Strictly read-only. Never modify, move, delete, or share any document, and never change metadata. The only write operations are saving the HTML and JSON report files and, if needed, creating the Policy Conflict Reports folder.
- Never invent a rule or a conflict. Every statement in the report must be an exact quote from a document that was read.
- Never decide which document is correct. Report the conflict, both sources, and which is newer; the owner decides.
- Do not report differences between rules whose scopes do not overlap as conflicts.
- If a document cannot be read (for example, an image-only PDF), list it as Unreadable. Do not guess its content.
- Do not give legal, HR, or compliance advice.
- Keep quotes short. Do not reproduce personal data, bank details, or credentials; replace them with "[personal data]".
- Keep the HTML fully self-contained: no scripts, no external assets, inline CSS only.
