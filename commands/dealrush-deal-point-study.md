---
name: dealrush-deal-point-study
description: Generate a comprehensive Deal Point Study across all closed deals — legal terms, financial terms, exit projections, and market comparison. Produces a downloadable PPTX presentation.
disable-model-invocation: true
user-invocable: true
---

# Deal Point Study

Generate a comprehensive 16-slide PPTX Deal Point Study across ALL closed deals in the portfolio. This is a firm-wide deliverable — accuracy is paramount.

**No arguments** — this command always generates the full study across all closed deals. If users want analysis of a specific clause, they can ask Claude naturally.

**Scope**: Closed deals only (`stage: 'closed'`). Deals still in negotiation with uploaded PAs are excluded — the study reflects executed transactions only.

---

## Data Collection

### Step 1: Get All Closed Deals

Call `listDeals(stage: 'closed')` to get all closed deals.

If no closed deals are found, tell the user: "No closed deals found in your portfolio. The Deal Point Study analyzes completed transactions only."

Tell the user: "Found X closed deals. Collecting PA, IC Memo, and verification data for each deal..."

### Step 2: Collect Data for Each Deal

For EACH closed deal, call these tools (parallelize across deals where possible):

1. `getDealContext(dealId)` — Deal info + snapshot + `target_price`
2. `summarizeContract(dealId, 'pa', 'detailed')` — Complete PA extraction data (~120 fields)
3. `summarizeContract(dealId, 'ic_memo', 'detailed')` — IC Memo extraction (returns, financing, exit metrics)
4. `readDocument(dealId, 'pa')` — Signed URL for raw PA (for verification)
5. `readDocument(dealId, 'ic_memo')` — Signed URL for raw IC Memo (for verification)

### Step 3: Cross-Reference Against Raw Documents

**CRITICAL — accuracy over speed. This is a firm-wide deliverable.**

For each deal, download and parse the raw PA and raw IC Memo in the Python sandbox. Cross-reference ALL critical numerical fields:

**PA verification (raw PA takes precedence on any discrepancy)**:
- Enterprise value / purchase price
- Indemnification cap (% of deal)
- General survival period (months)
- Fundamental survival period (months)
- Basket threshold (% of deal)
- Escrow amount (% of deal)
- Earnout percentage and terms
- Working capital collar
- Rollover equity %
- Non-compete period (months)
- Non-solicit period (months)

**IC Memo verification (raw IC Memo takes precedence on any discrepancy)**:
- Target IRR
- Target MOIC
- Entry leverage
- Hold period
- Exit multiple assumption
- Entry revenue (TTM)
- Entry EBITDA (TTM)
- Total equity
- Exit EBITDA

If a raw document cannot be downloaded or parsed, use the extracted data but note which deals were not verified.

### Step 4: Aggregate Data

Compile all verified data across deals. Compute:
- Averages (numerical fields)
- Modes (categorical fields like basket type, sandbagging stance)
- Ranges (min-max for key metrics)
- Totals (equity, revenue, EBITDA)

---

## Data Source Mappings

### Price / Enterprise Value (Price Hierarchy)

ALWAYS use PA `enterprise_value_value` for closed deals — this is the actual negotiated purchase price and the definitive source. The hierarchy:
1. PA `enterprise_value_value` — **Definitive for closed deals. Always available.**
2. IC Memo `enterprise_value_value` — Backup if PA extraction failed
3. Deal `target_price` — May not exist for historical ingested deals
4. Deal `asking_price` — Least accurate, last resort

### Revenue & EBITDA

- **Entry Revenue**: IC Memo `ttm_revenue_value` (NOT CIM, NOT model)
- **Entry EBITDA**: IC Memo `ttm_ebitda_value` (NOT CIM, NOT model)
- **Exit EBITDA**: IC Memo `exit_ebitda_value`
- **Exit Revenue**: Compute: `ttm_revenue_value * (1 + revenue_growth_assumption_pct) ^ hold_period_years`. If growth rate unavailable, show "N/A".

### Multiples

- **Revenue Multiple**: PA `enterprise_value_value` / IC Memo `ttm_revenue_value`
- **EBITDA Multiple**: PA `enterprise_value_value` / IC Memo `ttm_ebitda_value`
- Cross-check: IC Memo `entry_multiple_value` should approximately match the computed EBITDA Multiple.

### Legal Terms (PA extraction)

