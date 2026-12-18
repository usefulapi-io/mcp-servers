# Noona MCP server

> Read appointments, customers, staff, services, products, payments and vouchers in Noona. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Noona).

- Server URL: https://noona.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/noona/

## Connect Noona to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Noona by UsefulAPI, URL https://noona.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Noona%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnoona.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http noona https://noona.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install noona@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Noona by UsefulAPI' https://noona.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add noona --url https://noona.usefulapi.io/mcp`, then `codex mcp login noona`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Noona by UsefulAPI, URL https://noona.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Noona by UsefulAPI, URL https://noona.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://noona.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Noona app's client ID and secret, then sign in with your Noona account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the Noona HQ user who has the **Owner** role for your business. Sign in at **developers.noona.app** with that user and click **Create New Application**. Enter any name, set the redirect URL to **https://noona.usefulapi.io/callback**, and turn on these read scopes: user, companies, events, event_types, customers, employees, products, vouchers, sales and payments. Save, then enter the app's client ID and secret here, and sign in to Noona with the same user. You do not need to send the app to Noona for approval: it is only for your own business. The secret is stored encrypted and is used only to sign you in and refresh your Noona access.

This server reads your appointments, customers, staff, services, products, payments, vouchers and webhooks. It makes no changes. You can revoke access any time in Noona HQ.

## Example requests

- Which appointments do we have tomorrow, and who is booked?
- Show the customer record for the client who booked the 3pm colour appointment.
- Which staff members work on Saturday, and what services do they offer?
- List the vouchers we sold this month and their remaining values.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Noona server only.

## Tools (20)

### Read only (16)

- `noona_get_user`: Get the signed-in user. Get the signed-in Noona HQ user: id, name, email and the company ids they can use. Good first call to find company\_id. Noona API: GET /v1/hq/user. The vendor says this endpoint may change.
- `noona_list_events`: List events. List appointments (events) for a company, optionally between two date-times. Uses the from and to query parameters, which Noona marks deprecated in favour of its filter object.
- `noona_get_event`: Get an event. Get one appointment (event) by id, with its customer, staff, services and status.
- `noona_list_customers`: List customers. List the customers (clients) of a company, optionally filtered by a search text.
- `noona_get_customer`: Get a customer. Get one customer (client) by id, with contact details and notes.
- `noona_list_employees`: List employees. List the staff (employees) of a company.
- `noona_get_employee`: Get an employee. Get one employee (staff member) by id, with their work hours and services.
- `noona_list_event_types`: List event types. List the bookable services (event types) of a company, with duration and price.
- `noona_get_event_type`: Get an event type. Get one bookable service (event type) by id.
- `noona_list_products`: List products. List the retail products of a company, with price and stock where Noona holds them.
- `noona_get_product`: Get a product. Get one retail product by id.
- `noona_list_transactions`: List transactions. List the payment transactions of a company.
- `noona_get_transaction`: Get a transaction. Get one payment transaction by id, with amount, status and linked event.
- `noona_list_vouchers`: List vouchers. List the gift vouchers of a company.
- `noona_get_voucher`: Get a voucher. Get one gift voucher by id, with its value and status.
- `noona_list_webhooks`: List webhooks. List the webhooks configured for a company, with the events they send.

### Your UsefulAPI plan (4)

- `noona_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `noona_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Noona tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `noona_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Noona (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `noona_cancel_subscription`: Cancel the paid plan. Cancel every paid Noona subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run noona\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Noona in Claude or ChatGPT?

Check tomorrow's appointments and who is booked. Find a client and read their contact details. Review staff, working hours and bookable services. Review retail products and their stock. Review payments and gift vouchers. See [what you can do](https://usefulapi.io/noona/#uses) for the details.

### Is this an official Noona product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Noona. The server calls the Noona API with your own Noona access, so it sees only the data that your account can see.

### How do I connect Noona to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Noona by UsefulAPI** and the URL `https://noona.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Noona** app's client ID and secret, then sign in and approve the access. Then turn on **Noona by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http noona https://noona.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/noona/#connect).

### How do I connect Noona to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Noona by UsefulAPI** and the URL `https://noona.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Noona** app's client ID and secret, then sign in and approve the access. Then install **Noona by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Noona MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Noona API app (see [Before you connect](https://usefulapi.io/noona/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Noona account with API access and your own Noona API app (its client ID and secret). See [Before you connect](https://usefulapi.io/noona/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Noona app's client ID and secret, then sign in with your Noona account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Noona credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Noona API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Noona at any time.

### Can the AI change my Noona data?

All 16 Noona tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`noona_usage_status` is free). They do not change the limits of the Noona API, which still apply. Each subscription covers this Noona server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `noona_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `noona_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `noona_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Noona tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `noona_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Noona MCP server page](https://usefulapi.io/noona/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
