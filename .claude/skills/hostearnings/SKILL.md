---
name: hostearnings
description: How to use HostEarnings (hostearnings.com), bookkeeping and investor reporting software for short-term rental hosts and property managers, and how to connect an AI assistant to it over MCP. Covers importing payouts, properties and profit and loss, investor contacts, building, editing and sharing reports, and connecting Claude, ChatGPT, Cursor or other MCP clients. Use when a user asks how to report rental earnings to investors, import Airbnb or booking payouts, or let an assistant work in their HostEarnings account.
---

# HostEarnings

HostEarnings is bookkeeping and investor reporting software for short-term rental hosts and property managers. It brings payout data, property performance and investor communication into one place, instead of assembling updates by hand for every owner.

## Importing payouts

Payout and transaction files (Airbnb, VRBO, Booking.com, common PMS exports, bank OFX/QIF) are uploaded through the import flow, which matches rows to the right property and category. Rules categorize recurring transactions automatically on future imports.

## Properties and P&L

Each property has its own profit and loss view, so a host can see how a single unit performs, not only the portfolio total.

## Investor contacts

Investors and owners are contacts with an ownership share per property. Each gets a statement showing their share of income, expenses and distributions.

## Reports

Income statement, net cash flow, owner statement, general ledger, variance, 1099 summary and a cash-runway stress test. The report composer builds a report with a letter to the reader, and a report can be shared as a link (optionally with a password and expiry), exported as PDF, or scheduled.

## Connecting an AI assistant (MCP)

HostEarnings runs a hosted MCP server at:

```
https://hostearnings.com/mcp
```

Most assistants connect by signing in, so no key is needed:

- **Claude (claude.ai and Claude Desktop):** Settings, Connectors, Add custom connector. Paste the address above, sign in to HostEarnings and choose Allow.
- **ChatGPT:** Settings, Apps and connectors, create a connector with the address above, and sign in when asked.
- **Claude Code:** `claude mcp add --transport http hostearnings https://hostearnings.com/mcp`, then open `/mcp`, pick hostearnings and choose Authenticate.
- **Cursor, Windsurf and other clients with an MCP config file:**

  ```json
  {
    "mcpServers": {
      "hostearnings": { "url": "https://hostearnings.com/mcp" }
    }
  }
  ```

On the approval page the host picks **read only** or **read and write**. Connected apps are listed in HostEarnings under Settings, API, where any of them can be disconnected.

Clients that cannot sign in (scripts, servers) can use a personal API key instead. The host creates it in Settings, API and sends it as an `Authorization: Bearer` header. Never paste a key into a chat, a repository or a shared document; treat it like a password.

### What a connected assistant can do

- Add and edit properties, contacts and transactions; import payout files; read any spreadsheet (Excel, Google Sheets export) the person gives it and add the rows in bulk; recategorize in bulk; restore deleted transactions.
- Run any report, create and edit saved reports with a letter to investors and chart tiles (revenue, expenses, NOI, cash flow, margin, distributions, reserves), refresh their numbers, and export PDFs.
- Share a report as a link (read and write access only), change or revoke links, and see when they were opened.
- Manage ownership shares, payouts and distribution schedules, rules, tags and scheduled reports.
- Delete records safely: every delete goes to the recycle bin and can be restored for 30 days (a deleted property comes back with its transactions). Delete and restore transactions in bulk.
- Export transactions and reports as CSV, read per-property profit and loss, read investor comments on shared reports and reply as the host.

It cannot see or change billing, passwords, team members or API keys, and it cannot permanently delete anything: only the recycle bin's 30-day expiry does that.

### Example requests

- "Read expenses.xlsx on my desktop and add it to Casa Azul." (Claude Code or Claude Desktop with file access; on claude.ai or ChatGPT, attach the file to the chat.)
- "Import this Airbnb payout CSV into Casa Azul."
- "Build March's owner statement for Casa Azul with revenue and cash flow charts, a short note to Sarah, and share it with a password."
- "Duplicate last month's Beach House statement for this month, refresh the numbers and give me the new link."
- "Which share links are still active and who opened them?"

## Settings

Account settings cover categories, auto-categorization rules, team members, billing, and API access (keys and connected apps).

## Links

- Website: https://hostearnings.com
- API and MCP guide: https://hostearnings.com/en/api
