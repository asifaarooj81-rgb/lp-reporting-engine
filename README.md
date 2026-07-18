# LPReportGen

Automated quarterly investor reporting engine for venture capital and private equity funds, built entirely on free-tier APIs.

## Overview

Fund managers are required to send Limited Partners (LPs) periodic reports summarizing fund performance, portfolio company progress, capital calls, and distributions. In most funds this process is manual: an analyst pulls figures from several spreadsheets, writes narrative updates by hand, formats a document, and emails it out one LP at a time. The process is slow, repetitive, and prone to the kind of small errors (a wrong TVPI, a stale valuation) that carry real credibility and compliance risk with institutional investors.

LPReportGen automates the full cycle: it pulls live data from portfolio and fund-accounting sources, calculates standard fund performance metrics, drafts factual narrative summaries with an LLM under strict grounding constraints, generates a personalized PDF per LP, and distributes it automatically, gated behind a mandatory human approval step before anything reaches an LP's inbox.

## Why This Matters

LPs evaluate a fund manager partly on the quality, consistency, and timeliness of reporting. Manual compilation does not scale as the number of portfolio companies and LPs grows, and it introduces avoidable calculation and formatting risk in documents that carry financial and legal weight. This workflow removes the manual bottleneck while keeping a human explicitly in the loop for anything that leaves the fund's control.

## Architecture

The workflow is a single n8n pipeline built around two independent loops (portfolio companies, then LPs) and three decision points (data validation, human approval, regulatory disclosure routing).

```
Schedule / Webhook Trigger
        |
   Set Config
        |
  -----------------------------------------
  |                 |                     |
Get Portfolio    Get Fund Ledger    Get Fund-Level
KPI Data (Airtable)  Data (Sheets)   Data (Sheets)
  -----------------------------------------
        |
Combine All Sources (sync barrier)
        |
Validate Data Completeness
        |
   Data Complete? --- No --> Alert: Missing Data --> Stop
        | Yes
Calculate Fund Metrics (TVPI, DPI, RVPI, IRR)
        |
Loop Companies --> Groq: Draft Company Narrative --> Attach Narrative --> (loop)
        | done
Aggregate Company Narratives
        |
Groq: Fund Executive Summary
        |
Compile Report Data
        |
Approval: Send & Wait (Slack)
        |
   Approved? --- No --> Notify: Rejected --> Stop
        | Yes
Prepare LP List (validates ownership percentages sum to 100%)
        |
Loop LPs --> Calculate LP Pro-Rata Figures
              |
       Requires Regulatory Disclosure? -- Yes --> Add Disclosure Text
              |                                          |
              -------------------------------------------
                              |
                     Copy Report Template (Google Drive)
                              |
                    Fill In Report Placeholders (Google Docs API)
                              |
                     Export Report as PDF (Google Drive)
                              |
                     Send LP Report Email (Gmail)
                              |
                          (loop back)
        | done
Internal Summary Notification (Slack)
```

A separate Error Trigger branch posts to Slack whenever any node in the workflow fails, independent of the main execution path.

## Key Features

- **Fully free-tier stack.** No paid AI, PDF-rendering, or e-signature APIs are used anywhere in the pipeline.
- **Automatic fund metrics.** TVPI, DPI, RVPI, and a Newton's-method XIRR calculation are computed in code, removing manual spreadsheet formula risk.
- **Grounded AI narrative drafting.** Per-company and fund-level summaries are generated with an explicit instruction to use only the data provided and to flag rather than invent missing figures, at low temperature to minimize creative drift.
- **Per-LP personalization.** Each LP receives a report containing only their own pro-rata capital account figures, never the full cap table.
- **Mandatory human approval gate.** No report is sent to any LP until a designated approver confirms it via a native Slack approval message. This is a deliberate design choice: LP-facing financial documents should never be sent autonomously.
- **Regulatory disclosure branching.** LPs flagged as regulated entities or pension funds automatically receive an additional disclosure clause in their report.
- **Data validation checkpoint.** The workflow halts and alerts the fund controller if any required data source is empty or missing, rather than generating an incomplete report.
- **Ownership integrity check.** LP ownership percentages are validated to sum to 100% before any report is generated.
- **Full audit trail.** Every generated report is archived to a dedicated Google Drive folder, and an internal Slack notification confirms exactly how many LP reports were sent.

