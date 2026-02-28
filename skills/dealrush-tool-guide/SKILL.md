---
name: dealrush-tool-guide
description: How to use DealRush MCP tools effectively. Tool chaining, output interpretation, and best practices.
disable-model-invocation: false
user-invocable: false
---

# DealRush — MCP Tool Usage Guide

You have access to 22 DealRush MCP tools via the `dealrush` MCP server. This guide covers every tool, when to use it, how to chain tools together, and critical rules for output formatting.

---

## Tool Chaining Patterns

### General Pattern
Always start with `getDealContext(dealName)` to get the deal ID, snapshot, and recent events. Then chain to specific tools.

### DD Workflow
```
getDealContext(dealName) → listExternalDocuments(dealId) → readAllExternalDocuments(dealId)
```

### Deal Point Study
```
listDeals(stage: 'closed') → for each deal:
  getDealContext(dealId) + summarizeContract(dealId, 'pa', 'detailed') +
  summarizeContract(dealId, 'ic_memo', 'detailed') + readDocument(dealId, 'pa') +
  readDocument(dealId, 'ic_memo')
```

### Comparison
```
getDealContext(dealName1) + getDealContext(dealName2) → compareDeals([id1, id2])
```

### DD Report
```
getDealContext(dealName) → listExternalDocuments(dealId) → readAllExternalDocuments(dealId) →
summarizeContract(dealName, 'cim', 'detailed') → extractClauses(dealName, 'pa') →
analyze → createFindings(dealId, findings) [with user confirmation]
```

---

## Price Hierarchy (ENFORCE EVERYWHERE)

When displaying deal price or computing multiples:

1. **PA `enterprise_value_value`** — Definitive whenever a PA exists (closed or active deal)
2. **IC Memo `enterprise_value_value`** — IC committee's view. PA takes precedence.
3. **Deal `target_price`** — Firm's target. May not exist for historical deals.
4. **Deal `asking_price`** — Seller's CIM ask. Least accurate.

- Column header is ALWAYS "Price" — never "Asking Price" or "Target Price"
- `listDeals()` only returns `asking_price`. For accurate pricing on deals with a PA, call `getDealContext` or `summarizeContract(pa)` to get PA `enterprise_value_value`.
- Rev. Mult. = highest-priority price / IC Memo `ttm_revenue_value`
- EBITDA Mult. = highest-priority price / IC Memo `ttm_ebitda_value`

---

## Write Tool Safety Rules

- **NEVER** create findings, tasks, discussions, or upload documents without explicit user confirmation
- **ALWAYS** show exactly what will be created/uploaded BEFORE calling the write tool
- Wait for the user to say "yes", "go ahead", "do it", or equivalent before proceeding
- If the user hasn't confirmed, ask: "Would you like me to insert these into [Deal Name]?"

---

## All 22 MCP Tools

### UTILITY

#### `ping`
- **When to use**: Test connectivity and verify authentication before running other tools
- **Parameters**: None
- **Returns**: `{ status, user, userId, timestamp }`
- **Common mistake**: None — always works if auth is valid

---

### READ TOOLS (15 tools)

#### `listDeals`
- **When to use**: Get an overview of all deals in the portfolio, or filter by stage
- **Parameters**:
  - `stage` (optional): `screening` | `ioi` | `loi` | `due_diligence` | `negotiations` | `closing` | `closed`
  - `limit` (optional): Max results. Default 50.
- **Returns**: Array of deals with `id`, `business_name`, `project_name`, `stage`, `business_category`, `asking_price`, `ebitda`, `annual_revenue`, `created_at`, `updated_at`
- **Common mistake**: This only returns `asking_price`, NOT PA enterprise value. For accurate pricing, follow up with `getDealContext` or `summarizeContract(pa)`.

#### `getDealContext`
- **When to use**: Get full context for a single deal — always call this first when working with a specific deal
- **Parameters**:
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match on business_name or project_name
  - At least one required
