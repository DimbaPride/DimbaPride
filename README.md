# Caio B. · AI Automation Engineer

I connect LLMs (Claude, GPT) to the systems a business already runs: CRMs, spreadsheets, helpdesks, databases, internal APIs. Everything ships with guardrails, automated tests, and an eval that shows how often it's right.

## Showcase projects

| Project | What it does | Proof |
|---|---|---|
| [sheets-crm-mcp](https://github.com/DimbaPride/sheets-crm-mcp) | MCP server that lets Claude search and add contacts in a Google Sheet CRM. No delete tool, single-row writes, audit log, OAuth or bearer auth. | 105 tests · OAuth 2.1 for claude.ai custom connectors · deploy kit (Render/Fly) |
| [support-triage-agent](https://github.com/DimbaPride/support-triage-agent) | Triage agent: category, priority, churn risk, a KB-grounded draft reply, Slack escalation. PII redaction, never auto-sends. | 68 tests · eval on 40 labeled tickets: 97.5% category, 100% escalation recall |
| [invoice-extraction](https://github.com/DimbaPride/invoice-extraction) | Invoices, receipts and scans to validated JSON, CSV, XLSX or Sheets. Math checks, self-correction, human-review queue, dedup. | 87 tests · eval on 23 documents: 100% total match, all trap documents caught |
| [n8n-claude-lead-workflow](https://github.com/DimbaPride/n8n-claude-lead-workflow) | n8n workflow with a Claude step: validate, dedupe, strict-JSON classification, Google Sheets, Slack. Explicit branches for empty or invalid LLM output, retries, fallback. | 32 tests · 48 cases through a live n8n run: 100% routing, every injected LLM failure handled |

All demo data is fictional, and every number above comes from a real run documented in its repo.

## Stack
TypeScript · Python · Model Context Protocol · Claude API / tool use · FastAPI · n8n · Google Apps Script · Excel / Power Query

## Work with me
Fixed-scope projects: an MCP server for your tool, an AI agent or n8n workflow for your process, or document extraction for your back office. → [Hire me on Upwork](https://www.upwork.com/freelancers/~01975cca92b38f6d58) · [Fixed-price MCP server on Fiverr](https://www.fiverr.com/bergamascocaio/build-a-custom-mcp-server-to-connect-claude-to-your-tools-and-data)

Fixed-price packages on Upwork:
- [Custom MCP server that connects Claude to your tools and data](https://www.upwork.com/services/product/development-it-a-custom-mcp-server-that-connects-claude-to-your-tools-and-data-2133752000190849962) (from US$99)
- [n8n workflow with Claude/ChatGPT, strict JSON and retries](https://www.upwork.com/services/product/development-it-an-n8n-claude-chatgpt-workflow-with-strict-json-and-retries-2133900145432137492) (from US$99)
- [Pricing and margin spreadsheet with live formulas and AI answers](https://www.upwork.com/services/product/development-it-a-pricing-and-margin-spreadsheet-with-live-formulas-and-ai-answers-2133902747753729003) (from US$79)
