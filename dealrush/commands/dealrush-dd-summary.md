---
name: dealrush-dd-summary
description: Quick due diligence progress report — findings, requests, tasks, and DD readiness assessment
disable-model-invocation: true
user-invocable: true
argument-hint: "[deal name]"
---

# DD Summary

Provide a focused due diligence progress report for a deal — findings, requests, tasks, velocity, and readiness assessment.

**Input**: `$ARGUMENTS` — the deal name (project name or business name).

---

## Step 1: Fetch Deal Context

Call `getDealContext(dealName: $ARGUMENTS)` to get the deal ID, snapshot with DD counts, and recent events.

If the deal is not found, tell the user: "I couldn't find a deal matching '[name]'. Try running `/dealrush-list-my-deals` to see all your deals."

---

## Step 2: Fetch DD Timeline

Call `getTimeline(dealId, actionTypes: ['finding_created', 'finding_resolved', 'request_added', 'request_resolved', 'task_created', 'task_status_changed'])` to get DD-specific activity.

---

## Step 3: Build the DD Summary

### Finding Breakdown

From snapshot `dd_summary`, build two views:

**By Severity**:
| Severity | Open | Resolved | Total |
|----------|------|----------|-------|
| Critical | X | X | X |
| High | X | X | X |
| Medium | X | X | X |
| Low | X | X | X |
| **Total** | **X** | **X** | **X** |

**By Category** (only categories with findings):
| Category | Count | Open |
|----------|-------|------|
| Financial | X | X |
| Legal | X | X |
| ... | ... | ... |

### Critical/High Findings (Explicit)

If there are any open critical or high findings, list them explicitly by title. This is the most important section — these are the blockers.

Format:
```
**CRITICAL** — [Finding Title]
**HIGH** — [Finding Title]
```

Note: The snapshot provides counts but not individual finding titles. If individual titles are not available in the snapshot data, note the count and severity level.

### Request Completion

- Total requests: X
- Completed: X (XX%)
- Outstanding: X
- Progress bar visualization: `[████████░░] 80%`

### Task Status

| Status | Count |
|--------|-------|
| Not Started | X |
| In Progress | X |
| Completed | X |
| **Overdue** | **X** |
| **Total** | **X** |

### DD Velocity

From the timeline events, calculate:
- Findings created in the last 7 days
- Findings resolved in the last 7 days
- Net finding rate (created - resolved per week)
- Requests completed in the last 7 days

Show trend: "Findings are being resolved faster than created" or "Finding backlog is growing".

### Readiness Assessment

Based on the data, provide a readiness flag:

- **READY** — No open critical findings, request completion > 90%, no overdue tasks
- **CAUTION** — Open high findings OR request completion 70-90% OR overdue tasks exist
- **NOT READY** — Open critical findings OR request completion < 70%

Display prominently with the flag and a one-line explanation.

---

## Output Format

```
## DD Summary: Helios Industries
*Stage: Due Diligence | Last Updated: 2 hours ago*

### Readiness: CAUTION
Open high-severity findings require attention. Request completion at 75%.

### Findings (12 total — 8 open, 4 resolved)

| Severity | Open | Resolved | Total |
|----------|------|----------|-------|
| Critical | 0 | 1 | 1 |
| High | 2 | 0 | 2 |
| Medium | 4 | 2 | 6 |
| Low | 2 | 1 | 3 |

**Open High-Severity Findings:**
- **HIGH** — Revenue recognition policy inconsistency
- **HIGH** — Customer concentration risk (top 3 = 65%)

### Requests
[████████░░] 75% — 15 of 20 completed

### Tasks
- Not Started: 2
- In Progress: 4
- Completed: 2
- **Overdue: 1**

### DD Velocity (Last 7 Days)
- Findings created: 3
- Findings resolved: 5
- Net: -2 (backlog shrinking)
- Requests completed: 4
```

---

## Rules
- If `$ARGUMENTS` is empty, ask: "Which deal would you like a DD summary for?"
- Always prominently flag open critical findings at the top
- Always include the readiness assessment
- Humanize all enum values — never show raw database values
- The readiness assessment is an AI judgment based on the data — be conservative (flag issues rather than ignore them)