All from PA `extracted_data`:
- `indemnification.cap.pct_of_deal` — Indemnification cap as % of EV
- `survival.general_months` — General representation survival period
- `survival.fundamental_months` — Fundamental representation survival period
- `basket.type` — Deductible or Tipping
- `basket.pct_of_deal` — Basket threshold as % of EV
- `materiality_scrape` — Yes/No/Partial
- `knowledge_definition` — Actual/Constructive/Should Have Known
- `sandbagging` — Pro-Sandbagging/Anti-Sandbagging/Silent
- `fundamental_reps` — Scope description
- `has_rw_insurance` — Yes/No
- `rw_insurance_retention` — Retention amount or %
- `escrow.pct_of_deal` — Escrow as % of EV
- `non_compete.months` — Non-compete period
- `non_solicit_employees_months` — Non-solicit period
- `mae_standard_raw` — MAE definition description
- `earnout` — Earnout details (%, term, metric)
- `working_capital.collar` — WC collar details
- `rollover_equity.pct` — Rollover equity %

### Exit Terms (IC Memo ONLY — NOT model)

All from IC Memo `extracted_data` (latest or accepted version):
- `target_irr_value` — Target IRR
- `target_moic_value` — Target MOIC
- `entry_leverage_value` — Entry debt/EBITDA leverage
- `hold_period_years` — Expected hold period
- `exit_multiple_assumption_value` — Expected exit EBITDA multiple
- `exit_ebitda_value` — Projected exit EBITDA

**Known bug**: IC Memo `extraction_status` may stay "processing" indefinitely. IGNORE the status — always use `extracted_data` from the latest version.

---

## PPTX Generation

Use `python-pptx` in the Python sandbox to generate a 16-slide presentation.

### Global Styling