- **Returns**: `{ deal, latestSnapshot, recentEvents }` — deal has all columns, snapshot has DD counts/metrics, events has last 10 actions
- **Common mistake**: Snapshot may be `null` if no events have been captured yet. Handle gracefully.

#### `getTimeline`
- **When to use**: Get chronological event history for a deal, optionally filtered by date range or action types
- **Parameters**:
  - `dealId` (required): Deal UUID
  - `startDate` (optional): ISO date — events after this date
  - `endDate` (optional): ISO date — events before this date
  - `actionTypes` (optional): Array of action type strings (e.g., `['finding_created', 'stage_changed']`)
  - `limit` (optional): Max events. Default 100.
- **Returns**: `{ dealId, events, count }` — events ordered chronologically (oldest first)
- **Common mistake**: Requires `dealId`, not `dealName`. Get the ID from `getDealContext` first.

#### `compareDeals`
- **When to use**: Side-by-side comparison of 2-5 deals on key metrics
- **Parameters**:
  - `dealIds` (required): Array of 2-5 deal UUIDs
- **Returns**: `{ comparisons }` — each with `deal` object and `latestSnapshot`
- **Common mistake**: Requires UUIDs, not names. Resolve names via `getDealContext` first.

#### `queryPatterns`
- **When to use**: Cross-deal pattern analysis using Neo4j graph queries
- **Parameters**:
  - `queryType` (required): `proceed_despite` | `success_sequence` | `compare_deals` | `deals_by_industry` | `deal_timeline` | `firm_analytics`
  - `parameters` (optional): Object with `stage`, `industry`, `dealId`, `limit`
- **Returns**: `{ queryType, results, count }`
- **Common mistake**: `compare_deals` and `deals_by_industry` require `parameters.stage`. `deal_timeline` requires `parameters.dealId`.

#### `readDocument`
- **When to use**: Get a signed download URL for a deal document (PA, CIM, IC Memo, DD doc, or model)
- **Parameters**:
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match
  - `documentType` (optional): `pa` | `cim` | `ic_memo` | `dd_document` | `model`. Default: `dd_document`
  - `documentId` (optional): Specific document UUID
- **Returns**: `{ signedUrl, fileName, documentType, version, expiresIn }` — URL expires in 1 hour
- **Common mistake**: The signed URL is for downloading the raw file. In Cowork's Python sandbox, you can download and parse it for cross-referencing extracted data.

#### `listDocumentVersions`
- **When to use**: See version history of a document type for a deal
- **Parameters**:
  - `dealId` (required): Deal UUID
  - `documentType` (required): `pa` | `cim` | `ic_memo` | `dd_document` | `model`
- **Returns**: Array of versions with `documentId`, `version`, `fileName`, `uploadedAt`. For models: also `modelName`, `isLatest`, `reviewStatus`.

#### `extractClauses`
- **When to use**: Pull specific extracted clauses from a PA, CIM, or IC Memo
- **Parameters**:
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match
  - `documentType` (optional): `pa` | `cim` | `ic_memo`. Default: `pa`
  - `clauseTypes` (optional): Array of clause keywords (e.g., `['indemnification', 'non_compete', 'earnout']`). Omit to get all extracted data.
- **Returns**: `{ dealName, documentType, clauses }` — matching extracted data sections
- **Common mistake**: Clause filtering is case-insensitive substring match. `['indemnif']` matches `indemnification_obligations` and `indemnification_basket`. If extraction_status is not "completed", this will throw an error — but for IC Memos, the status may be stuck on "processing" (known bug). Use `summarizeContract` as a fallback since it has the same check.

#### `summarizeContract`
- **When to use**: Get a structured summary of PA, CIM, or IC Memo extracted data
- **Parameters**:
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match
  - `documentType` (optional): `pa` | `cim` | `ic_memo`. Default: `pa`
  - `summaryType` (optional): `executive` | `detailed` | `risk_focused`. Default: `executive`
- **Returns**: `{ dealName, documentType, summaryType, summary }` — filtered extracted data
- **Summary types**:
  - `executive` — High-level: company basics, deal context, revenue, EBITDA, transaction summary, key terms
  - `detailed` — ALL extracted data, unfiltered. Use this for deal point studies.
  - `risk_focused` — Risk-related fields: indemnification, liability, warranty, representations, termination, limitation
