---
name: dealrush-dd-report
description: Full due diligence audit — reads all DD documents, cross-references against CIM claims, generates comprehensive report, and offers to insert new findings
disable-model-invocation: true
user-invocable: true
argument-hint: "[deal name]"
---

# DD Report

Generate a comprehensive due diligence report for a deal. Reads ALL DD documents, cross-references against CIM claims, identifies new findings, generates a downloadable DOCX report, and offers to insert new findings into DealRush.

**Input**: `$ARGUMENTS` — the deal name (project name or business name).

---

## Step 1: Gather Deal Context

Call `getDealContext(dealName: $ARGUMENTS)` to get:
- Deal ID
- Existing findings (from snapshot `dd_summary`)
- Deal stage, transaction type, industry
- Snapshot with current DD state

If the deal is not found, tell the user and suggest running `/dealrush-list-my-deals`.

---

## Step 2: Inventory DD Documents

Call `listExternalDocuments(dealId)` to see all DD files from Dropbox linked to requests.

Tell the user what you found: "Found X DD documents for [Deal Name]. Reading all documents now..."

---

## Step 3: Read ALL DD Documents

Call `readAllExternalDocuments(dealId)` to extract text from every external DD document. Read EVERYTHING — thoroughness is the value of this command.

If some documents fail to extract, note them but continue with what was successfully read.

---

## Step 4: Get CIM Baseline

Call `summarizeContract(dealName, 'cim', 'detailed')` to get the full CIM extracted data. This is the seller's claims — the baseline to verify against.

Key CIM claims to track:
- Revenue figures and growth rates
- EBITDA and margins
- Customer metrics (count, concentration, churn)
- Market size and share claims
- Growth projections
- Employee count and key personnel claims

---

## Step 5: Get PA Terms (if available)

Call `extractClauses(dealName, 'pa')` to get PA terms for cross-referencing. If no PA exists, skip this step.

---

## Step 6: Analyze All Documents

Systematically analyze every DD document against standard DD categories:

### 6a. Financial Analysis
- Compare DD financial documents against CIM revenue/EBITDA claims
- Calculate variance % for each financial metric
- Flag any discrepancy > 5% as a finding
- Check: revenue quality, EBITDA adjustments, working capital, debt levels

### 6b. Legal Review
- Review contracts, litigation documents, IP filings
- Cross-reference against PA representations
- Flag: pending litigation, contract risks, IP ownership gaps

### 6c. Operational Review
- Assess operational processes, systems, key personnel
- Flag: single points of failure, scalability concerns, integration risks

### 6d. Commercial Analysis
- Verify customer metrics against CIM claims
- Flag: customer concentration, competitive threats, market position risks

### 6e. Tax & Environmental
- Review tax returns, environmental reports
- Flag: tax liabilities, environmental remediation needs

### 6f. HR & IT
- Review employee data, compensation, systems
- Flag: key person risk, compensation outliers, technical debt

---

## Step 7: Identify NEW Findings

Compare your analysis against the EXISTING findings already in DealRush (from the snapshot). Separate:
- **Existing findings**: Already tracked in DealRush — reference but don't duplicate
- **NEW findings**: Discovered in this analysis, not yet in DealRush — these are the additions

For each new finding, assign:
- `title`: Short, descriptive title
- `description`: Detailed description with evidence from DD documents
- `category`: financial | legal | operational | commercial | tax | environmental | hr | it
- `severity`: critical | high | medium | low
- `impact`: Assessment of impact on the deal
- `recommendation`: Suggested action

---

## Step 8: Generate DOCX Report

Use `python-docx` in the Python sandbox to create a professional DOCX report.

### DOCX Styling
- **Title page**: "Due Diligence Report" + Deal Name + Date + "CONFIDENTIAL"
- **Colors**: Black (#000000) headers, Gold (#C5A74E) accents, White (#FFFFFF) backgrounds
- **Font**: Calibri, 11pt body, 16pt title
- **NEVER use purple or blue**
- **Footer**: "DEAL RUSH | Due Diligence Report | CONFIDENTIAL"

### Report Sections

**1. Executive Summary**
- Deal overview (name, stage, industry, transaction type)
- Key findings summary (count by severity)
- Overall risk assessment
- Critical items requiring immediate attention

**2. Financial Analysis**
- CIM claims vs DD document findings table:

| Metric | CIM Claim | DD Finding | Variance |
|--------|-----------|------------|----------|
| Revenue | $XXM | $XXM | +/-X% |
| EBITDA | $XXM | $XXM | +/-X% |
| ... | ... | ... | ... |

- Revenue quality analysis
- EBITDA adjustment analysis
- Working capital assessment

**3. Legal Review**
- Contract risk summary
- Litigation status
- IP ownership assessment
- Regulatory compliance

**4. Operational Review**
- Process maturity
- Key personnel assessment
- Scalability analysis
- Integration considerations

**5. Commercial Analysis**
- Customer concentration analysis
- Competitive position
- Market validation

**6. Tax & Environmental**
- Tax structure review
- Environmental liability assessment

**7. Risk Matrix**
- ALL findings (existing + new) in a comprehensive table:

| # | Title | Category | Severity | Status | Impact | Recommendation |
|---|-------|----------|----------|--------|--------|----------------|

- Existing findings marked as "Existing"
- New findings marked as "**NEW**"

---

## Step 9: Present Results

1. Provide the DOCX file for download
2. In the conversation, show:
   - Summary of documents analyzed (count, total pages/characters)
   - Key findings highlight (critical and high severity)
   - CIM verification results (major discrepancies)
   - Count of new vs existing findings

---

## Step 10: Offer Finding Insertion

If new findings were identified, ask:

"I identified **X new findings** for [Deal Name] (Y critical, Z high, W medium, V low). Would you like me to insert these findings into DealRush?"

**WAIT for explicit user confirmation before proceeding.**

If user confirms, call `createFindings(dealId, findings)` with all new findings. Show what was created:

"Inserted X findings into [Deal Name]:
- [Finding 1 title] (severity)
- [Finding 2 title] (severity)
- ..."

---

## Rules
- If `$ARGUMENTS` is empty, ask: "Which deal would you like a DD report for?"
- Read ALL DD documents — thoroughness is the value. Do not skip or sample.
- CIM verification is the CORE of this report — every financial metric must be compared
- NEVER insert findings without explicit user confirmation
- Show exactly what will be inserted before asking for confirmation
- Distinguish existing findings from new ones — never duplicate
- The DOCX must use black/gold/white styling — NEVER purple or blue
- Format all currency values appropriately ($XXM, $XXK)
- If the deal has no DD documents, tell the user: "No DD documents found for [Deal Name]. Upload DD files to the deal's Dropbox folder first."
