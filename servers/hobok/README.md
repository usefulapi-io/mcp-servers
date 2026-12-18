# Hobok MCP server

> Read invoices, customers and products; issue invoices and record payments in Hobok. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hobok).

- Server URL: https://hobok.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hobok/

## Connect Hobok to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hobok by UsefulAPI, URL https://hobok.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hobok%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhobok.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hobok https://hobok.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hobok@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hobok by UsefulAPI' https://hobok.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hobok --url https://hobok.usefulapi.io/mcp`, then `codex mcp login hobok`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hobok by UsefulAPI, URL https://hobok.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hobok by UsefulAPI, URL https://hobok.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hobok.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hobok API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Hobok → **Inställningar → API**. Hobok shows the key only once. The API needs the Plus plan. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are still open, and what is their total?
- Issue an invoice to customer 12 for 3 hours of consulting at 800 SEK, due in 30 days.
- Mark invoice 2026-0042 as paid by Swish today.
- List the saved products with their prices.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hobok server only.

## Tools (15)

### Read only (6)

- `hobok_get_me`: Get the connected hobby business. Show the hobby business this API key is bound to, the plan, the next invoice number, the payment terms and the currency.
- `hobok_list_payment_methods`: List payment methods. List the payment method values that hobok\_mark\_invoice\_paid accepts. Each value is in Swedish and is printed on the receipt.
- `hobok_list_invoices`: List invoices. List invoices, optionally by status (sent, paid, credited). Each invoice has its number, buyer, lines, totals and dates.
- `hobok_get_invoice`: Get an invoice. Fetch one invoice with its lines, totals, status and emails sent.
- `hobok_list_clients`: List customers. List the saved customers of the hobby business. Use an id from this list as client\_id in hobok\_create\_invoice.
- `hobok_list_products`: List products. List the saved products and services of the hobby business, with their prices.

### Changes data (5)

- `hobok_create_invoice`: Issue an invoice. Issue an invoice with status sent. It takes the next invoice number, which cannot be reused. Give client\_id for a saved customer, or buyer for a one-off buyer, not both. VAT is always 0. The invoice is emailed only when send\_email is true. POST /v1/invoices with an Idempotency-Key. Retrying the same request with the same key does not issue a second invoice. Two separate invoices with the same content need different idempotency\_key values, or the second call returns the first invoice. A network or timeout error does not say whether the record was saved: list the records first before you retry.
- `hobok_mark_invoice_paid`: Mark an invoice paid. Record that a sent invoice was paid. Hobok creates the receipt and books the income for the year. Only a sent invoice can be marked paid; any other status returns 409. POST /v1/invoices/{local\_id}/mark-paid with an Idempotency-Key. Use hobok\_list\_payment\_methods for payment\_method values. A network or timeout error does not say whether the record was saved: list the records first before you retry.
- `hobok_email_receipt`: Email a receipt. Queue the payment receipt of a paid invoice for delivery to the buyer. A 200 means queued, not delivered. The API has no idempotency key here: a retry can send the receipt twice, so check hobok\_get\_invoice first.
- `hobok_create_client`: Add a customer. Add a saved customer with a name and optional address and contact fields. POST /v1/clients. Hobok documents no idempotency key here. A network or timeout error does not say whether the record was saved: list the records first before you retry.
- `hobok_create_product`: Add a product. Add a saved product or service with its price in SEK. POST /v1/products. Hobok documents no idempotency key here. A network or timeout error does not say whether the record was saved: list the records first before you retry.

### Your UsefulAPI plan (4)

- `hobok_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hobok_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hobok tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hobok_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hobok (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hobok_cancel_subscription`: Cancel the paid plan. Cancel every paid Hobok subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hobok\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hobok in Claude or ChatGPT?

Find open invoices and their totals. Issue an invoice to a saved customer. Record a payment on a sent invoice. Keep saved customers and products up to date. See [what you can do](https://usefulapi.io/hobok/#uses) for the details.

### Is this an official Hobok product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hobok. The server calls the Hobok API with your own Hobok access, so it sees only the data that your account can see.

### How do I connect Hobok to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hobok by UsefulAPI** and the URL `https://hobok.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hobok API key**. Then turn on **Hobok by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hobok https://hobok.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hobok/#connect).

### How do I connect Hobok to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hobok by UsefulAPI** and the URL `https://hobok.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hobok API key**. Then install **Hobok by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hobok MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hobok API key**. See [Before you connect](https://usefulapi.io/hobok/#setup) for where to find it.

### Do I put my Hobok key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hobok API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hobok credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hobok API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hobok.

### Can the AI change my Hobok data?

Yes, if you approve it. 5 of the 11 Hobok tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hobok_usage_status` is free). They do not change the limits of the Hobok API, which still apply. Each subscription covers this Hobok server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hobok_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hobok_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hobok_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hobok tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hobok_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hobok MCP server page](https://usefulapi.io/hobok/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
