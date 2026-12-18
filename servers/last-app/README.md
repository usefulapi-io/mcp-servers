# Last.app MCP server

> Read tabs, bills, payments and reservations; create or cancel reservations in Last.app. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Last.app).

- Server URL: https://last-app.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/last-app/

## Connect Last.app to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Last.app by UsefulAPI, URL https://last-app.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Last.app%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flast-app.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http last-app https://last-app.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install last-app@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Last.app by UsefulAPI' https://last-app.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add last-app --url https://last-app.usefulapi.io/mcp`, then `codex mcp login last-app`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Last.app by UsefulAPI, URL https://last-app.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Last.app by UsefulAPI, URL https://last-app.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://last-app.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Last.app integrator API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your integrator token comes from the Last.app developer portal. It is used only to call the Last.app API on your behalf and to derive a private account id; it is never shown to anyone. The organization id is optional: it is the UUID of the restaurant group to use by default.

## Example requests

- Which of our restaurants use Last.app, and what are their location ids?
- Show today's open tabs at our main location.
- Which reservations do we have for Saturday, and how many diners are booked?
- List the bills from last week at location X, with their totals.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Last.app server only.

## Tools (32)

### Read only (26)

- `lastapp_list_organizations`: List organizations. List the organizations (restaurant groups) that have at least one location that added this integration. Start here to find an organization id.
- `lastapp_list_locations`: List locations. List the locations of an organization that added this integration. Each location id scopes the other restaurant tools.
- `lastapp_get_location`: Get a location. Get one location by id: name, address, timezone and settings.
- `lastapp_list_floorplans`: List floorplans. List the floorplans (rooms and tables) of a location.
- `lastapp_get_floorplan`: Get a floorplan. Get one floorplan with its tables.
- `lastapp_list_catalogs`: List catalogs. List the menu catalogs (product sets) a location uses.
- `lastapp_get_catalog`: Get a catalog. Get one catalog with its products and prices.
- `lastapp_list_schedules`: List schedules. List the opening-hours schedules of a location. GET /v2/schedules (bearer token only).
- `lastapp_list_tabs`: List tabs. List the tabs (open or closed orders at a table) of a location between two dates. The date range can be at most 365 days.
- `lastapp_get_tab`: Get a tab. Get one tab with its products, totals and status.
- `lastapp_get_order_status`: Get order status. Get the kitchen and order status of a tab.
- `lastapp_list_bills`: List bills. List the bills of a location between two dates (at most 365 days).
- `lastapp_get_bill`: Get a bill. Get one bill with its lines, taxes and total.
- `lastapp_list_payments`: List payments. List the payments of a location between two dates.
- `lastapp_get_payment`: Get a payment. Get one payment: method, amount and status.
- `lastapp_list_customers`: List customers. List the loyalty customers of an organization. Filter by phone, name or email. GET /v2/customers. Paginated.
- `lastapp_get_customer`: Get a customer. Get one loyalty customer with contact details and points.
- `lastapp_list_customer_points`: List customer points. List the loyalty point balances of an organization's customers. GET /v2/customers/points. Paginated.
- `lastapp_list_promotions`: List promotions. List the promotions of an organization.
- `lastapp_get_promotion`: Get a promotion. Get one promotion with its rules and validity.
- `lastapp_list_reservations`: List reservations. List the reservations of a location between two dates.
- `lastapp_get_reservation`: Get a reservation. Get one reservation: time, diners, zone, tables and status.
- `lastapp_get_reservation_availability`: Get reservation availability. Get the free reservation slots of a location for a day and party size.
- `lastapp_list_reservation_zones`: List reservation zones. List the reservation zones (dining areas) of a location.
- `lastapp_list_employees`: List employees. List the staff of a location. GET /v2/employees (bearer token only).
- `lastapp_list_reviews`: List reviews. List the customer reviews of a location. GET /v2/reviews (bearer token only).

### Changes data (2)

- `lastapp_create_reservation`: Create a reservation. Create a reservation at a location. This books a table for a real guest and may send them a notification (notify defaults to true).
- `lastapp_cancel_reservation`: Cancel a reservation. Cancel a reservation so the table is released. The guest may be notified.

### Your UsefulAPI plan (4)

- `lastapp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lastapp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Last.app tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lastapp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Last.app (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lastapp_cancel_subscription`: Cancel the paid plan. Cancel every paid Last.app subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lastapp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Last.app in Claude or ChatGPT?

Check the open tabs at a location. Review the bills and payments of a week. Count the diners booked for a day. Book a table or cancel a reservation. Find loyalty customers and their points. Review the menu and promotions. See [what you can do](https://usefulapi.io/last-app/#uses) for the details.

### Is this an official Last.app product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Last.app. The server calls the Last.app API with your own Last.app access, so it sees only the data that your account can see.

### How do I connect Last.app to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Last.app by UsefulAPI** and the URL `https://last-app.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Last.app integrator API token**. Then turn on **Last.app by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http last-app https://last-app.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/last-app/#connect).

### How do I connect Last.app to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Last.app by UsefulAPI** and the URL `https://last-app.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Last.app integrator API token**. Then install **Last.app by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Last.app MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Last.app integrator API token**. See [Before you connect](https://usefulapi.io/last-app/#setup) for where to find it.

### Do I put my Last.app key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Last.app integrator API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Last.app credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Last.app API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Last.app.

### Can the AI change my Last.app data?

Yes, if you approve it. 2 of the 28 Last.app tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lastapp_usage_status` is free). They do not change the limits of the Last.app API, which still apply. Each subscription covers this Last.app server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lastapp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lastapp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lastapp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Last.app tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lastapp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Last.app MCP server page](https://usefulapi.io/last-app/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
