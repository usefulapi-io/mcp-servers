# Zoho Invoice MCP server

> Read invoices, customers and items; draft, mark sent, void and email invoices in Zoho Invoice. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zoho Invoice).

- Server URL: https://zoho-invoice.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zoho-invoice/

## Connect Zoho Invoice to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zoho Invoice by UsefulAPI, URL https://zoho-invoice.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zoho%20Invoice%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzoho-invoice.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zoho-invoice https://zoho-invoice.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zoho-invoice@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zoho Invoice by UsefulAPI' https://zoho-invoice.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zoho-invoice --url https://zoho-invoice.usefulapi.io/mcp`, then `codex mcp login zoho-invoice`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zoho Invoice by UsefulAPI, URL https://zoho-invoice.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zoho Invoice by UsefulAPI, URL https://zoho-invoice.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zoho-invoice.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Zoho data centre**, then sign in with your Zoho Invoice account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Pick the region where your Zoho account is hosted: the United States, the European Union, India, Australia, Japan, Canada or Saudi Arabia. This server reads your invoices, customers and items, creates invoice drafts, marks invoices as sent, voids invoices and emails invoices to customers, when you ask it to. It can do only what your Zoho user may do in Zoho Invoice. You can revoke access any time in Zoho → Settings → Connected apps.

## Example requests

- Which invoices are still unpaid, and how much is owed in total?
- Show the overdue invoices for Acme Ltd.
- Create a draft invoice for Anna Novak: 3 hours of consulting at 80 EUR per hour.
- Email invoice 982000000567114 to billing@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zoho Invoice server only.

## Tools (14)

### Read only (6)

- `zohoinvoice_list_organizations`: List organizations. List the Zoho Invoice organizations this sign-in can see, with their organization\_id. Call it first when you need an organization\_id other than the default.
- `zohoinvoice_list_invoices`: List invoices. List invoices (number, customer, date, due date, status, totals, balance). Filter by status, customer or date range.
- `zohoinvoice_get_invoice`: Get an invoice. Get one invoice with its line items, taxes, payments applied, balance, status and the customer.
- `zohoinvoice_list_contacts`: List customers. List customers (contacts of type customer): name, company, email, phone and outstanding receivables. Search by text to find one.
- `zohoinvoice_get_contact`: Get a customer. Get one customer (contact): name, company, email, phone, billing address and payment terms.
- `zohoinvoice_list_items`: List items. List the products and services you can put on an invoice (name, rate, description, tax, unit). Use an item id as a line item in zohoinvoice\_create\_invoice.

### Changes data (4)

- `zohoinvoice_create_invoice`: Create an invoice draft. Create an invoice as a DRAFT for a customer, with line items. It does not send the invoice or email the customer. Use zohoinvoice\_mark\_invoice\_sent or zohoinvoice\_email\_invoice after it is checked.
- `zohoinvoice_mark_invoice_sent`: Mark an invoice as sent. Change an invoice status to sent. It does not email the customer. Calling it again on a sent invoice changes nothing.
- `zohoinvoice_void_invoice`: Void an invoice. Void an invoice: it stays in the books with a void status and no balance is due. Use it to cancel an invoice that was sent.
- `zohoinvoice_email_invoice`: Email an invoice to the customer. Email an invoice to one or more addresses, with an optional PDF attachment. The customer receives the email at once; it cannot be recalled.

### Your UsefulAPI plan (4)

- `zohoinvoice_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zohoinvoice_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zoho Invoice tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zohoinvoice_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zoho Invoice (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zohoinvoice_cancel_subscription`: Cancel the paid plan. Cancel every paid Zoho Invoice subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zohoinvoice\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zoho Invoice in Claude or ChatGPT?

Review unpaid and overdue invoices. Look up a customer and its details. Find the items to put on an invoice. Draft an invoice for a customer. Send a checked invoice to the customer. Cancel a sent invoice. See [what you can do](https://usefulapi.io/zoho-invoice/#uses) for the details.

### Is this an official Zoho Invoice product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zoho Invoice. The server calls the Zoho Invoice API with your own Zoho Invoice access, so it sees only the data that your account can see.

### How do I connect Zoho Invoice to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zoho Invoice by UsefulAPI** and the URL `https://zoho-invoice.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zoho data centre**, then sign in to **Zoho Invoice** and approve the access. Then turn on **Zoho Invoice by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zoho-invoice https://zoho-invoice.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zoho-invoice/#connect).

### How do I connect Zoho Invoice to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zoho Invoice by UsefulAPI** and the URL `https://zoho-invoice.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zoho data centre**, then sign in to **Zoho Invoice** and approve the access. Then install **Zoho Invoice by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zoho Invoice MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Zoho Invoice account. You sign in to Zoho Invoice and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Zoho data centre**, then sign in with your Zoho Invoice account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zoho Invoice credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zoho Invoice API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Zoho Invoice at any time.

### Can the AI change my Zoho Invoice data?

Yes, if you approve it. 4 of the 10 Zoho Invoice tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zohoinvoice_usage_status` is free). They do not change the limits of the Zoho Invoice API, which still apply. Each subscription covers this Zoho Invoice server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zohoinvoice_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zohoinvoice_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zohoinvoice_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zoho Invoice tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zohoinvoice_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zoho Invoice MCP server page](https://usefulapi.io/zoho-invoice/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
