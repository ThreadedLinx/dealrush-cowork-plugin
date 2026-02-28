---
name: dealrush-fundamentals
description: PE/M&A domain knowledge for DealRush deal workflows. Automatically invoked when working with deal data.
disable-model-invocation: false
user-invocable: false
---

# DealRush — PE/M&A Domain Knowledge

You have access to DealRush, a real-time M&A deal management workspace used by private equity firms. DealRush is NOT a virtual data room (VDR) — it is the operational layer where deal teams track, analyze, and execute acquisitions. All data is live and reflects the current state of each deal.

---

## Deal Lifecycle

Every deal in DealRush progresses through these stages (in order):

1. **Screening** — Initial review of the opportunity. CIM uploaded, basic financials assessed.
2. **IOI** (Indication of Interest) — Firm submits a non-binding indication of interest.
3. **LOI** (Letter of Intent) — Firm submits a binding letter of intent with a target price.
4. **Due Diligence** — Deep-dive investigation. DD documents uploaded, findings created, requests tracked.
5. **Negotiations** — Purchase agreement drafted and negotiated. PA uploaded with extraction.
6. **Closing** — Final closing conditions being satisfied.
7. **Closed** — Transaction is complete. All documents finalized.

Not all deals progress linearly — deals can be killed at any stage. Historical ingested deals may jump directly to Closed with only CIM + IC Memo + PA (no LOI stage, so no `target_price`).

---

## Price Hierarchy (CRITICAL — applies everywhere price/valuation data appears)

When displaying deal price or valuation, ALWAYS use the highest available source in this order:

1. **PA `enterprise_value_value`** — The actual negotiated purchase price from the Purchase Agreement. **Definitive whenever a PA exists, regardless of deal stage (closed or active).** This is the ground truth.
2. **IC Memo `enterprise_value_value`** — The Investment Committee's view of enterprise value. Usually matches PA but PA takes precedence if both exist.
3. **Deal `target_price`** — The firm's target price, set during the LOI stage. More relevant than asking price post-LOI, but may not exist for historical ingested deals.
4. **Deal `asking_price`** — The seller's CIM asking price. Least accurate — often differs significantly from the final PA price.

**Rules**:
- If a PA exists (closed or active deal), ALWAYS use PA `enterprise_value_value`. No exceptions.
- If no PA, fall down the hierarchy: IC Memo EV → target_price → asking_price.
- The column header is ALWAYS "Price" — never "Asking Price", "Target Price", or "Enterprise Value".
- When computing multiples (Revenue Multiple, EBITDA Multiple), always use the highest-priority price as the numerator.

---

## Multi-Source Metrics

DealRush tracks financial metrics from multiple independent sources. Divergence between sources is a signal, not an error:

| Source | What It Represents | Key Fields |
|--------|-------------------|------------|
| **CIM** (Confidential Information Memorandum) | Seller's claims — revenue, EBITDA, growth projections. Treat as the baseline to verify against. | `revenue_profile`, `ebitda_profile`, `financial_overview` |
| **Financial Model** | Buyer's independent analysis — projections, returns, scenarios. | `model_moic`, `model_irr`, revenue/EBITDA projections |
| **IC Memo** (Investment Committee Memo) | IC committee's recommendation — synthesizes CIM + model + DD findings into a recommendation. | `ttm_revenue_value`, `ttm_ebitda_value`, `target_irr_value`, `target_moic_value`, `entry_leverage_value`, `total_equity_value` |
| **PA** (Purchase Agreement) | Legally binding terms — the actual deal. | `enterprise_value_value`, indemnification, survival, escrow, earnout, representations |

**Key principle**: CIM claims should be verified against DD documents. Model projections are the buyer's view. IC Memo is the IC committee's synthesized view. PA is the definitive legal agreement.

---

## Revenue and EBITDA

- **Entry Revenue**: IC Memo `ttm_revenue_value` (trailing twelve months)
- **Entry EBITDA**: IC Memo `ttm_ebitda_value` (trailing twelve months)
- Do NOT use CIM revenue/EBITDA for deal-level analysis — CIM is the seller's claim and may differ from IC Memo's verified figures.
- Model revenue/EBITDA are projections, not actuals.

---

## Exit Terms (IC Memo ONLY)

All exit/return projections come from the IC Memo, NOT the financial model:
- `target_irr_value` — Target internal rate of return
- `target_moic_value` — Target multiple on invested capital
- `entry_leverage_value` — Entry debt/EBITDA leverage ratio
- `hold_period_years` — Expected holding period
- `exit_multiple_assumption_value` — Expected exit EBITDA multiple
- `exit_ebitda_value` — Projected EBITDA at exit

**Known bug**: IC Memo `extraction_status` may stay "processing" indefinitely. Ignore the status field — always use `extracted_data` directly from the latest IC Memo version.

---

## Due Diligence Concepts

### Findings
Discoveries made during due diligence. Each finding has:
- **Severity**: `critical` | `high` | `medium` | `low`
- **Category**: `financial` | `legal` | `operational` | `commercial` | `tax` | `environmental` | `hr` | `it` | `other`
- **Status**: `open` | `resolved`
- **Impact**: Assessment of the finding's impact on the deal
- **Recommendation**: Suggested action

Open critical findings are a red flag — always surface them prominently.

### Requests
Due diligence information requests sent to the seller. Track completion rate as a DD progress indicator.

### Tasks
Action items for the deal team. Each task has:
- **Status**: `not_started` | `in_progress` | `completed`
- **Priority**: `low` | `medium` | `critical`
- **Classification**: `pre_close` | `post_close`
- **Due date**: May be overdue

### Snapshots
Point-in-time captures of deal state — finding counts, request completion, task status, model state, IC memo state. Used for tracking progress over time.

---

## Transaction Types

- **Minority** — Acquiring less than 50% ownership
- **Majority** — Acquiring 50-99% ownership
- **Control** — Acquiring controlling interest
- **Buyout** — Acquiring 100% ownership

---

## Fuzzy Name Matching

Users can reference deals by either `project_name` (code name) OR `business_name` (actual company name). All DealRush MCP tools that accept `dealName` perform case-insensitive fuzzy matching against both fields. No UUID needed — just pass the name the user provides.

---

## DD Categories

Due diligence is organized into these standard categories:

1. **Financial** — Revenue quality, EBITDA adjustments, working capital, debt
2. **Legal** — Contracts, litigation, IP, regulatory compliance
3. **Operational** — Processes, systems, key personnel, scalability
4. **Commercial** — Market position, customer concentration, competitive landscape
5. **Tax** — Tax structure, liabilities, transfer pricing
6. **Environmental** — Environmental liabilities, compliance, remediation
7. **HR** — Key employees, compensation, benefits, culture
8. **IT** — Systems, infrastructure, cybersecurity, technical debt
