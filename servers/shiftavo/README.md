# Shiftavo MCP server

> Read shifts, employees, timesheets, labor cost and shift swaps in Shiftavo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shiftavo).

- Server URL: https://shiftavo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shiftavo/

## Connect Shiftavo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shiftavo by UsefulAPI, URL https://shiftavo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shiftavo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshiftavo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shiftavo https://shiftavo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shiftavo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shiftavo by UsefulAPI' https://shiftavo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shiftavo --url https://shiftavo.usefulapi.io/mcp`, then `codex mcp login shiftavo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shiftavo by UsefulAPI, URL https://shiftavo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shiftavo by UsefulAPI, URL https://shiftavo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shiftavo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Ask Shiftavo support for an integration client for your company, with read scopes. Your company needs the Pro plan. Shiftavo shows the client secret once, so save it when it is issued. Your credentials are used only to request an access token and call the Shiftavo API on your behalf; they are never shown to anyone.

## Example requests

- Which shifts are scheduled at our Amsterdam location next week?
- Show the confirmed timesheets from 1 to 7 November.
- What is the labor cost for all locations from 1 to 31 December?
- How many working-time hours does employee 0194d1c0-… have?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shiftavo server only.

## Tools (18)

### Read only (14)

- `shiftavo_get_account`: Get account settings. Gets the company's tenant settings (one record). Read-only. Shiftavo API: GET /account/ (scope account.read).
- `shiftavo_list_locations`: List locations. Lists the company's locations. Read-only. Shiftavo API: GET /locations/ (scope locations.read).
- `shiftavo_get_location`: Get a location. Gets one location by id. Read-only. Shiftavo API: GET /locations/{id}/ (scope locations.read).
- `shiftavo_list_positions`: List positions. Lists job positions (roles) with their skill expectations. Read-only. Shiftavo API: GET /positions/ (scope positions.read).
- `shiftavo_list_employees`: List employees. Lists employees with their roles, status and locations. Read-only. Shiftavo API: GET /employees/ (scope employees.read).
- `shiftavo_get_employee`: Get an employee. Gets one employee by id. Read-only. Shiftavo API: GET /employees/{id}/ (scope employees.read).
- `shiftavo_list_shifts`: List shifts. Lists published and draft shifts in a date-time range, optionally by location or position. Read-only. Shiftavo API: GET /shifts/ (scope shifts.read).
- `shiftavo_get_shift`: Get a shift. Gets one shift by id, with its publication state. Read-only. Shiftavo API: GET /shifts/{id}/ (scope shifts.read).
- `shiftavo_get_shift_assignments`: Get shift assignments. Gets the assignments of one shift. Use scope 'eligible' for the employees who may take it. Read-only. Shiftavo API: GET /shifts/{id}/assignments/ (scope shifts.read).
- `shiftavo_list_timesheets`: List timesheets. Lists timesheets (clock-in and clock-out records) by employee, date and status. Read-only. Shiftavo API: GET /timesheets/ (scope timesheets.read).
- `shiftavo_get_timesheet_breaks`: Get timesheet breaks. Gets the breaks of one timesheet. Read-only. Shiftavo API: GET /timesheets/{id}/breaks/ (scope timesheets.read).
- `shiftavo_get_labor_cost`: Get labor cost. Gets the labor-cost projection for a date range, optionally for some locations. Read-only. Shiftavo API: GET /labor\_cost/ (scope labor\_cost.read).
- `shiftavo_get_time_account_balances`: Get time-account balances. Gets the working-time and night-work credit balances of one employee. Read-only. Shiftavo API: GET /time\_account/balances/ (scope time\_account.read).
- `shiftavo_list_swaps`: List shift swaps. Lists shift swap offers, optionally by status. Read-only. Shiftavo API: GET /swaps/ (scope swaps.read).

### Your UsefulAPI plan (4)

- `shiftavo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shiftavo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shiftavo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shiftavo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shiftavo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shiftavo_cancel_subscription`: Cancel the paid plan. Cancel every paid Shiftavo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shiftavo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shiftavo in Claude or ChatGPT?

See the shifts for a location. Review timesheets and breaks. Check labor cost for a period. Check an employee's time balances. Review open shift swaps. See [what you can do](https://usefulapi.io/shiftavo/#uses) for the details.

### Is this an official Shiftavo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shiftavo. The server calls the Shiftavo API with your own Shiftavo access, so it sees only the data that your account can see.

### How do I connect Shiftavo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shiftavo by UsefulAPI** and the URL `https://shiftavo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **Shiftavo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shiftavo https://shiftavo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shiftavo/#connect).

### How do I connect Shiftavo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shiftavo by UsefulAPI** and the URL `https://shiftavo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **Shiftavo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shiftavo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/shiftavo/#setup) for where to find them.

### Do I put my Shiftavo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shiftavo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shiftavo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shiftavo.

### Can the AI change my Shiftavo data?

All 14 Shiftavo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shiftavo_usage_status` is free). They do not change the limits of the Shiftavo API, which still apply. Each subscription covers this Shiftavo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shiftavo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shiftavo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shiftavo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shiftavo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shiftavo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shiftavo MCP server page](https://usefulapi.io/shiftavo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
