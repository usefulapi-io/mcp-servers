# Dinero MCP server

> Read invoices, contacts, products, ledger entries and balance reports in Dinero. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dinero).

- Server URL: https://dinero.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dinero/

## Connect Dinero to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dinero by UsefulAPI, URL https://dinero.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dinero%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdinero.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dinero https://dinero.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dinero@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dinero by UsefulAPI' https://dinero.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dinero --url https://dinero.usefulapi.io/mcp`, then `codex mcp login dinero`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dinero by UsefulAPI, URL https://dinero.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dinero by UsefulAPI, URL https://dinero.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dinero.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Dinero account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server only reads: invoices, payments, contacts, products, ledger entries, accounts, VAT types, purchase vouchers and the balance and result reports. It never changes anything in Dinero. The company needs a Dinero Pro or Total plan. If your Visma user opens several companies, the tools use your Pro company with the lowest Dinero id, and you can name another one. You can revoke access any time in your Visma account settings.

## Example requests

- Which invoices are overdue in Dinero, and how much is owed in total?
- Show the balance report for 2026 and list the accounts with a non-zero balance.
- Which suppliers did we buy from this quarter, and what did each purchase voucher cost?
- List my Dinero companies and show the result report of the second one.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dinero server only.

## Tools (18)

### Read only (14)

- `dinero_list_organizations`: List organizations. List the Dinero organizations (companies) the signed-in Visma user can open: id, name, VAT number, country and whether it has Pro. Other tools use the organization chosen at sign-in unless you pass organization\_id.
- `dinero_list_accounting_years`: List accounting years. List the accounting years of the organization with their start and end dates. Use the year to request the balance or result report.
- `dinero_list_invoices`: List invoices. List sales invoices, optionally by date range and status (Draft, Booked, Paid, OverPaid, Overdue, comma-separated). Each record has a guid for the other invoice tools.
- `dinero_get_invoice`: Get invoice. Get one sales invoice by guid, with its lines, totals, status and the timestamp (version) that a payment needs.
- `dinero_list_invoice_payments`: List invoice payments. List the payments registered on one sales invoice.
- `dinero_list_contacts`: List contacts. List customers and suppliers (contacts) of the organization. Use queryFilter to narrow the list.
- `dinero_get_contact`: Get contact. Get one contact by guid.
- `dinero_list_products`: List products. List the products and services with their prices and VAT settings.
- `dinero_list_entries`: List ledger entries. List the booked ledger entries (posted lines) for a date range.
- `dinero_list_entry_accounts`: List ledger accounts. List the ledger accounts (chart of accounts) that a booking can use.
- `dinero_list_vat_types`: List VAT types. List the VAT types (codes and rates) of the organization.
- `dinero_get_purchase_voucher`: Get purchase voucher. Get one purchase voucher (expense) by guid, with its lines and status.
- `dinero_get_balance_report`: Get balance report. Get the balance report (saldobalance) for one accounting year. Get the year from dinero\_list\_accounting\_years.
- `dinero_get_result_report`: Get result report. Get the profit and loss (result) report for one accounting year.

### Your UsefulAPI plan (4)

- `dinero_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dinero_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dinero tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dinero_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dinero (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dinero_cancel_subscription`: Cancel the paid plan. Cancel every paid Dinero subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dinero\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dinero in Claude or ChatGPT?

Find overdue invoices and the payments on them. Review the balance and result of an accounting year. Read a contact and review the product list. Check booked ledger entries for a date range. Read a purchase voucher and the VAT codes. Pick one of several Dinero companies. See [what you can do](https://usefulapi.io/dinero/#uses) for the details.

### Is this an official Dinero product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dinero. The server calls the Dinero API with your own Dinero access, so it sees only the data that your account can see.

### How do I connect Dinero to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dinero by UsefulAPI** and the URL `https://dinero.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Dinero** login page: sign in and approve the access. Then turn on **Dinero by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dinero https://dinero.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dinero/#connect).

### How do I connect Dinero to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dinero by UsefulAPI** and the URL `https://dinero.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Dinero** login page: sign in and approve the access. Then install **Dinero by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dinero MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Dinero account. You sign in to Dinero and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Dinero account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dinero credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dinero API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Dinero at any time.

### Can the AI change my Dinero data?

All 14 Dinero tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dinero_usage_status` is free). They do not change the limits of the Dinero API, which still apply. Each subscription covers this Dinero server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dinero_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dinero_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dinero_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dinero tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dinero_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dinero MCP server page](https://usefulapi.io/dinero/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
