# Tharstern MCP server

> Read jobs, estimates, orders, invoices, stock and prices in Tharstern. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tharstern).

- Server URL: https://tharstern.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tharstern/

## Connect Tharstern to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tharstern by UsefulAPI, URL https://tharstern.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tharstern%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftharstern.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tharstern https://tharstern.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tharstern@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tharstern by UsefulAPI' https://tharstern.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tharstern --url https://tharstern.usefulapi.io/mcp`, then `codex mcp login tharstern`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tharstern by UsefulAPI, URL https://tharstern.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tharstern by UsefulAPI, URL https://tharstern.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tharstern.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tharstern user email** and **Tharstern password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your password is sent once to Tharstern to get an API token. Only the token is kept, and the password is never stored. The token is sent as the **Authentication** header.

## Example requests

- Which jobs are due this week, and which of them are not yet finished?
- Show the estimates created this month that are still waiting for a decision.
- What is the price of product 1042 for a quantity of 500?
- Which purchase orders are still open with our suppliers?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tharstern server only.

## Tools (23)

### Read only (19)

- `tharstern_list_customers`: List customers. List or search customers, with optional delivery addresses and custom fields. Use dbTimeStamp to sync changes.
- `tharstern_list_suppliers`: List suppliers. List suppliers, optionally by id, code or tax registration number.
- `tharstern_list_estimates`: List estimates. Search estimates (quotes) by reference, customer, dates, status or custom status.
- `tharstern_list_jobs`: List jobs. Search production jobs by number, customer, dates and progress flags (completed, delivered, invoiced).
- `tharstern_list_orders`: List sales orders. Search sales orders by number, customer, dates or status.
- `tharstern_list_delivery_notes`: List delivery notes. Search delivery notes by number, order, job, status or last change date.
- `tharstern_list_invoices`: List invoices. List sales invoices by number, job, order, customer or date range.
- `tharstern_list_purchase_orders`: List purchase orders. List purchase orders filtered by status.
- `tharstern_list_products`: List products and stock. Search the product inventory, including stock balances and optionally locations.
- `tharstern_get_product_price`: Get product price. Get the price of one product for a quantity, optionally for one customer.
- `tharstern_list_stock_locations`: List stock locations. List stock locations, optionally with their contents.
- `tharstern_list_projects`: List projects. Search projects by number, customer, title or required date.
- `tharstern_list_tasks`: List tasks. List tasks, optionally open only, and filter by assignee, customer or project.
- `tharstern_list_notes`: List notes. List notes, optionally for one module (for example Jobs or SalesOrders) and date range.
- `tharstern_list_operators`: List operators. List shop-floor operators, optionally by department.
- `tharstern_list_working_operations`: List working operations. List operations that operators are working on now or worked on, by job, resource or operator.
- `tharstern_list_milestones`: List milestone definitions. List all job milestone definitions, to read milestone names and values.
- `tharstern_list_currencies`: List currencies. List the currencies defined on the Tharstern system.
- `tharstern_get_licence`: Get licence details. Get the Tharstern licence: version, company name, number of users and operators, expiry and enabled modules.

### Your UsefulAPI plan (4)

- `tharstern_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tharstern_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tharstern tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tharstern_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tharstern (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tharstern_cancel_subscription`: Cancel the paid plan. Cancel every paid Tharstern subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tharstern\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tharstern in Claude or ChatGPT?

Check jobs due this week. Follow estimates waiting for a decision. Price a product for a quantity. Check stock and open purchase orders. See what operators are working on. Review invoices and delivery notes. See [what you can do](https://usefulapi.io/tharstern/#uses) for the details.

### Is this an official Tharstern product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tharstern. The server calls the Tharstern API with your own Tharstern access, so it sees only the data that your account can see.

### How do I connect Tharstern to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tharstern by UsefulAPI** and the URL `https://tharstern.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tharstern user email** and **Tharstern password**. Then turn on **Tharstern by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tharstern https://tharstern.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tharstern/#connect).

### How do I connect Tharstern to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tharstern by UsefulAPI** and the URL `https://tharstern.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tharstern user email** and **Tharstern password**. Then install **Tharstern by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tharstern MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tharstern user email** and **Tharstern password**. See [Before you connect](https://usefulapi.io/tharstern/#setup) for where to find them.

### Do I put my Tharstern key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tharstern user email** and **Tharstern password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tharstern credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tharstern API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tharstern.

### Can the AI change my Tharstern data?

All 19 Tharstern tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tharstern_usage_status` is free). They do not change the limits of the Tharstern API, which still apply. Each subscription covers this Tharstern server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tharstern_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tharstern_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tharstern_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tharstern tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tharstern_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tharstern MCP server page](https://usefulapi.io/tharstern/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