- **Common mistake**: `detailed` returns the entire extracted_data object — it can be large. Use `executive` for quick overviews.

#### `listExternalDocuments`
- **When to use**: Inventory DD files from Dropbox that are linked to requests
- **Parameters**:
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match
  - `provider` (optional): Filter by provider (e.g., `dropbox`)
  - `linkedRequestId` (optional): Filter by linked request UUID
- **Returns**: Array of documents with `id` (this is the `documentLinkId`), `displayName`, `provider`, `providerPath`, `fileSize`, `mimeType`, `linkedRequestId`
- **Common mistake**: This only shows files LINKED to requests. For ALL files in the Dropbox folder (including unlinked ones), use `listDropboxFiles`.

#### `readExternalDocumentContent`
- **When to use**: Read the actual text content of a single external DD document
- **Parameters**:
  - `documentLinkId` (optional): UUID from `listExternalDocuments`
  - `displayName` (optional): Fuzzy file name match (requires dealId/dealName)
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match
- **Returns**: `{ text, fileName, mimeType, fileSize, characterCount }`
- **Supported formats**: PDF, DOCX, XLSX, XLS, TXT, CSV, MD, JSON
- **Common mistake**: Either `documentLinkId` OR `displayName` must be provided. If using `displayName`, also provide `dealId` or `dealName`.

#### `readAllExternalDocuments`
- **When to use**: Batch read ALL external DD documents for a deal — use this for comprehensive DD analysis
- **Parameters**:
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match
  - `linkedRequestId` (optional): Filter by request
  - `namePattern` (optional): Case-insensitive file name substring filter
  - `mimeTypeFilter` (optional): MIME type substring filter
- **Returns**: `{ dealId, documentsRead, totalCharacters, documents }` — each document has `text`, `displayName`, `mimeType`, `error` (null if success)
- **Common mistake**: Large deals may have many documents. This reads ALL matching files — be patient, it processes up to 5 concurrently.

#### `listDropboxFiles`
- **When to use**: See ALL files in a deal's connected Dropbox folder (including unlinked files)
- **Parameters**:
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match
  - `path` (optional): Subfolder path (defaults to root)
- **Returns**: `{ dealId, dealName, fileCount, files }` — each file has `name`, `dropboxFileId`, `path`, `size`, `modified`

#### `readDropboxFile`
- **When to use**: Read any file from a deal's Dropbox folder by file ID or path
- **Parameters**:
  - `dealId` (optional): Deal UUID
  - `dealName` (optional): Fuzzy match
  - `fileId` (optional): Dropbox file ID from `listDropboxFiles`
  - `filePath` (optional): Dropbox file path
- **Returns**: `{ text, fileName, dropboxFileId, mimeType, fileSize, characterCount }`
- **Supported formats**: PDF, DOCX, XLSX, XLS, TXT, CSV, MD, JSON

#### `readExternalDocument` (DEPRECATED)
- **Do not use** — returns only a download URL that AI agents cannot access. Use `readExternalDocumentContent` or `readAllExternalDocuments` instead.

---

### WRITE TOOLS (6 tools)

All write tools require the user to be the deal owner or an accepted team member.

#### `createFindings`
- **When to use**: Insert DD findings into a deal — ONLY after user confirmation
- **Parameters**:
  - `dealId` (optional) / `dealName` (optional): At least one required
  - `findings` (required): Array of objects, each with:
    - `title` (required): Short finding title
    - `description` (required): Detailed description
    - `category` (optional): `financial` | `legal` | `operational` | `commercial` | `tax` | `environmental` | `hr` | `it` | `other`
    - `severity` (optional): `low` | `medium` | `high` | `critical`. Default: `medium`
    - `impact` (optional): Impact assessment text
    - `recommendation` (optional): Recommended action text
- **Returns**: `{ success, dealName, findingIds, count }`

