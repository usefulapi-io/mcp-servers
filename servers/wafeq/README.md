# Wafeq MCP server

> Read invoices, bills, contacts and ledger lines; create draft invoices and contacts in Wafeq. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wafeq).

- Server URL: https://wafeq.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wafeq/

## Connect Wafeq to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wafeq by UsefulAPI, URL https://wafeq.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wafeq%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwafeq.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wafeq https://wafeq.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wafeq@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wafeq by UsefulAPI' https://wafeq.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wafeq --url https://wafeq.usefulapi.io/mcp`, then `codex mcp login wafeq`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wafeq by UsefulAPI, URL https://wafeq.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wafeq by UsefulAPI, URL https://wafeq.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wafeq.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wafeq API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Wafeq → **Settings → API Keys**. A key connects one Wafeq organization. It is used only to call the Wafeq API on your behalf.

## Example requests

- Which sales invoices are still unpaid, and which customers do they belong to?
- Create a draft invoice for contact 12 with two consulting lines, due in 30 days.
- List our tax rates so I can pick the right one for a 19% line.
- Show the journal lines behind invoice INV-2026-042.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wafeq server only.

## Tools (19)

### Read only (13)

- `wafeq_list_invoices`: List invoices. List sales invoices with status, dates, contact and totals. Filter by status, contact, invoice date or modification time.
- `wafeq_get_invoice`: Get an invoice. Get one sales invoice by id, with its status, totals, contact and payment state. Use expand=line\_items to include the lines.
- `wafeq_list_invoice_line_items`: List invoice line items. List the lines of one sales invoice: description, quantity, unit amount, tax rate and account.
- `wafeq_list_contacts`: List contacts. List customers and suppliers (contacts) of the organization, with their roles, tax numbers and addresses.
- `wafeq_get_contact`: Get a contact. Get one contact by id, with its roles, tax numbers and addresses.
- `wafeq_list_bills`: List bills. List purchase bills (supplier invoices) with status, dates and totals.
- `wafeq_get_bill`: Get a bill. Get one purchase bill by id, with its status, totals and supplier.
- `wafeq_list_payments`: List payments. List payments received and made, with their dates, amounts and the documents they settle.
- `wafeq_list_items`: List items. List the products and services of the organization, with prices and default accounts and tax rates.
- `wafeq_list_accounts`: List accounts. List the chart of accounts: codes, names, types and classifications.
- `wafeq_list_tax_rates`: List tax rates. List the tax rates of the organization with their ids, percentages and types. Use an id from here as tax\_rate on a line.
- `wafeq_get_organization_profile`: Get the organization profile. Get the profile of the connected Wafeq organization: legal name, currency, country, address and tax registration.
- `wafeq_list_journal_line_items`: List journal lines. List the double-entry lines (debit and credit) of one journal, the ledger entries behind a document.

### Changes data (2)

- `wafeq_create_contact`: Create a contact. Create a customer or supplier (contact) in the Wafeq organization. Writes a new record.
- `wafeq_create_invoice`: Create a draft invoice. Create a sales invoice as a DRAFT with its lines. The draft is not sent to the customer and is not finalized. Wafeq API: POST /v1/invoices/ (status is always DRAFT).

### Your UsefulAPI plan (4)

- `wafeq_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wafeq_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wafeq tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wafeq_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wafeq (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wafeq_cancel_subscription`: Cancel the paid plan. Cancel every paid Wafeq subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wafeq\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wafeq in Claude or ChatGPT?

Review sales invoices and their customers. Check the lines and tax rate of an invoice. Read the ledger lines of a journal. Create a draft invoice for a new customer. Check the organization profile and payments. See [what you can do](https://usefulapi.io/wafeq/#uses) for the details.

### Is this an official Wafeq product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wafeq. The server calls the Wafeq API with your own Wafeq access, so it sees only the data that your account can see.

### How do I connect Wafeq to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wafeq by UsefulAPI** and the URL `https://wafeq.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Wafeq API key**. Then turn on **Wafeq by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wafeq https://wafeq.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wafeq/#connect).

### How do I connect Wafeq to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wafeq by UsefulAPI** and the URL `https://wafeq.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Wafeq API key**. Then install **Wafeq by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wafeq MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Wafeq API key**. See [Before you connect](https://usefulapi.io/wafeq/#setup) for where to find it.

### Do I put my Wafeq key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wafeq API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wafeq credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wafeq API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wafeq.

### Can the AI change my Wafeq data?

Yes, if you approve it. 2 of the 15 Wafeq tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wafeq_usage_status` is free). They do not change the limits of the Wafeq API, which still apply. Each subscription covers this Wafeq server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wafeq_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wafeq_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wafeq_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wafeq tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wafeq_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wafeq MCP server page](https://usefulapi.io/wafeq/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
