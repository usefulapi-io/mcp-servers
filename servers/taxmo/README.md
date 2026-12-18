# Taxmo MCP server

> Read VAT filings, invoices and bookkeeping entries; add time entries and hours in Taxmo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Taxmo).

- Server URL: https://taxmo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/taxmo/

## Connect Taxmo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Taxmo by UsefulAPI, URL https://taxmo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Taxmo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftaxmo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http taxmo https://taxmo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install taxmo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Taxmo by UsefulAPI' https://taxmo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add taxmo --url https://taxmo.usefulapi.io/mcp`, then `codex mcp login taxmo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Taxmo by UsefulAPI, URL https://taxmo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Taxmo by UsefulAPI, URL https://taxmo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://taxmo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Taxmo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Taxmo open **API Access** and create a key. Choose **read** to read your data (it works for every read tool), and **write** to add time entries or hours. Your account needs a Starter plan or higher. Your key is used only to call the Taxmo API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What is my VAT position for quarter 2 of 2026?
- Which invoices are overdue, and who are they for?
- Log 3.5 hours on project 12 for today, billable, with the description 'Sprint review'.
- Give me the annual summary for 2026: revenue, expenses and VAT per quarter.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Taxmo server only.

## Tools (17)

### Read only (11)

- `taxmo_get_profile`: Get the business profile. Get the business profile of the connected Taxmo account (name, KvK number, VAT number, address). Scope: read. GET /api/v1/profile. Good first call to confirm the connection.
- `taxmo_list_entries`: List bookkeeping entries. List bookkeeping entries (booked income and expense lines with their VAT category), optionally for one quarter and year. Scope: entries or read.
- `taxmo_get_vat_filing`: Get a VAT filing. Get the VAT (BTW) filing for one quarter: the amounts per VAT grid row and the total to pay or to receive. Scope: reports or read.
- `taxmo_get_annual_summary`: Get an annual summary. Get the annual summary for one year: revenue, expenses and VAT per quarter. Scope: reports or read.
- `taxmo_list_invoices`: List invoices. List the invoices of the account (number, customer, date, total, status). Scope: invoices or read.
- `taxmo_get_invoice`: Get an invoice. Get one invoice with its lines, payments and payment status (draft, open, overdue, partially\_paid or paid). Scope: invoices or read. Dutch accounts.
- `taxmo_get_invoice_by_external_id`: Get an invoice by your id. Get one invoice by the externalId you set when you created it in your own system. Scope: invoices or read. Dutch accounts.
- `taxmo_list_contacts`: List contacts. List the customer and supplier contacts of the account. Scope: invoices or read. Dutch accounts.
- `taxmo_get_contact`: Get a contact. Get one contact by its Taxmo id. Scope: invoices or read. Dutch accounts.
- `taxmo_get_contact_by_external_id`: Get a contact by your id. Get one contact by the externalId you set when you created it in your own system. Scope: invoices or read. Dutch accounts.
- `taxmo_list_projects`: List projects. List the time-tracking projects. Use the id of a project as projectId in taxmo\_add\_time\_entry. Scope: write (the docs list write for this GET; read may also work).

### Changes data (2)

- `taxmo_add_time_entry`: Add a time entry. Add one time entry to a project. This creates a new record each call (no duplicate check): call it once per entry. Scope: write.
- `taxmo_log_hours`: Log hours (urencriterium). Add hours to the urencriterium hours log (Netherlands only). This creates a new record each call (no duplicate check): call it once per entry. Scope: write.

### Your UsefulAPI plan (4)

- `taxmo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `taxmo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Taxmo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `taxmo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Taxmo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `taxmo_cancel_subscription`: Cancel the paid plan. Cancel every paid Taxmo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run taxmo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Taxmo in Claude or ChatGPT?

Check the VAT position for a quarter. Review the annual summary. Find overdue invoices. Look up invoices and contacts by your own id. Log time or hours. See [what you can do](https://usefulapi.io/taxmo/#uses) for the details.

### Is this an official Taxmo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Taxmo. The server calls the Taxmo API with your own Taxmo access, so it sees only the data that your account can see.

### How do I connect Taxmo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Taxmo by UsefulAPI** and the URL `https://taxmo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Taxmo API key**. Then turn on **Taxmo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http taxmo https://taxmo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/taxmo/#connect).

### How do I connect Taxmo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Taxmo by UsefulAPI** and the URL `https://taxmo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Taxmo API key**. Then install **Taxmo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Taxmo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Taxmo API key**. See [Before you connect](https://usefulapi.io/taxmo/#setup) for where to find it.

### Do I put my Taxmo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Taxmo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Taxmo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Taxmo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Taxmo.

### Can the AI change my Taxmo data?

Yes, if you approve it. 2 of the 13 Taxmo tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`taxmo_usage_status` is free). They do not change the limits of the Taxmo API, which still apply. Each subscription covers this Taxmo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `taxmo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `taxmo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `taxmo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Taxmo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `taxmo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Taxmo MCP server page](https://usefulapi.io/taxmo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
