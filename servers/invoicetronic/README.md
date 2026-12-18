# Invoicetronic MCP server

> Read companies, invoices, SDI updates, logs and webhooks in Invoicetronic. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Invoicetronic).

- Server URL: https://invoicetronic.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/invoicetronic/

## Connect Invoicetronic to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Invoicetronic by UsefulAPI, URL https://invoicetronic.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Invoicetronic%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finvoicetronic.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http invoicetronic https://invoicetronic.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install invoicetronic@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Invoicetronic by UsefulAPI' https://invoicetronic.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add invoicetronic --url https://invoicetronic.usefulapi.io/mcp`, then `codex mcp login invoicetronic`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Invoicetronic by UsefulAPI, URL https://invoicetronic.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Invoicetronic by UsefulAPI, URL https://invoicetronic.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://invoicetronic.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Invoicetronic API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Invoicetronic Dashboard → **API keys**. Use a **test key** (ik_test_…) to try the sandbox first, or a **live key** (ik_live_…) to read your real invoices. This server only reads: it never sends or validates an invoice. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many invoices and signatures do I have left on my Invoicetronic account?
- Which of my sent invoices were rejected by SDI this month, and why?
- Show the SDI status history of the invoice with identifier 234234234.
- Download the XML of the last invoice I received from my supplier.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Invoicetronic server only.

## Tools (21)

### Read only (17)

- `invoicetronic_account_status`: Account status. Show the operations (invoices and validations) and signatures left on this API key, plus whether the key is a restricted sub-key. Call this first when a send fails with HTTP 403.
- `invoicetronic_list_companies`: List companies. List the companies (senders and receivers of invoices) on the account, with optional free-text search across name, VAT number and fiscal code.
- `invoicetronic_get_company`: Get company. Get one company by its Invoicetronic id.
- `invoicetronic_find_company_by_vat`: Find company by VAT. Get one company by its VAT number (partita IVA, or a foreign VAT number) or fiscal code.
- `invoicetronic_list_sent_invoices`: List sent invoices. List outgoing invoices with filters: company, SDI identifier, parties, document number, dates and latest SDI state (for example Consegnato, Scartato). Set include\_payload to add the XML payload.
- `invoicetronic_get_sent_invoice`: Get sent invoice. Get one outgoing invoice by its Invoicetronic id, with its latest SDI state.
- `invoicetronic_get_sent_invoice_by_identifier`: Get sent invoice by identifier. Get one outgoing invoice by its SDI identifier.
- `invoicetronic_get_sent_invoice_payload`: Get sent invoice payload. Get only the XML payload of an outgoing invoice.
- `invoicetronic_list_received_invoices`: List received invoices. List incoming invoices from suppliers, with filters: company, unread only, parties, document number, dates and free text.
- `invoicetronic_get_received_invoice`: Get received invoice. Get one incoming invoice by its Invoicetronic id.
- `invoicetronic_get_received_invoice_payload`: Get received invoice payload. Get only the XML payload of an incoming invoice.
- `invoicetronic_list_sdi_updates`: List SDI updates. List the SDI status updates (notifications) of invoices: delivered, rejected and similar states, with the full history of transitions. Filter by send\_id to see one invoice.
- `invoicetronic_get_sdi_update`: Get SDI update. Get one SDI status update by its id.
- `invoicetronic_list_events`: List API events. List the API request log (endpoint, method, status code, success) for debugging. Kept for 15 days.
- `invoicetronic_list_webhooks`: List webhooks. List the webhook subscriptions of the account. The signing secret is never returned.
- `invoicetronic_get_webhook`: Get webhook. Get one webhook subscription by id. The signing secret is never returned.
- `invoicetronic_list_webhook_history`: List webhook deliveries. List webhook delivery attempts with their status codes and errors, to see why a webhook failed. Kept for 15 days.

### Your UsefulAPI plan (4)

- `invoicetronic_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `invoicetronic_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Invoicetronic tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `invoicetronic_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Invoicetronic (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `invoicetronic_cancel_subscription`: Cancel the paid plan. Cancel every paid Invoicetronic subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run invoicetronic\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Invoicetronic in Claude or ChatGPT?

Check the operations left on the API key. Find sent invoices that SDI rejected. Look up a customer by VAT number. Retrieve the XML of supplier invoices. Trace failed API calls and webhook deliveries. See [what you can do](https://usefulapi.io/invoicetronic/#uses) for the details.

### Is this an official Invoicetronic product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Invoicetronic. The server calls the Invoicetronic API with your own Invoicetronic access, so it sees only the data that your account can see.

### How do I connect Invoicetronic to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Invoicetronic by UsefulAPI** and the URL `https://invoicetronic.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Invoicetronic API key**. Then turn on **Invoicetronic by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http invoicetronic https://invoicetronic.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/invoicetronic/#connect).

### How do I connect Invoicetronic to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Invoicetronic by UsefulAPI** and the URL `https://invoicetronic.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Invoicetronic API key**. Then install **Invoicetronic by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Invoicetronic MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Invoicetronic API key**. See [Before you connect](https://usefulapi.io/invoicetronic/#setup) for where to find it.

### Do I put my Invoicetronic key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Invoicetronic API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Invoicetronic credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Invoicetronic API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Invoicetronic.

### Can the AI change my Invoicetronic data?

All 17 Invoicetronic tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`invoicetronic_usage_status` is free). They do not change the limits of the Invoicetronic API, which still apply. Each subscription covers this Invoicetronic server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `invoicetronic_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `invoicetronic_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `invoicetronic_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Invoicetronic tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `invoicetronic_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Invoicetronic MCP server page](https://usefulapi.io/invoicetronic/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
