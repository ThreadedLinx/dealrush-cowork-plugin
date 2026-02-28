---
name: dealrush-compare
description: Side-by-side comparison of 2 deals — financial metrics, DD progress, document status
disable-model-invocation: true
user-invocable: true
argument-hint: "[deal name 1] vs [deal name 2]"
---

# Compare Deals

Generate a side-by-side comparison of two deals on financial metrics, DD progress, and document status.

**Input**: `$ARGUMENTS` — two deal names separated by "vs" or "and" (e.g., "Helios vs Nebula" or "Helios and Nebula").

---

## Step 1: Parse Deal Names

Split `$ARGUMENTS` on "vs" or "and" (case-insensitive) to extract two deal names. Trim whitespace.

If parsing fails or only one name is found, ask: "Please provide two deal names separated by 'vs' or 'and'. Example: `/dealrush-compare Helios vs Nebula`"

If `$ARGUMENTS` is empty, ask: "Which two deals would you like to compare? Example: `/dealrush-compare Helios vs Nebula`"

---

## Step 2: Fetch Both Deal Contexts

Call BOTH in parallel:
- `getDealContext(dealName: deal1)`
- `getDealContext(dealName: deal2)`

If either deal is not found, tell the user which one failed and suggest checking the name.

---

## Step 3: Fetch Comparison Data

Call `compareDeals(dealIds: [id1, id2])` for side-by-side snapshot metrics.

---

## Step 4: Build Comparison Table

### Overview

| Metric | [Deal 1 Name] | [Deal 2 Name] |
|--------|---------------|---------------|
| Stage | ... | ... |
| Industry | ... | ... |
| Transaction Type | ... | ... |
| Last Updated | ... | ... |

### Financial Comparison

| Metric | [Deal 1 Name] | [Deal 2 Name] |
|--------|---------------|---------------|
| Revenue | ... | ... |
| EBITDA | ... | ... |
| Price | ... | ... |
| EBITDA Multiple | ... | ... |

**Price Hierarchy**: For each deal independently, show the highest-priority price source:
1. PA `enterprise_value_value` — if PA exists (closed or active)
2. IC Memo `enterprise_value_value` — if no PA
3. `target_price` — if no PA or IC Memo EV
4. `asking_price` — fallback

Label the column "Price". Note the source in parentheses when comparing deals at different stages (e.g., "$45M (PA)" vs "$38M (asking)").

EBITDA Multiple = Price / EBITDA from the same deal's IC Memo `ttm_ebitda_value` (preferred) or deal `ebitda`.

### DD Progress

| Metric | [Deal 1 Name] | [Deal 2 Name] |
|--------|---------------|---------------|
| Findings (total) | ... | ... |
| Critical/High | ... | ... |
| Open Findings | ... | ... |
| Requests (completion %) | ... | ... |
| Tasks (total) | ... | ... |
| Overdue Tasks | ... | ... |

### Document Status

| Document | [Deal 1 Name] | [Deal 2 Name] |
|----------|---------------|---------------|
| CIM | ... | ... |
| IC Memo | ... | ... |
| PA | ... | ... |
| Model | ... | ... |
| DD Files | ... | ... |

### Key Differences

After the tables, highlight the 3-5 most significant differences between the deals. Focus on:
- Stage gap (one further along than the other)
- Financial divergence (price, multiples, revenue/EBITDA differences)
- DD risk (more critical findings, lower request completion)
- Document completeness

---

## Output Format

```
## Deal Comparison: Helios vs Nebula

### Overview
| Metric | Helios | Nebula |
|--------|--------|--------|
| Stage | Due Diligence | Negotiations |
| Industry | Software | Security |
| ... | ... | ... |

### Financial Comparison
| Metric | Helios | Nebula |
|--------|--------|--------|
| Revenue | $25M | $18M |
| EBITDA | $8.2M | $5.5M |
| Price | $45M (PA) | $38M (asking) |
| EBITDA Multiple | 5.5x | 6.9x |

### DD Progress
| Metric | Helios | Nebula |
|--------|--------|--------|
| ... | ... | ... |

### Key Differences
1. **Stage**: Nebula is further along (Negotiations vs Due Diligence)
2. **Valuation**: Helios has a confirmed PA price ($45M); Nebula still at asking price
3. **DD Risk**: Helios has 2 open critical findings vs 0 for Nebula
```

---

## Rules
- If `$ARGUMENTS` is empty or can't be parsed into 2 names, ask for clarification
- Always apply Price Hierarchy independently for each deal
- Note the price source in parentheses when deals use different price sources
- Humanize all enum values — never show raw database values
- Highlight differences, not just raw numbers — make the comparison actionable
- Format currency with appropriate suffixes ($XXM, $XXK)