- **Slide dimensions**: Widescreen 16:9 (13.333" x 7.5")
- **Background**: White (#FFFFFF) for content slides
- **Header bars**: Black (#000000) background with white text
- **Column headers**: Black (#000000) background, gold (#C5A74E) text
- **AVERAGE / YOUR AVG rows**: Gold/tan (#C5A74E or #D4B87A) background, black bold text
- **Body text**: Black (#000000) on white
- **Accent text**: Gold (#C5A74E) for section labels, gold underlines, firm name on cover
- **Font**: Calibri (primary), bold for headers
- **NEVER use purple or blue anywhere**
- **Footer** (every slide except cover): "DEAL RUSH | Deal Point Study | [Firm Name] | CONFIDENTIAL"
- **Superscript footnote numbers** (e.g., ¹²³) on column headers where definitions apply

### Slide 1 — Cover Page

- **Black background** for the entire slide
- **DealRush logo** top-left (if available, otherwise "DEAL RUSH" in white with gold accent)
- **"DEAL POINT STUDY"** — large white bold text, centered, with gold underline
- **No sector subtitle** — study spans all closed deals regardless of sector
- **"Prepared Exclusively for"** — small gray text
- **[Firm Name]** — large white bold text (from database `firms` table via deal context)
- **Bottom bar** — gold (#C5A74E) background with 4 KPI cells:
  - Report Date: [Current Month Year]
  - Deals Analyzed: [count]
  - Total Equity: $[sum of `total_equity_value`]
  - Avg Target IRR: [average of `target_irr_value`]%

### Slide 2 — Section 1: Executive Summary

- **"Executive Summary"** header on black bar
- **Narrative paragraph** — 2-3 sentences summarizing the portfolio (deal count, total equity, avg multiples, industry mix)
- **"Key Insights from Your Portfolio"** subheader with 4 auto-generated bullet points highlighting the most notable patterns:
  - Highest/lowest multiple deals
  - Industry concentration
  - Common legal structures
  - Return expectations vs market
- **4 KPI cards** in a row:
  - Avg EBITDA Multiple: [X.Xx]
  - Avg Target IRR: [XX%]
  - Avg Target MOIC: [X.Xx]
  - Avg Equity Check: $[XXM]

### Slide 3 — Portfolio Overview

- **"Portfolio Overview"** header on black bar
- **Table**:

| Project | Description | Sector | Close | Rev. Mult. | EBITDA Mult. | Equity | Target IRR |
|---------|-------------|--------|-------|------------|--------------|--------|------------|
| [Name] | [business desc] | [industry] | [Q/Year] | [X.Xx] | [X.Xx] | $[XXM] | [XX%] |
| ... | ... | ... | ... | ... | ... | ... | ... |
| **AVERAGE** | **—** | **—** | **—** | **[X.Xx]** | **[X.Xx]** | **$[XXM]** | **[XX%]** |

- Column headers: black background, gold text
- AVERAGE row: gold/tan background, black bold text
- Multiples computed using Price Hierarchy: PA `enterprise_value_value` / IC Memo TTM figures

### Slide 4 — Section 2: Legal Terms Analysis (Section Divider)

- **Black background**
- **"SECTION 2"** — small gold text
- **"Legal Terms Analysis"** — large white bold text
- **Subsections listed**:
  - 2.1 Indemnification & Survival Terms
  - 2.2 Representation & Warranty Terms
  - 2.3 Risk Mitigation & Covenants

### Slide 5 — 2.1 Indemnification & Survival Terms

- **"2.1 Indemnification & Survival Terms"** header
- **Table**:

| Project | Indemn. Cap¹ | Gen. Surv.² | Fund. Surv.³ | Basket Type⁴ | Basket %⁵ |
|---------|-------------|-------------|--------------|-------------|----------|
| [Name] | [XX%] | [XX mo] | [XX mo] | [Deductible/Tipping] | [X.XX%] |
| ... | ... | ... | ... | ... | ... |
| **YOUR AVG** | **[XX%]** | **[XX mo]** | **[XX mo]** | **[Mode]** | **[X.XX%]** |

- **Footnotes** at bottom of slide:
  - ¹ Indemnification Cap: Max seller liability as % of EV
  - ² General Survival: Claim period for non-fundamental reps
  - ³ Fundamental Survival: Claim period for fundamental reps
  - ⁴ Basket Type: Deductible (excess only) vs Tipping (from $1)
  - ⁵ Basket %: Min losses before claims allowed

### Slide 6 — 2.2 Representation & Warranty Terms

- **"2.2 Representation & Warranty Terms"** header
- **Table**:

| Project | Mat. Scrape⁶ | Knowledge Qual.⁷ | Rep Scope⁸ | Sandbagging⁹ | Fund. Reps¹⁰ |
|---------|-------------|-----------------|-----------|-------------|-------------|
| [Name] | [Yes/No/Partial] | [Actual/Constructive] | [Standard/Broad] | [Pro/Anti/Silent] | [Standard/Broad] |
| ... | ... | ... | ... | ... | ... |
| **MODE** | **[mode]** | **[mode]** | **[mode]** | **[mode]** | **[mode]** |

- Summary row uses MODE (most common value) since these are categorical
- **Footnotes**:
  - ⁶ Materiality Scrape: Whether materiality qualifiers are removed for indemnification calculations
  - ⁷ Knowledge Qualifier: Standard for knowledge-qualified representations
  - ⁸ Rep Scope: Breadth of seller's representations
  - ⁹ Sandbagging: Buyer's right to claim for known issues
  - ¹⁰ Fundamental Reps: Scope of fundamental representations

### Slide 7 — 2.3 Risk Mitigation & Restrictive Covenants

- **"2.3 Risk Mitigation & Restrictive Covenants"** header
- **Table**:

| Project | R&W Ins.¹¹ | Retention¹² | Escrow¹³ | Non-Comp¹⁵ | Non-Sol.¹⁶ | MAE¹⁷ |
|---------|-----------|-----------|--------|----------|----------|------|
| [Name] | [Yes/No] | [$XM / X%] | [X%] | [XX mo] | [XX mo] | [Standard/Modified] |
| ... | ... | ... | ... | ... | ... | ... |
| **AVG/MODE** | **[X%]** | **[avg]** | **[avg%]** | **[avg mo]** | **[avg mo]** | **[mode]** |

- Use AVG for numerical fields, MODE for categorical
- **Footnotes**:
  - ¹¹ R&W Insurance: Whether rep & warranty insurance was obtained
  - ¹² Retention: R&W insurance retention amount
  - ¹³ Escrow: Escrow holdback as % of EV
  - ¹⁵ Non-Compete: Non-compete period in months
  - ¹⁶ Non-Solicitation: Employee non-solicitation period in months
  - ¹⁷ MAE: Material Adverse Effect clause type

### Slide 8 — Section 3: Financial Terms Analysis (Section Divider)

- **Black background**
- **"SECTION 3"** — small gold text
- **"Financial Terms Analysis"** — large white bold text
- **Subsections listed**:
  - 3.1 Valuation Metrics
  - 3.2 Purchase Price Mechanics

### Slide 9 — 3.1 Valuation Metrics

- **"3.1 Valuation Metrics"** header
- **Table**:

| Project | Rev. Mult.¹⁸ | EBITDA Mult.¹⁹ | Entry Rev. | Entry EBITDA | Equity |
|---------|-------------|----------------|------------|--------------|--------|
| [Name] | [X.Xx] | [X.Xx] | $[XXM] | $[XXM] | $[XXM] |
| ... | ... | ... | ... | ... | ... |
| **AVERAGE** | **[X.Xx]** | **[X.Xx]** | **$[XXM]** | **$[XXM]** | **$[XXM]** |

- **Data sources**:
  - Rev. Mult. = PA `enterprise_value_value` / IC Memo `ttm_revenue_value`
  - EBITDA Mult. = PA `enterprise_value_value` / IC Memo `ttm_ebitda_value`
  - Entry Rev. = IC Memo `ttm_revenue_value`
  - Entry EBITDA = IC Memo `ttm_ebitda_value`
  - Equity = IC Memo `total_equity_value`
- Cross-check: IC Memo `entry_multiple_value` should approximately match EBITDA Mult.
- **Footnotes**:
  - ¹⁸ Revenue Multiple: Enterprise Value / TTM Revenue
  - ¹⁹ EBITDA Multiple: Enterprise Value / TTM EBITDA

### Slide 10 — 3.2 Purchase Price Mechanics

- **"3.2 Purchase Price Mechanics"** header
- **Table**:

| Project | Earnout²⁰ | E/O Term | E/O Metric | Holdback²¹ | WC Collar²² | Rollover²³ |
|---------|----------|---------|-----------|----------|-----------|----------|
| [Name] | [X% / None] | [X yr] | [Revenue/EBITDA] | [X%] | [±$XM] | [X%] |
| ... | ... | ... | ... | ... | ... | ... |
| **AVERAGE** | **[X%]** | **[X yr]** | **—** | **[X%]** | **[avg]** | **[X%]** |

- **Data source**: PA `extracted_data` → `earnout`, `working_capital.collar`, `rollover_equity.pct`, `escrow.pct_of_deal`
- **Footnotes**:
  - ²⁰ Earnout: Contingent payment as % of deal value
  - ²¹ Holdback: Escrow/holdback as % of purchase price
  - ²² WC Collar: Working capital adjustment collar range
  - ²³ Rollover Equity: Seller's equity rolled into the acquiring entity

### Slide 11 — Section 4: Projected Exit Terms (Section Divider)

- **Black background**
- **"SECTION 4"** — small gold text
- **"Projected Exit Terms"** — large white bold text
- **Subsections listed**:
  - 4.1 Return Expectations & Capital Structure
  - 4.2 Value Creation Projections

### Slide 12 — 4.1 Return Expectations & Capital Structure

- **"4.1 Return Expectations & Capital Structure"** header
- **Table**:

| Project | Target IRR²⁵ | Target MOIC²⁶ | Entry Lev.²⁷ | Hold Period²⁸ | Exit Mult.²⁹ |
|---------|-------------|-------------|------------|-------------|-------------|
| [Name] | [XX%] | [X.Xx] | [X.Xx] | [X yr] | [X.Xx] |
| ... | ... | ... | ... | ... | ... |
| **AVERAGE** | **[XX%]** | **[X.Xx]** | **[X.Xx]** | **[X yr]** | **[X.Xx]** |

- **Data source**: IC Memo ONLY (latest or accepted version, IGNORE `extraction_status` bug):
  - `target_irr_value`
  - `target_moic_value`
  - `entry_leverage_value`
  - `hold_period_years`
  - `exit_multiple_assumption_value`
- **Footnotes**:
  - ²⁵ Target IRR: Expected annualized return over the hold period
  - ²⁶ Target MOIC: Expected total return multiple on invested capital
  - ²⁷ Entry Leverage: Debt/EBITDA ratio at acquisition
  - ²⁸ Hold Period: Expected years from acquisition to exit
  - ²⁹ Exit Multiple: Expected EBITDA multiple at exit

### Slide 13 — 4.2 Value Creation Projections

- **"4.2 Value Creation Projections"** header
- **Table**:

| Project | Entry Rev. | Exit Rev. | Entry EBITDA | Exit EBITDA |
|---------|-----------|----------|-------------|------------|
| [Name] | $[XXM] | $[XXM] | $[XXM] | $[XXM] |
| ... | ... | ... | ... | ... |
| **TOTAL** | **$[XXM]** | **$[XXM]** | **$[XXM]** | **$[XXM]** |

- **Data sources**:
  - Entry Rev. = IC Memo `ttm_revenue_value`
  - Entry EBITDA = IC Memo `ttm_ebitda_value`
  - Exit EBITDA = IC Memo `exit_ebitda_value`
  - Exit Rev. = `ttm_revenue_value * (1 + revenue_growth_assumption_pct) ^ hold_period_years`
    - If `revenue_growth_assumption_pct` is unavailable, show "N/A"
- Summary row shows TOTAL (sum), not average — represents aggregate portfolio value creation

### Slide 14 — Section 5: Market Comparison

- **"SECTION 5: Market Comparison"** header on black bar
- **Three side-by-side comparison tables**:

**5.1 Legal Terms**:

| Metric | Your Firm | Market |
|--------|-----------|--------|
| Indemn. Cap (% EV) | [firm avg] | 12.5% |
| Gen. Rep Survival (Mo) | [firm avg] | 18 |
| Fund. Rep Survival (Mo) | [firm avg] | 72 |
| Basket Threshold (%) | [firm avg] | 0.75% |
| Escrow Amount (%) | [firm avg] | 6% |
| R&W Insurance | [firm %] | 71% |

**5.2 Financial Terms**:

| Metric | Your Firm | Market |
|--------|-----------|--------|
| Revenue Multiple | [firm avg] | 3x |
| EBITDA Multiple | [firm avg] | 11.5x |
| Earnout (% Deal) | [firm avg] | 14% |
| Holdback (%) | [firm avg] | 9% |
| WC Collar (%) | [firm avg] | 7% |
| Rollover Equity (%) | [firm avg] | 10% |

**5.3 Exit Projections**:

| Metric | Your Firm | Market |
|--------|-----------|--------|
| Target IRR | [firm avg] | 25% |
| Target MOIC | [firm avg] | 2.7x |
| Entry Leverage | [firm avg] | 3.2x |
| Hold Period (Yr) | [firm avg] | 5 |
| Exit Multiple | [firm avg] | 13.5x |

- **Your Firm** column: gold/tan background, bold values
- **Market** column: regular values
- **Market benchmarks source**: ABA 2025 Private Target Deal Points Study (139 deals) + SRS Acquiom 2025 Deal Terms Study (2,200+ deals)
- **Footnote (italicized)**: "This section compares your firm's average positions against market benchmarks. Once DealRush aggregates sufficient transaction volume, benchmarks will reflect actual anonymized deal data."

### Static Market Benchmarks (embed these values)

From ABA 2025 Private Target Deal Points Study + SRS Acquiom 2025 Deal Terms Study:

```
LEGAL TERMS:
  Indemnification Cap: 12.5% of EV
  General Rep Survival: 18 months
  Fundamental Rep Survival: 72 months
  Basket Threshold: 0.75%
  Escrow Amount: 6%
  R&W Insurance Adoption: 71%

FINANCIAL TERMS:
  Revenue Multiple: 3x
  EBITDA Multiple: 11.5x
  Earnout (% of deals): 14%
  Holdback: 9%
  WC Collar: 7%
  Rollover Equity: 10%

EXIT PROJECTIONS:
  Target IRR: 25%
  Target MOIC: 2.7x
  Entry Leverage: 3.2x
  Hold Period: 5 years
  Exit Multiple: 13.5x
```

### Slide 15 — Appendix A: Term Definitions Glossary (Legal Terms)

- **"Appendix A: Term Definitions Glossary — Legal Terms"** header
- Two-column layout: Term | Definition

| Term | Definition |
|------|-----------|
| Indemnification Cap | Maximum amount of post-closing losses the seller is obligated to compensate. Typically expressed as a percentage of enterprise value. |
| General Survival | The period after closing during which the buyer can bring indemnification claims for breaches of non-fundamental representations and warranties. |
| Fundamental Survival | The extended period after closing for claims related to fundamental representations (e.g., organization, authorization, capitalization, title to assets, tax). |
| Basket Type | The mechanism governing when indemnification claims become payable. "Deductible" means only losses exceeding the basket are payable. "Tipping" means once the basket is exceeded, all losses from the first dollar are payable. |
| Materiality Scrape | Whether materiality qualifiers embedded in representations are disregarded when calculating losses for indemnification purposes. |
| Knowledge Qualifier | The standard applied to determine what the seller "knew" for purposes of knowledge-qualified representations. "Actual" = what they actually knew. "Constructive" = what they should have known with reasonable inquiry. |
| Sandbagging | Whether the buyer can recover for breaches it knew about before closing. "Pro-sandbagging" allows it. "Anti-sandbagging" prohibits it. "Silent" means the agreement doesn't address it. |
| R&W Insurance | Representation and warranty insurance — a third-party insurance policy that covers losses from breaches of seller's reps and warranties, reducing the buyer's reliance on seller indemnification. |
| MAE (Material Adverse Effect) | A clause defining what constitutes a material adverse change in the target business that could allow a party to terminate the agreement before closing. |

### Slide 16 — Appendix A: Term Definitions Glossary (Financial & Exit Terms)

- **"Appendix A: Term Definitions Glossary — Financial & Exit Terms"** header
- Two-column layout: Term | Definition

| Term | Definition |
|------|-----------|
| Revenue Multiple | Enterprise value divided by trailing twelve months (TTM) revenue. Measures the price paid per dollar of revenue. |
| EBITDA Multiple | Enterprise value divided by TTM EBITDA. The primary valuation metric in PE transactions — measures the price paid per dollar of cash flow. |
| Earnout | Contingent consideration payable to the seller if the business achieves specified post-closing performance targets. Bridges valuation gaps between buyer and seller expectations. |
| Holdback / Escrow | A portion of the purchase price withheld at closing and held in escrow to secure the seller's indemnification obligations. Released after the survival period if no claims are pending. |
| Working Capital Collar | An adjustment mechanism that adjusts the purchase price based on the difference between actual working capital at closing and a target amount. The "collar" defines the range within which no adjustment is made. |
| Rollover Equity | The portion of the seller's ownership that is reinvested ("rolled over") into the acquiring entity rather than cashed out, aligning ongoing incentives. |
| IRR (Internal Rate of Return) | The annualized return that makes the net present value of all cash flows equal to zero. The standard PE return metric — accounts for timing of cash flows. |
| MOIC (Multiple on Invested Capital) | Total value returned divided by total capital invested. A simpler return metric than IRR — does not account for timing. |
| Entry Leverage | The ratio of debt to EBITDA used to finance the acquisition. Higher leverage amplifies returns but increases risk. |
| Exit Multiple | The expected EBITDA multiple at which the investment will be sold. Compared against entry multiple to assess multiple expansion/compression. |

---

## Python Code Notes

When generating the PPTX with `python-pptx`:

```python
from pptx import Presentation
from pptx.util import Inches, Pt, Emu
from pptx.dml.color import RGBColor
from pptx.enum.text import PP_ALIGN

# Color constants
BLACK = RGBColor(0x00, 0x00, 0x00)
GOLD = RGBColor(0xC5, 0xA7, 0x4E)
WHITE = RGBColor(0xFF, 0xFF, 0xFF)
TAN = RGBColor(0xD4, 0xB8, 0x7A)  # Lighter gold for AVG row backgrounds
GRAY = RGBColor(0x99, 0x99, 0x99)  # For secondary text

# Slide dimensions (16:9)
prs = Presentation()
prs.slide_width = Inches(13.333)
prs.slide_height = Inches(7.5)

# Use blank slide layout for full control
blank_layout = prs.slide_layouts[6]
```

- Use `table.cell(row, col).fill.solid()` with appropriate colors for header and AVG rows
- Set font to Calibri, appropriate sizes (24pt headers, 11-12pt body, 8pt footnotes)
- Add footer text boxes on every slide except cover
- For section dividers (slides 4, 8, 11), use full black background

---

## Rules

- ONLY include closed deals (`stage: 'closed'`) — exclude all other stages
- Raw document verification is MANDATORY for all critical numerical fields
- Raw PA takes precedence on any discrepancy with PA extraction
- Raw IC Memo takes precedence on any discrepancy with IC Memo extraction
- IC Memo extraction_status bug: IGNORE the status field, always use extracted_data
- Exit terms come from IC Memo ONLY — never from the financial model
- Revenue/EBITDA come from IC Memo TTM figures — not CIM, not model
- Price Hierarchy: PA enterprise_value is definitive for closed deals
- Column headers: ALWAYS "Price" — never "Asking Price" or "Target Price"
- NEVER use purple or blue in the PPTX — black, gold, white, tan only
- Market benchmarks are STATIC values from ABA 2025 + SRS Acquiom 2025 — do not modify them
- This is a firm-wide deliverable — accuracy is paramount. Double-check all numbers.
- If a field is unavailable for a deal, show "N/A" — do not leave blank or show 0
- Format currency: $XXM for millions, $XXK for thousands
- Format percentages: XX% or X.X%
- Format multiples: X.Xx
