# Kolleno MCP server

> Read customers, invoices, payments and chasing emails; update customers and invoices in Kolleno. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kolleno).

- Server URL: https://kolleno.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kolleno/

## Connect Kolleno to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kolleno by UsefulAPI, URL https://kolleno.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kolleno%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkolleno.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kolleno https://kolleno.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kolleno@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kolleno by UsefulAPI' https://kolleno.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kolleno --url https://kolleno.usefulapi.io/mcp`, then `codex mcp login kolleno`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kolleno by UsefulAPI, URL https://kolleno.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kolleno by UsefulAPI, URL https://kolleno.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kolleno.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Kolleno → **Personal settings → API keys**. The Client Secret is shown only once, in the link Kolleno emails you. The key is used only to call the API on your behalf.

## Example requests

- Which customers have overdue invoices, and how much do they owe?
- Show the open invoices for this customer and their payment status.
- Pause chasing on this invoice until the promised payment date.
- Which chasing emails did Kolleno send to this customer last month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kolleno server only.

## Tools (24)

### Read only (16)

- `kolleno_list_companies`: List companies. List the companies this API key can access. Call this first: most other tools need a company id.
- `kolleno_get_company`: Get a company. Get one company by id: name, address and currency.
- `kolleno_list_customers`: List customers. List the customers of a company, with balance, warning level and chasing status. Filter by your own external reference or source id.
- `kolleno_get_customer`: Get a customer. Get one customer by id: balance, currency, pause\_chasing, warning\_level, tags and extra\_data.
- `kolleno_get_customer_portal_url`: Get customer portal link. Get the link to the customer's self-service portal (where they can view invoices and pay). The link is for the customer only.
- `kolleno_list_invoices`: List invoices. List invoices of a company. Filter by customer, payment status, last modified time or your own external id. Start here to find overdue invoices (payment\_status).
- `kolleno_get_invoice`: Get an invoice. Get one invoice by id: amount, balance, due date, payment status, pause\_chasing, persons and tags.
- `kolleno_list_credit_notes`: List credit notes. List the credit notes of one customer.
- `kolleno_get_credit_note`: Get a credit note. Get one credit note of a customer by id.
- `kolleno_list_transactions`: List transactions. List the payment transactions of one customer (money received or sent against the account).
- `kolleno_list_matches`: List payment matches. List the matches between bank payments and invoices of a company (reconciliation). Filter by status, bank account or modified time.
- `kolleno_get_match`: Get a payment match. Get one payment match by id.
- `kolleno_list_customer_persons`: List contacts of a customer. List the contact persons (name, email, phone) of one customer.
- `kolleno_list_emails_sent`: List chasing emails sent. List the chasing emails Kolleno sent: to which customer, for which invoice, and at which step.
- `kolleno_list_tags`: List tags. List the tags of a company, which label customers and invoices.
- `kolleno_list_workflows`: List chasing workflows. List the chasing workflows of a company and whether each is active.

### Changes data (4)

- `kolleno_create_customer`: Create a customer. Create a customer in a company. Only name is required. Use source\_id to keep your own id for the customer.
- `kolleno_update_customer`: Update a customer. Change selected fields of a customer, such as pause\_chasing, warning\_level or the address. Fields you leave out stay as they are. Does not change extra\_data (use kolleno\_update\_customer\_custom\_fields).
- `kolleno_update_customer_custom_fields`: Update customer custom fields. Set custom field values on one customer (for example upsell: true, amount\_requested: 10.12). Only the keys you send change.
- `kolleno_update_invoice`: Update an invoice. Change selected fields of an invoice: pause\_chasing (stop or restart chasing), date\_due or description. Fields you leave out stay as they are. Does not change the payment status or extra\_data.

### Your UsefulAPI plan (4)

- `kolleno_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kolleno_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kolleno tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kolleno_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kolleno (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kolleno_cancel_subscription`: Cancel the paid plan. Cancel every paid Kolleno subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kolleno\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kolleno in Claude or ChatGPT?

List overdue invoices and what they owe. Review a customer's balance and chasing status. Check chasing emails and workflows. Reconcile bank payments with invoices. Pause chasing or change an invoice due date. Set custom fields on a customer. See [what you can do](https://usefulapi.io/kolleno/#uses) for the details.

### Is this an official Kolleno product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kolleno. The server calls the Kolleno API with your own Kolleno access, so it sees only the data that your account can see.

### How do I connect Kolleno to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kolleno by UsefulAPI** and the URL `https://kolleno.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client Secret**. Then turn on **Kolleno by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kolleno https://kolleno.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kolleno/#connect).

### How do I connect Kolleno to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kolleno by UsefulAPI** and the URL `https://kolleno.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client Secret**. Then install **Kolleno by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kolleno MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/kolleno/#setup) for where to find them.

### Do I put my Kolleno key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kolleno credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kolleno API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kolleno.

### Can the AI change my Kolleno data?

Yes, if you approve it. 4 of the 20 Kolleno tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kolleno_usage_status` is free). They do not change the limits of the Kolleno API, which still apply. Each subscription covers this Kolleno server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kolleno_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kolleno_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kolleno_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kolleno tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kolleno_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kolleno MCP server page](https://usefulapi.io/kolleno/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
