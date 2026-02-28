# DealRush Plugin for Claude Cowork

Connect Claude to your DealRush M&A workspace. Query deal status, run due diligence audits, generate deal point studies, and compare deals — all from live deal data.

## What is DealRush?

DealRush is a real-time M&A deal management workspace for private equity firms. It tracks deals from screening through closing, manages due diligence workflows, and provides AI-powered document extraction across CIMs, IC Memos, Purchase Agreements, and financial models.

## What This Plugin Does

This plugin adds 6 branded slash commands and 2 background skills that teach Claude how to work with your DealRush data:

### Commands

| Command | Description |
|---------|-------------|
| `/dealrush-list-my-deals` | List all deals in your portfolio with stage, industry, and key financials |
| `/dealrush-deal-status [deal]` | Comprehensive status briefing — financials, DD progress, recent activity |
| `/dealrush-dd-summary [deal]` | Quick DD progress report — findings, requests, tasks, readiness assessment |
| `/dealrush-dd-report [deal]` | Full DD audit — reads all documents, cross-references CIM, generates DOCX report |
| `/dealrush-deal-point-study` | Generate a 16-slide PPTX deal point study across all closed deals |
| `/dealrush-compare [deal1] vs [deal2]` | Side-by-side comparison of two deals |

### Background Skills

- **DealRush Fundamentals** — PE/M&A domain knowledge: deal lifecycle, pricing hierarchy, multi-source metrics, DD categories
- **DealRush Tool Guide** — How to use all 22 MCP tools: parameters, chaining patterns, output interpretation

## Installation

1. Open Claude Cowork
2. Go to **Customize** → **Add plugin**
3. Enter the GitHub repository URL: `dealrush/dealrush-cowork-plugin`
4. The plugin will connect to your DealRush workspace via MCP

## Prerequisites

- Active DealRush account at [dealrush.ai](https://dealrush.ai)
- DealRush MCP server connection (configured automatically by the plugin)

## License

Proprietary — DealRush, Inc.
