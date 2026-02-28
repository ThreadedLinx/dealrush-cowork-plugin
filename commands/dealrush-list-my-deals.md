---
name: dealrush-list-my-deals
description: List all deals in your DealRush portfolio with stage, industry, and key financials
disable-model-invocation: true
user-invocable: true
---

# List My Deals

Display a comprehensive overview of all deals in the user's DealRush portfolio, organized by stage.

---

## Step 1: Fetch All Deals

Call `listDeals()` with no stage filter to retrieve the full portfolio.

---

## Step 2: Group by Stage

Organize deals into groups following the deal lifecycle order:
1. Screening
2. IOI
3. LOI
4. Due Diligence
5. Negotiations
6. Closing
7. Closed

Only show stages that have at least one deal.

---

## Step 3: Build the Table

For each stage group, display a table with these columns:

| Deal Name | Industry | Price | EBITDA | Multiple | Last Updated |
|-----------|----------|-------|--------|----------|--------------|

### Price Column Logic (Price Hierarchy)

`listDeals()` only returns `asking_price`. This is the LEAST accurate price source. For deals that may have a PA (typically deals in Negotiations, Closing, or Closed stages), the accurate price is PA `enterprise_value_value`.

However, for a quick portfolio overview, use `asking_price` from `listDeals()` as the displayed price. This avoids N+1 API calls for a summary view.

**Format**: Currency with appropriate suffix ($XXM for millions, $XXK for thousands).

### Multiple Column
EBITDA Multiple = Price / EBITDA. Show as "Xx" format (e.g., "12.5x"). If EBITDA is null or zero, show "—".

### Last Updated
Show as relative time (e.g., "2 days ago", "3 hours ago") for recent updates, or date for older ones.

---

## Step 4: Summary Line

After all tables, include a summary:

**Portfolio Summary**: X deals total — Y Screening, Z Due Diligence, W Closed, ...

Only list stages that have deals.

---

## Output Format

Use clean markdown tables with stage headers as `### Stage Name` headings. Keep it scannable.

Example:

```
### Due Diligence (3 deals)

| Deal Name | Industry | Price | EBITDA | Multiple | Last Updated |
|-----------|----------|-------|--------|----------|--------------|
| Helios    | Software | $45M  | $8.2M  | 5.5x    | 2 hours ago  |
| ...       | ...      | ...   | ...    | ...      | ...          |

### Closed (5 deals)

| Deal Name | Industry | Price | EBITDA | Multiple | Last Updated |
|-----------|----------|-------|--------|----------|--------------|
| ...       | ...      | ...   | ...    | ...      | ...          |

**Portfolio Summary**: 8 deals total — 3 Due Diligence, 5 Closed
```

---

## Rules
- Do NOT call additional tools beyond `listDeals()` — this is a quick overview
- Always group by stage in lifecycle order
- Always format currency values with appropriate suffixes
- Column header is "Price" — never "Asking Price"
- If a deal has no EBITDA, show "—" for both EBITDA and Multiple columns
