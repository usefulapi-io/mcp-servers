# Robaws MCP server

> Read clients, offers, work orders and invoices; create clients and leads in Robaws. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Robaws).

- Server URL: https://robaws.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/robaws/

## Connect Robaws to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Robaws by UsefulAPI, URL https://robaws.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Robaws%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frobaws.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http robaws https://robaws.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install robaws@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Robaws by UsefulAPI' https://robaws.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add robaws --url https://robaws.usefulapi.io/mcp`, then `codex mcp login robaws`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Robaws by UsefulAPI, URL https://robaws.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Robaws by UsefulAPI, URL https://robaws.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://robaws.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Robaws API access key** and **Robaws API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a separate user in Robaws for this connection and give it only the modules you need. Open that user's profile page to create its access key and secret. Your key and secret are used only to call the Robaws API on your behalf; they are never shown to anyone.

## Example requests

- Which offers are still open for client Smith & Sons, and what is their total?
- List the work orders planned for next Monday and who is assigned to each.
- Find the article with number 4521 and show its current price.
- Create a lead named Jane de Vries with the e-mail address jane@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Robaws server only.

## Tools (19)

### Read only (14)

- `robaws_whoami`: Show the connected Robaws user. Show the Robaws user, tenant, permissions and companies that the connected API credentials belong to. Good first call to check the connection.
- `robaws_search_clients`: Search clients. Search Robaws clients (customers and leads) by text, e-mail, VAT number or logic id. Returns one page of client records.
- `robaws_get_client`: Get a client. Get one Robaws client by id, with its address, billing settings and extra fields.
- `robaws_search_offers`: Search offers. Search Robaws offers (quotations) by text, client or project. Returns one page of offers.
- `robaws_get_offer`: Get an offer. Get one Robaws offer by id, with its lines and totals.
- `robaws_search_work_orders`: Search work orders. Search Robaws work orders by text, date range, client, project or assigned employee. Returns one page of work orders.
- `robaws_get_work_order`: Get a work order. Get one Robaws work order by id, with its time, material and line entries.
- `robaws_search_sales_invoices`: Search sales invoices. Search Robaws sales invoices by text, date range or client. Returns one page of invoices.
- `robaws_get_sales_invoice`: Get a sales invoice. Get one Robaws sales invoice by id, with its lines and totals.
- `robaws_search_projects`: Search projects. Search Robaws projects by text, logic id or client. Returns one page of projects.
- `robaws_get_project`: Get a project. Get one Robaws project by id.
- `robaws_search_articles`: Search articles. Search Robaws articles (products and services) by name or article number. Returns one page of articles.
- `robaws_get_article`: Get an article. Get one Robaws article by id, with its prices and calculation settings.
- `robaws_search_suppliers`: Search suppliers. Search Robaws suppliers by text. Returns one page of suppliers.

### Changes data (1)

- `robaws_create_client`: Create a client. Create a Robaws client, or a lead when status is set to a status configured in Robaws. Creates a new record on every call (not idempotent).

### Your UsefulAPI plan (4)

- `robaws_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `robaws_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Robaws tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `robaws_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Robaws (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `robaws_cancel_subscription`: Cancel the paid plan. Cancel every paid Robaws subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run robaws\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Robaws in Claude or ChatGPT?

Check the open offers of a client. Plan the work orders for a date range. Review recent sales invoices. Find an article and its price. Add a new client or lead. Confirm the connection and open a project. See [what you can do](https://usefulapi.io/robaws/#uses) for the details.

### Is this an official Robaws product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Robaws. The server calls the Robaws API with your own Robaws access, so it sees only the data that your account can see.

### How do I connect Robaws to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Robaws by UsefulAPI** and the URL `https://robaws.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Robaws API access key** and **Robaws API secret**. Then turn on **Robaws by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http robaws https://robaws.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/robaws/#connect).

### How do I connect Robaws to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Robaws by UsefulAPI** and the URL `https://robaws.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Robaws API access key** and **Robaws API secret**. Then install **Robaws by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Robaws MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Robaws API access key** and **Robaws API secret**. See [Before you connect](https://usefulapi.io/robaws/#setup) for where to find them.

### Do I put my Robaws key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Robaws API access key** and **Robaws API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Robaws credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Robaws API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Robaws.

### Can the AI change my Robaws data?

Yes, if you approve it. 1 of the 15 Robaws tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`robaws_usage_status` is free). They do not change the limits of the Robaws API, which still apply. Each subscription covers this Robaws server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `robaws_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `robaws_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `robaws_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Robaws tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `robaws_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Robaws MCP server page](https://usefulapi.io/robaws/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
