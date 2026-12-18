# Billingo MCP server

> Read invoices, payments and partners; create and update partners and products in Billingo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Billingo).

- Server URL: https://billingo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/billingo/

## Connect Billingo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Billingo by UsefulAPI, URL https://billingo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Billingo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbillingo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http billingo https://billingo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install billingo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Billingo by UsefulAPI' https://billingo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add billingo --url https://billingo.usefulapi.io/mcp`, then `codex mcp login billingo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Billingo by UsefulAPI, URL https://billingo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Billingo by UsefulAPI, URL https://billingo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://billingo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Billingo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Billingo at **app.billingo.hu/api-key**. Your account needs an active Billingo subscription with API access. A read-only key can read invoices, partners and products. A read/write key can also create and update partners and products. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices from last month are still unpaid?
- Show me the payment history of invoice 1234.
- Create a customer named Acme Kft. in Budapest with this tax number.
- What is the EUR to HUF rate in Billingo right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Billingo server only.

## Tools (22)

### Read only (14)

- `billingo_get_organization`: Get organization. Get the Billingo organization that the API key belongs to (its tax number). Use it to confirm which company this connection reads.
- `billingo_list_bank_accounts`: List bank accounts. List the organization's bank accounts (name, account number, IBAN, SWIFT, currency). Invoices reference these.
- `billingo_list_document_blocks`: List document blocks. List document blocks: the numbered invoice series (for example one per year or per type). Invoice list filters use the block id.
- `billingo_get_currency_rate`: Get currency rate. Get the exchange rate from one currency to another as Billingo uses it (for foreign-currency invoices).
- `billingo_convert_legacy_id`: Convert legacy id. Convert an old (v2) Billingo numeric id to its v3 id. Use it when an older record id from before the v3 API is the only id you have.
- `billingo_list_partners`: List partners. List partners (customers and suppliers) with name, address, tax number and emails. Use it to find a partner id for invoice lists.
- `billingo_get_partner`: Get a partner. Get one partner by id.
- `billingo_list_products`: List products. List products and services with unit price, currency, VAT and unit. Use it to find a product id.
- `billingo_get_product`: Get a product. Get one product or service by id.
- `billingo_list_documents`: List documents. List invoices and other documents, filterable by document block, partner, payment method and status, date range and number range (each bound needs both a number and its year). Each item has invoice number, type, gross total, currency, payment status and dates.
- `billingo_get_document`: Get a document. Get one invoice or document by id: items, totals, partner, dates, payment status, cancelled flag and notification status.
- `billingo_get_document_public_url`: Get document public link. Get the public download link of one document (a PDF page anyone with the link can open). Share it only with the document's partner.
- `billingo_get_document_payments`: Get document payments. Get the payment history of one document: each recorded payment with its date, amount and method.
- `billingo_get_document_online_szamla_status`: Get NAV Online Számla status. Get the NAV Online Számla reporting status of one document: transaction id, status and any messages from NAV.

### Changes data (4)

- `billingo_create_partner`: Create a partner. Create a partner (customer or supplier) with name and address, optionally tax number, emails and bank details. Creates a new record every call.
- `billingo_update_partner`: Update a partner. Update a partner by id. Billingo's PUT requires name and address, so send both with every update.
- `billingo_create_product`: Create a product. Create a product or service with currency, VAT rate and unit, optionally net unit price. Creates a new record every call.
- `billingo_update_product`: Update a product. Update a product by id. Billingo's PUT takes the full product, so send name, currency, VAT and unit with every update.

### Your UsefulAPI plan (4)

- `billingo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `billingo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Billingo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `billingo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Billingo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `billingo_cancel_subscription`: Cancel the paid plan. Cancel every paid Billingo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run billingo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Billingo in Claude or ChatGPT?

Find unpaid invoices and their payment history. Check the NAV Online Számla status of an invoice. Share an invoice link with its customer. Look up customer records and products. Add a customer or product record. Update a customer or product record. See [what you can do](https://usefulapi.io/billingo/#uses) for the details.

### Is this an official Billingo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Billingo. The server calls the Billingo API with your own Billingo access, so it sees only the data that your account can see.

### How do I connect Billingo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Billingo by UsefulAPI** and the URL `https://billingo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Billingo API key**. Then turn on **Billingo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http billingo https://billingo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/billingo/#connect).

### How do I connect Billingo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Billingo by UsefulAPI** and the URL `https://billingo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Billingo API key**. Then install **Billingo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Billingo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Billingo API key**. See [Before you connect](https://usefulapi.io/billingo/#setup) for where to find it.

### Do I put my Billingo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Billingo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Billingo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Billingo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Billingo.

### Can the AI change my Billingo data?

Yes, if you approve it. 4 of the 18 Billingo tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`billingo_usage_status` is free). They do not change the limits of the Billingo API, which still apply. Each subscription covers this Billingo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `billingo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `billingo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `billingo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Billingo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `billingo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Billingo MCP server page](https://usefulapi.io/billingo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
