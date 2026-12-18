# Envoy MCP server

> Read desks, rooms, reservations and work schedules; book or cancel reservations in Envoy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Envoy).

- Server URL: https://envoy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/envoy/

## Connect Envoy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Envoy by UsefulAPI, URL https://envoy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Envoy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fenvoy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http envoy https://envoy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install envoy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Envoy by UsefulAPI' https://envoy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add envoy --url https://envoy.usefulapi.io/mcp`, then `codex mcp login envoy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Envoy by UsefulAPI, URL https://envoy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Envoy by UsefulAPI, URL https://envoy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://envoy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Envoy Client API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the Envoy **Dev Dashboard** (a Global Admin creates the integration and its key). **locations.read** is required to connect; the other scopes (employees, spaces, reservations, work schedules) depend on the tools you use. The key is used only to call the Envoy API on your behalf.

## Example requests

- Which desks are free at our Berlin office tomorrow afternoon?
- List the reservations for the 3rd floor this week.
- Book a desk for alex@example.com at the London office on Monday at 9:00 UTC.
- Who is on a scheduled work day in our Austin location next Tuesday?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Envoy server only.

## Tools (16)

### Read only (10)

- `envoy_list_locations`: List locations. List the company's Envoy locations (offices), with address and enabled state. Good first call to get location ids for other tools.
- `envoy_get_location`: Get a location. Get one Envoy location by id, with its address, locale and company id.
- `envoy_list_employees`: List employees. Find employees in the Envoy employee directory by id, name or email (partial match). Needs the employees.read scope.
- `envoy_get_employee`: Get an employee. Get one employee by id from the Envoy directory.
- `envoy_list_spaces`: List spaces. List bookable spaces (desks and rooms) with floor, neighborhood and assignment. Filter by location, floor, neighborhood, type or name.
- `envoy_list_desks`: List desks. List desks at the company's locations, filterable by location, floor, neighborhood or name.
- `envoy_list_reservations`: List reservations. List desk and room reservations. Without start\_time and end\_time, Envoy searches 14 days before and after now. Maximum window is 30 days.
- `envoy_get_reservation`: Get a reservation. Get one reservation by id, with its space, status and who reserved it.
- `envoy_list_work_schedules`: List work schedules. List work schedules (planned office days with expected arrival and departure, and approval status). Filter by location, employee email or time window.
- `envoy_get_work_schedule`: Get a work schedule. Get one work schedule by id, with its arrival, departure and approval status.

### Changes data (2)

- `envoy_create_reservation`: Book a desk or room. WRITE: reserve a desk or room for an employee at a location from a start time. Books real space for that employee.
- `envoy_cancel_reservation`: Cancel a reservation. WRITE: cancel a pending reservation on behalf of its employee. The space becomes free for others to book. Needs the reservations.write scope.

### Your UsefulAPI plan (4)

- `envoy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `envoy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Envoy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `envoy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Envoy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `envoy_cancel_subscription`: Cancel the paid plan. Cancel every paid Envoy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run envoy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Envoy in Claude or ChatGPT?

Find desks at one location. Review the reservations for one floor. See who is scheduled in the office. Book a desk for an employee. Cancel a pending reservation. See [what you can do](https://usefulapi.io/envoy/#uses) for the details.

### Is this an official Envoy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Envoy. The server calls the Envoy API with your own Envoy access, so it sees only the data that your account can see.

### How do I connect Envoy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Envoy by UsefulAPI** and the URL `https://envoy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Envoy Client API Key**. Then turn on **Envoy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http envoy https://envoy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/envoy/#connect).

### How do I connect Envoy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Envoy by UsefulAPI** and the URL `https://envoy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Envoy Client API Key**. Then install **Envoy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Envoy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Envoy Client API Key**. See [Before you connect](https://usefulapi.io/envoy/#setup) for where to find it.

### Do I put my Envoy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Envoy Client API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Envoy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Envoy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Envoy.

### Can the AI change my Envoy data?

Yes, if you approve it. 2 of the 12 Envoy tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`envoy_usage_status` is free). They do not change the limits of the Envoy API, which still apply. Each subscription covers this Envoy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `envoy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `envoy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `envoy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Envoy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `envoy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Envoy MCP server page](https://usefulapi.io/envoy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
