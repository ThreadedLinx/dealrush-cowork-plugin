---
name: dealrush-deal-status
description: Get comprehensive status for a specific deal — financials, DD progress, recent activity, and team
disable-model-invocation: true
user-invocable: true
argument-hint: "[deal name — project name or business name]"
---

# Deal Status

Provide a comprehensive status briefing for a specific deal.

**Input**: `$ARGUMENTS` — the deal name (project name or business name). Fuzzy matching is supported.

---

## Step 1: Fetch Deal Context

Call `getDealContext(dealName: $ARGUMENTS)` to get the deal object, latest snapshot, and recent events.

If the deal is not found, tell the user: "I couldn't find a deal matching '[name]'. Try using the project name or business name, or run `/dealrush-list-my-deals` to see all your deals."

---

## Step 2: Build the Status Briefing

### Header

Display prominently:
- **Deal name** (project_name / business_name)
- **Stage** (humanized — e.g., "Due Diligence" not "due_diligence")
- **Transaction type** (if available)
- **Last updated** (relative time)

### Financial Overview Table

Build a multi-source financial comparison table:

| Metric | CIM | IC Memo | Model |
|--------|-----|---------|-------|
| Revenue | ... | ... | ... |
| EBITDA | ... | ... | ... |
| Price | ... | ... | — |
| Multiple | ... | ... | — |

**Price Hierarchy**: If a PA exists (check snapshot or deal data for PA extraction), show PA `enterprise_value_value` as the deal price. If no PA, show `target_price` if set, else `asking_price`. Label the column "Price" regardless of source. If multiple price sources exist, show the highest-priority one prominently and note others in parentheses.

Revenue/EBITDA sources:
- CIM: from deal's `annual_revenue` and `ebitda` fields, or CIM extraction
- IC Memo: from snapshot `ic_memo_state` — `ttm_revenue_value`, `ttm_ebitda_value`
- Model: from snapshot `model_state` if available

### DD Progress

From the snapshot's `dd_summary`:
- **Findings**: Total count, breakdown by severity (critical/high/medium/low), open vs resolved
- **Requests**: Completion % (resolved / total)
- **Tasks**: Count by status (not started, in progress, completed), overdue count

If there are open critical findings, flag them prominently: "**WARNING: X open critical findings**"

### Recent Activity

From `recentEvents` (up to 10 most recent):
- Show each event with: timestamp (relative), action type (humanized), brief description
- Humanize action types: `finding_created` → "Finding created", `stage_changed` → "Stage changed", etc.

### Team Members

If available in the deal object, list team members with their roles.

### Document Status

Summarize document availability from snapshot:
- CIM: uploaded? extraction status?
- IC Memo: uploaded? extraction status?
- PA: uploaded? extraction status?
- Model: uploaded? latest version?
- DD Documents: count of external documents

---

## Output Format

Use markdown headers and tables. Keep it professional and scannable. Example structure:

```
## Helios Industries — Due Diligence
*Enterprise SaaS Platform | Control Transaction | Updated 2 hours ago*

### Financial Overview
| Metric | CIM | IC Memo | Model |
|--------|-----|---------|-------|
| Revenue | $25M | $24.8M | $26M (proj) |
| EBITDA | $8.2M | $8.0M | $8.5M (proj) |
| Price | $45M (PA) | $44M | — |
| EBITDA Multiple | 5.5x | 5.5x | — |

### Due Diligence Progress
- **Findings**: 12 total (2 critical, 3 high, 5 medium, 2 low) — 4 resolved, 8 open
  - **WARNING: 2 open critical findings**
- **Requests**: 15/20 completed (75%)
- **Tasks**: 8 total — 2 not started, 4 in progress, 2 completed (1 overdue)

### Recent Activity
- *2 hours ago* — Finding created: "Revenue recognition policy inconsistency"
- *Yesterday* — Request resolved: "Customer concentration analysis"
- ...

### Documents
- CIM: Uploaded (extracted)
- IC Memo: Uploaded (extracted)
- PA: Uploaded (extracted)
- Model: v3 (latest)
- DD Files: 12 documents
```

---

## Rules
- If `$ARGUMENTS` is empty, ask: "Which deal would you like a status update for? Provide the project name or business name."
- Always apply the Price Hierarchy — PA EV takes precedence when available
- Always humanize enum values (stages, action types, statuses) — never show raw database values
- Always prominently flag open critical findings
- Format currency with appropriate suffixes ($XXM, $XXK)
