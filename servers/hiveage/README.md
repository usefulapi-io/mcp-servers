# Hiveage MCP server

> Manage Hiveage clients, invoices, estimates and payments; send invoices and record payments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hiveage).

- Server URL: https://hiveage.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hiveage/

## Connect Hiveage to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hiveage by UsefulAPI, URL https://hiveage.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hiveage%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhiveage.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hiveage https://hiveage.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hiveage@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hiveage by UsefulAPI' https://hiveage.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hiveage --url https://hiveage.usefulapi.io/mcp`, then `codex mcp login hiveage`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hiveage by UsefulAPI, URL https://hiveage.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hiveage by UsefulAPI, URL https://hiveage.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hiveage.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hiveage subdomain** and **Hiveage API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your subdomain is the part before **.hiveage.com** in your account address. Find the API key in Hiveage **Launchpad \> Your Global Profile**; it acts with your own permissions. Your key is used only to call the Hiveage API on your behalf; it is never shown to anyone.

## Example requests

- Which invoices are overdue or still unpaid, and what is the total outstanding?
- Show all invoices and estimates for the client Acme Inc.
- Record a $500 bank transfer payment on invoice IN-014.
- Create a draft invoice for Acme Inc for 10 hours of consulting at $120.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Hiveage server only.

## Tools (32)

### Read only (17)

- `hiveage_list_connections`: List connections. List connections: the companies, clients and vendors in the account's network, sorted by name. Each has a hash\_key (used by other tools) and a numeric id (used as connection\_id when creating invoices).
- `hiveage_get_connection`: Get connection. Get one connection (client, vendor or company) by hash\_key.
- `hiveage_list_connection_invoices`: List a connection's invoices. List the invoices of one connection (client), by date.
- `hiveage_list_connection_estimates`: List a connection's estimates. List the estimates of one connection (client).
- `hiveage_list_connection_recurring_invoices`: List a connection's recurring invoices. List the recurring invoice profiles of one connection (client).
- `hiveage_list_contacts`: List contacts. List the contacts (people with an email address for sending statements) of a connection.
- `hiveage_get_contact`: Get contact. Get one contact of a connection by its numeric id.
- `hiveage_list_invoices`: List invoices. List invoices (state draft, viewed, sent, paid or partial) with totals, sorted by date.
- `hiveage_get_invoice`: Get invoice. Get one invoice by hash\_key, with its line items, taxes, discounts and shipping.
- `hiveage_list_estimates`: List estimates. List estimates (quotes), sorted by date.
- `hiveage_get_estimate`: Get estimate. Get one estimate by hash\_key, with its line items.
- `hiveage_list_recurring_invoices`: List recurring invoices. List recurring invoice profiles (interval, next billing date, occurrences).
- `hiveage_get_recurring_invoice`: Get recurring invoice. Get one recurring invoice profile by hash\_key.
- `hiveage_list_recurring_invoice_invoices`: List invoices generated by a recurring invoice. List the invoices a recurring invoice profile has generated.
- `hiveage_list_payments`: List invoice payments. List the payments entered on an invoice.
- `hiveage_get_payment`: Get payment. Get one payment of an invoice by its numeric id.
- `hiveage_list_categories`: List saved items, expense, task or trip categories. List the saved line-item templates: kind items (saved items with price and unit), expenses, tasks (with rate) or trips (with rate).

### Changes data (11)

- `hiveage_create_connection`: Create connection. WRITE: create a new connection (client, vendor or company) in the account. For an organization give `name`; for an individual give first\_name and last\_name.
- `hiveage_create_contact`: Create contact. WRITE: add a contact (name and email, used when sending statements) to a connection.
- `hiveage_update_contact`: Update contact. WRITE: change fields of a contact (only the fields you pass are sent).
- `hiveage_create_invoice`: Create invoice. WRITE: create an invoice (starts as a draft; nothing is emailed) for a connection. statement\_no must be unique. connection\_id is the numeric `id` from hiveage\_list\_connections.
- `hiveage_create_estimate`: Create estimate. WRITE: create an estimate (quote; starts as a draft, nothing is emailed) for a connection. statement\_no must be unique.
- `hiveage_record_payment`: Record invoice payment. WRITE: enter a payment received on an invoice (changes its paid and due totals). Offline payments (cash, check, bank\_transfer) are saved as unrealized until marked realized.
- `hiveage_mark_payment_realized`: Mark payment realized. WRITE: mark an offline (unrealized) payment as realized, so it counts as received.
- `hiveage_create_saved_item`: Create saved item. WRITE: save a reusable line item (name, price, unit) for statements.
- `hiveage_send_invoice`: Send invoice by email. WRITE, SENDS EMAIL: email an invoice to the client (the default invoice template to the connection's contacts, or a custom recipient/subject/message). Cannot be undone.
- `hiveage_send_invoice_reminder`: Send invoice reminder by email. WRITE, SENDS EMAIL: email a payment reminder for an invoice (default reminder template, or custom). Cannot be undone.
- `hiveage_send_estimate`: Send estimate by email. WRITE, SENDS EMAIL: email an estimate to the client (default template, or custom). Cannot be undone.

### Your UsefulAPI plan (4)

- `hiveage_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hiveage_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hiveage tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hiveage_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hiveage (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hiveage_cancel_subscription`: Cancel the paid plan. Cancel every paid Hiveage subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hiveage\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hiveage in Claude or ChatGPT?

Find unpaid invoices and the total outstanding. See everything for one client. Review recurring invoices and saved items. Add a client and create a draft invoice or estimate. Record a payment on an invoice. Email an invoice, a reminder or an estimate. See [what you can do](https://usefulapi.io/hiveage/#uses) for the details.

### Is this an official Hiveage product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hiveage. The server calls the Hiveage API with your own Hiveage access, so it sees only the data that your account can see.

### How do I connect Hiveage to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hiveage by UsefulAPI** and the URL `https://hiveage.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hiveage subdomain** and **Hiveage API key**. Then turn on **Hiveage by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hiveage https://hiveage.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hiveage/#connect).

### How do I connect Hiveage to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hiveage by UsefulAPI** and the URL `https://hiveage.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hiveage subdomain** and **Hiveage API key**. Then install **Hiveage by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hiveage MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hiveage subdomain** and **Hiveage API key**. See [Before you connect](https://usefulapi.io/hiveage/#setup) for where to find them.

### Do I put my Hiveage key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hiveage subdomain** and **Hiveage API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hiveage credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hiveage API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hiveage.

### Can the AI change my Hiveage data?

Yes, if you approve it. 11 of the 28 Hiveage tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hiveage_usage_status` is free). They do not change the limits of the Hiveage API, which still apply. Each subscription covers this Hiveage server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hiveage_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hiveage_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hiveage_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hiveage tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hiveage_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hiveage MCP server page](https://usefulapi.io/hiveage/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
