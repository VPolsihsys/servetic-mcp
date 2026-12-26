# Servetic Field Service CRM — Remote MCP Server & OpenAPI 3.1

[![Website](https://img.shields.io/badge/Sandbox-servetic.com%2Fmcp-2EBC45)](https://www.servetic.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0-1A2018)](https://fhdzgucvfuwlgbjkdmlj.supabase.co/functions/v1/servetic-mcp/openapi.json)

Official remote **Model Context Protocol (MCP)** server and **OpenAPI 3.1** specification for **[Servetic](https://www.servetic.com)** — quote-first field service CRM built for 1–20 person home and commercial service businesses (pressure washing, lawn care, cleaning, detailing, handyman, appliance repair, bin cleaning, pet waste removal, and consultations).

Connect **Claude Desktop**, **ChatGPT Actions**, **Cursor**, **Antigravity**, **n8n**, **Make**, or **Voice AI (Retell/Vapi)** directly to your live CRM to run briefings, look up customers, draft square-foot estimates with Good/Better/Best tiers and ±20% on-site protection, schedule jobs, draft idempotent invoices, and send confirmation-gated customer emails.

- **Interactive Sandbox (No Login):** https://www.servetic.com/mcp
- **Remote MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://fhdzgucvfuwlgbjkdmlj.supabase.co/functions/v1/servetic-mcp`
- **OpenAPI 3.1 Spec:** `https://fhdzgucvfuwlgbjkdmlj.supabase.co/functions/v1/servetic-mcp/openapi.json`
- **Pricing:** Included on every plan from **$29/mo** (**$19/mo Founding Starter**) with a **15-day no-card free trial** (BYO-AI — zero token markup).

---

## Quick Setup

1. Create an account (or start a free 15-day trial) at [servetic.com/signup](https://www.servetic.com/signup).
2. Go to **Settings → Integrations → AI & MCP** and click **Generate Live MCP Key** (`svk_live_...`).
3. Paste the config below into your AI client.

### Cursor / Antigravity / Windsurf / Remote MCP Clients
```json
{
  "mcpServers": {
    "servetic": {
      "url": "https://fhdzgucvfuwlgbjkdmlj.supabase.co/functions/v1/servetic-mcp",
      "headers": {
        "Authorization": "Bearer svk_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Claude Desktop (`mcp-remote`)
```json
{
  "mcpServers": {
    "servetic": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://fhdzgucvfuwlgbjkdmlj.supabase.co/functions/v1/servetic-mcp",
        "--header",
        "Authorization: Bearer svk_live_YOUR_API_KEY"
      ]
    }
  }
}
```

### ChatGPT Custom GPTs / Actions / n8n / Make
Import the OpenAPI 3.1 schema URL with Bearer authentication (`svk_live_YOUR_API_KEY`):
```
https://fhdzgucvfuwlgbjkdmlj.supabase.co/functions/v1/servetic-mcp/openapi.json
```

---

## 14 Shared CRM Tools

| Tool | Tier | Description |
| :--- | :--- | :--- |
| `get_today_briefing` | Read | Executive snapshot: today's jobs, unquoted leads, pending estimates & unpaid invoices |
| `get_business_summary` | Read | Revenue and funnel KPI rollup (`today`, `week`, `month`, `quarter`) |
| `search_customers` | Read | Search by name, email, phone, or street address |
| `list_leads_and_quotes` | Read | Unified Service Intake inbox across ads and web forms |
| `list_services` | Read | Active services, sq-ft rates, minimums & durations |
| `list_schedule_and_jobs` | Read | Upcoming bookings & dispatched jobs |
| `list_invoices_and_estimates` | Read | Estimates and invoices with public share links |
| `upsert_customer_and_note` | Draft | Create/update customer and attach gate/site notes |
| `create_lead_or_quote_request` | Draft | Capture phone, walk-in, or DM leads into Service Intake |
| `create_service` | Draft | Add fixed, per-sq-ft, or quote-first services |
| `create_estimate` | Draft | Deterministic sq-ft quote + optional Good/Better/Best tiers + ±20% on-site guard |
| `schedule_job_or_booking` | Draft | Create or reschedule bookings |
| `complete_job_and_draft_invoice` | Draft | Mark job completed and idempotently draft an invoice |
| `send_customer_document` | Confirm | Human-gated email send using 2-step HMAC confirmation token |

## Security Model
- Owner-only `svk_live_...` keys (SHA-256 hashed in Postgres; raw secrets are never stored).
- Strict tenant isolation & zero `anon` table grants.
- Full activity audit feed inside **Settings → Integrations → AI & MCP**.
- **Zero delete tools and zero direct card-charging tools.**

## License
MIT © 2026 POLISHSYS IT SOLUTIONS LLP ([servetic.com](https://www.servetic.com))