#### `startDiscussion`
- **When to use**: Start a new discussion thread on a deal — ONLY after user confirmation
- **Parameters**:
  - `dealId` (optional) / `dealName` (optional): At least one required
  - `title` (required): Thread title
  - `initialMessage` (required): First message
  - `topic` (optional): Topic/category
- **Returns**: `{ success, dealName, discussionId }`

#### `createTasks`
- **When to use**: Create action items for the deal team — ONLY after user confirmation
- **Parameters**:
  - `dealId` (optional) / `dealName` (optional): At least one required
  - `tasks` (required): Array of objects, each with:
    - `title` (required): Short task title
    - `description` (optional): Detailed description
    - `status` (optional): `not_started` | `in_progress`. Default: `not_started`
    - `priority` (optional): `low` | `medium` | `critical`. Default: `medium`
    - `classification` (optional): `pre_close` | `post_close`. Default: `pre_close`
    - `due_date` (optional): `YYYY-MM-DD`
    - `assignee_ids` (optional): Array of user UUIDs
    - `links` (optional): Array of `{ linked_type, linked_id }` to link to findings/requests/discussions
- **Returns**: `{ success, dealName, taskIds, count }`

#### `uploadFinancialModel`
- **When to use**: Upload an XLS/XLSX financial model — ONLY after user confirmation
- **Parameters**:
  - `dealId` (optional) / `dealName` (optional): At least one required
  - `fileName` (required): Must end in `.xlsx` or `.xls`
  - `fileContent` (required): Base64-encoded file content
  - `modelName` (optional): Name for the model
  - `existingModelId` (optional): UUID to add a new version
- **Returns**: `{ success, dealName, modelId, versionId, version, isNewModel, extractionStatus }`

#### `uploadDealDocument`
- **When to use**: Upload a PDF/DOCX document — ONLY after user confirmation
- **Parameters**:
  - `dealId` (optional) / `dealName` (optional): At least one required
  - `documentType` (required): `cim` | `ic_memo` | `pa` | `dd_document`
  - `fileName` (required): Must end in `.pdf` or `.docx`
  - `fileContent` (required): Base64-encoded file content
- **Returns**: `{ success, dealName, documentId, version, extractionTriggered }`
- **Extraction**: CIM, IC Memo, and PA uploads trigger automated extraction pipelines. DD documents are marked completed immediately.

#### `insertDocumentDiffs`
- **When to use**: Insert pre-computed redlines between two document versions — ONLY after user confirmation
- **Parameters**:
  - `dealId` (optional) / `dealName` (optional): At least one required
  - `documentType` (required): `pa` | `ic_memo`
  - `originalDocumentId` (required): UUID of older version
  - `amendedDocumentId` (required): UUID of newer version
  - `diffs` (required): Array of diff objects, each with:
    - `changeType` (required): `added` | `removed` | `modified`
    - `summary` (required): Description of the change
    - `section` (optional): Section reference (e.g., "Article V, Section 5.2")
    - `originalText` / `newText` (optional): Before/after text
    - `category` (optional): e.g., `indemnification`, `purchase_price`
    - `impactAssessment` (optional): PA only
    - `significance` (optional): `major` | `minor` | `clarification` — IC Memo only
  - `redlineNotes` (optional): General notes
- **Returns**: `{ success, dealName, documentType, diffsInserted }`

---

## Output Interpretation

### Snapshot Fields
- `deal_metrics` — Aggregated financial metrics
- `dd_summary` — Finding counts by severity/status, request completion %, task counts
- `model_state` — Latest model version, extraction status, key metrics
- `ic_memo_state` — Latest IC Memo version, extraction status, key metrics
- `tasks_state` — Task counts by status, priority, classification, overdue count

### What Open Criticals Signal
Open critical findings indicate material risks that have not been resolved. Always surface these prominently in any deal status or DD summary. A deal with unresolved critical findings should be flagged as not ready for closing.

### Source Divergence
When CIM revenue/EBITDA differs from IC Memo or Model figures, this is a signal — the seller's claims may not match the buyer's analysis. Always note significant divergences.
