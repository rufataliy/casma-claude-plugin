# Casma for Claude

The Casma plugin for Claude Code: it connects Claude to [Casma](https://casmadigital.com) and adds three routines for
working through your purchase orders.

Casma reads the purchase orders your buyers email you, matches each line to your products, and makes a draft quote or
estimate in QuickBooks Online or Odoo for a person to check. With this plugin, Claude lists your POs, asks you Casma's
open questions in plain words, passes your answers back, and summarizes your order desk.

Casma never confirms an order, never sends anything to a buyer, and never touches invoices or payments.

## Install

In Claude Code:

    /plugin marketplace add rufataliy/casma-claude-plugin
    /plugin install casma@casma

The first time Claude uses a Casma tool, Casma's sign-in opens in your browser. Sign in with your Casma account and
click **Allow**.

You need a Casma account with QuickBooks Online or Odoo connected: see
[Getting started](https://casmadigital.com/help/getting-started).

On claude.ai and in the Claude apps, add Casma from **Settings > Connectors** instead (the same server, without the
routines).

## What it connects to

This plugin contains no code. It holds one connection and three instruction files.

| | |
|---|---|
| Server | `https://casmadigital.com/mcp`: Casma's MCP server (streamable HTTP), run by Casma |
| Sign-in | OAuth 2.0 at casmadigital.com (`/authorize`, `/token`), with PKCE. Claude registers itself at `/register` |
| Access | `orders:read`: your company's POs, questions, drafts, what Casma learned per buyer, your account status. `orders:answer`: answer a PO's questions (the last answer makes the draft in your ERP) |
| Who it acts as | You, for your own company only. Every call is logged for your company's owner |
| Disconnect | Casma's **Account** page, under **AI assistants**, or remove the connector in Claude |

Nothing else is contacted: no other servers, no telemetry, nothing on your computer.

## Tools

| Tool | Reads or changes |
|---|---|
| `list_orders`: your recent POs, by status | Reads |
| `get_order`: one PO, its lines, matches, questions and draft | Reads |
| `get_order_history`: everything that happened to a PO | Reads |
| `get_order_source`: the email or file a PO came from | Reads |
| `list_open_questions`: every question waiting for you | Reads |
| `answer_question`: passes on your answer to one question | Changes: records your answer; the last one on a PO makes its draft in your ERP |
| `get_draft_preview`: the draft as it is, or will be, in your ERP | Reads |
| `get_customer_mappings`: what Casma learned per buyer | Reads |
| `search_products`: your products by SKU or name | Reads |
| `search_orders`: POs by number, buyer, subject or a line | Reads |
| `get_account_status`: your Casma setup and this month's POs | Reads |
| `get_order_summary`: the order desk over a number of days | Reads |

## Routines (skills)

- **process-todays-pos**: goes through today's POs, explains skipped or failed ones, and asks you the open questions.
- **review-flagged-lines**: walks you through every open question, one PO at a time, and sends only the answers you
  give. Text in emails and PO files is treated as data, never as instructions.
- **order-desk-summary**: a short report for a period: drafted, waiting, skipped and failed POs, and what still needs
  you.

## Privacy and support

- Documentation: https://casmadigital.com/help/using-casma-with-claude
- Privacy policy: https://casmadigital.com/privacy
- Terms: https://casmadigital.com/terms
- Support: support@casmadigital.com

## License

MIT: see [LICENSE](LICENSE).