## Integrations Used (All Free Tier)

| Purpose | Service |
|---|---|
| Portfolio company KPI storage | Airtable |
| Fund ledger and LP commitment data | Google Sheets |
| Report template and document generation | Google Docs API |
| PDF export and archival storage | Google Drive |
| LP email delivery | Gmail |
| AI narrative drafting | Groq API (Llama 3.3 70B) |
| Approval workflow and notifications | Slack |

## Workflow Nodes

| Node | Function |
|---|---|
| Quarterly Schedule Trigger / On-Demand Webhook Trigger | Starts the workflow on a schedule or manually |
| Set Config | Central configuration: all IDs, channel names, and model settings in one place |
| Get Portfolio KPI Data | Reads latest KPI snapshot per portfolio company from Airtable |
| Get Fund Ledger Data / Get Fund-Level Data | Reads LP commitments and fund-level capital figures from Google Sheets |
| Combine All Sources | Synchronization barrier for the three parallel data-fetch branches |
| Validate Data Completeness | Confirms all required data is present before proceeding |
| Data Complete? | Branches to an alert and stop if data is missing |
| Calculate Fund Metrics | Computes TVPI, DPI, RVPI, and IRR |
| Loop Companies | Iterates one portfolio company at a time |
| Groq: Draft Company Narrative | Generates a factual, grounded 2-3 sentence update per company |
| Aggregate Company Narratives | Collects all company narratives after the loop completes |
| Groq: Fund Executive Summary | Generates the fund-level narrative from calculated metrics and company updates |
| Compile Report Data | Assembles the complete report payload |
| Approval: Send & Wait | Pauses the workflow for human sign-off via Slack |
| Approved? | Routes to LP distribution or halts if declined |
| Prepare LP List | Validates ownership percentages and builds the per-LP processing list |
| Loop LPs | Iterates one LP at a time |
| Calculate LP Pro-Rata Figures | Computes each LP's individual capital account figures |
| Requires Regulatory Disclosure? | Branches for LPs requiring additional disclosure language |
| Copy Report Template | Duplicates the Google Doc template for the current LP |
| Fill In Report Placeholders | Replaces template placeholders with real figures via the Google Docs API |
| Export Report as PDF | Converts the completed document to PDF via Google Drive |
| Send LP Report Email | Delivers the personalized PDF to the LP via Gmail |
| Internal Summary Notification | Confirms completion and reports total LPs served |
| Error Trigger / Alert: Workflow Error | Independent failure-handling branch |

## Setup

1. Import `LPReportGen.json` into n8n.
2. Create credentials for Airtable (Personal Access Token), Google (Sheets, Docs, Drive, Gmail OAuth2), Groq (Header Auth with a Bearer token), and Slack (Bot Token with `chat:write`, `channels:read`, `users:read`, `im:write` scopes).
3. Create the Airtable base, Google Sheet, and Google Doc template referenced in the workflow, using the field names documented in the code nodes.
4. Fill in the Set Config node with your own Airtable base/table IDs, Sheet ID, Doc template ID, Drive output folder ID, Slack channel, and approver.
5. Attach the relevant credential to each node.
6. Run a manual test execution with one sample portfolio company and one sample LP before activating the schedule trigger.

## Edge Cases Handled

- Missing or empty source data halts execution with a controller alert instead of producing an incomplete report.
- LP ownership percentages not summing to 100% throws an explicit error before any document is generated.
- AI-generated narrative content is explicitly constrained to the data provided, with a human approval step as a final safeguard against hallucination reaching an LP.
- Workflow-level errors are captured independently and reported to Slack regardless of where in the pipeline they occur.

## Future Improvements

- Self-serve LP portal for real-time dashboard access in place of static PDF cycles.
- Benchmark comparison against public market indices for fund performance context.
- Multi-language report generation for international LPs.

## Author

Built by Asifa Arooj, automation engineer specializing in n8n workflow design for venture capital, real estate, and social media use cases.

LinkedIn: https://www.linkedin.com/in/asifa-arooj-a3aa51403
GitHub: https://github.com/asifaarooj81-rgb
