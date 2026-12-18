# Exact Officient MCP server

> Read people, teams, leave, contracts, company cars and assets in Exact Officient. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Exact Officient).

- Server URL: https://officient.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/officient/

## Connect Exact Officient to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Exact Officient by UsefulAPI, URL https://officient.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Exact%20Officient%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fofficient.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http officient https://officient.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install officient@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Exact Officient by UsefulAPI' https://officient.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add officient --url https://officient.usefulapi.io/mcp`, then `codex mcp login officient`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Exact Officient by UsefulAPI, URL https://officient.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Exact Officient by UsefulAPI, URL https://officient.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://officient.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Exact Officient app's client ID and secret, then sign in with your Exact Officient account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An Officient admin creates the app once: avatar menu (top right) → **Developers** → create a client app, and set its OAuth callback URL to **https://officient.usefulapi.io/callback**. Give it **basics:read** (needed to sign in) and the other **read** scopes for the data you want the assistant to see (people, teams, leave, wages, contracts, assets…). Then copy the client ID and the secret here. The secret is stored encrypted and is used only to sign you in and refresh your Officient access.

This server only reads: people and teams, roles and managers, contracts, wages, leave calendars and requests, company cars and assets, documents (names only, never files), performance reviews and custom fields. National numbers, social security numbers and bank accounts are never returned. It sees only what your Officient user may see. You can revoke access any time in Officient.

## Example requests

- Who is on leave next week, and which leave requests are still pending?
- List the people in the Sales team and their managers.
- How many days off of each type does Walter White have in 2026?
- Which company cars and laptops are assigned to which employees?
- Show the current role and start date of everyone hired this year.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Exact Officient server only.

## Tools (32)

### Read only (28)

- `officient_get_account`: Get account. The Officient company this token belongs to: company id, name and subdomain. A cheap way to confirm the sign-in.
- `officient_list_people`: List people. List the company's people (employees): id, name, email, role name, archived flag and payroll link. 30 per page; archived people are left out unless include\_archived is true.
- `officient_search_people`: Search people. Find people by name or by email address; returns id, name, email and which field matched. Give name or email (or both).
- `officient_get_person`: Get person. Full profile of one person: name, contact data, birthdate, address, emergency contact, team, employment dates, current role and manager, custom fields. National number, social security number and bank account are removed. Needs the personal.info:read scope.
- `officient_get_person_manager`: Get person's manager. The manager(s) a person reports to. Needs the managers:read scope.
- `officient_get_weekly_schedule`: Get weekly schedule. A person's current weekly working schedule (minutes per weekday).
- `officient_list_teams`: List teams. List the company's teams with their members.
- `officient_get_role_history`: Get role history. A person's job roles over time (role name, start and end date).
- `officient_get_current_wage`: Get current wage. A person's current wage: rate, estimated monthly total and cost breakdown, currency, weekly time engagement and contract index. SENSITIVE: salary data; only call it when the user asks for it. Needs the wages:read scope.
- `officient_list_functions`: List job functions. List the wage-scale job functions (functions with an internal code) defined in the company. Needs the wages:read scope.
- `officient_get_function`: Get job function. One wage-scale job function by its internal code (from officient\_list\_functions).
- `officient_list_contracts`: List contracts. List the company's contract documents (id, name, owner). 30 per page. Needs the contracts:read scope.
- `officient_get_contract`: Get contract. One contract: owner, signatures and their status, dates, custom fields. The PDF is not downloaded.
- `officient_list_leave_requests`: List leave requests. List days-off (calendar) requests with their status and requester. status: all, pending or closed (default all). 30 per page. Needs calendar:read.
- `officient_get_leave_request`: Get leave request. One days-off request: requester, dates, type, status.
- `officient_get_calendar`: Get calendar. A person's time off, overtime, sick days and scheduled minutes. With year only: the whole year, by default only the days that have events (filter=all returns every day, about 365 entries). With year and month: that month. With year, month and day: that day. Needs calendar:read.
- `officient_list_event_types`: List leave and event types. The company's custom event types for a year (time off types, overtime types, ...): id, name, alias, color, interpretation. Needs calendar:read.
- `officient_get_leave_limits`: Get leave limits. How many days off of each type a person may take in a year (limit in days or minutes, approval needed, self-service allowed). Needs calendar:read.
- `officient_list_custom_fields`: List custom fields. The custom fields defined for people, assets, vehicles, contracts and more: id, name, type, object type. Needs custom.fields:read.
- `officient_list_documents`: List documents. List the documents attached to an employee, asset or car: id, filename, size, type, upload date, visible in self-service. Names only, files are not downloaded. 30 per page.
- `officient_list_vehicles`: List vehicles. List the company fleet (cars), optionally only one person's. 30 per page. Needs basics:read.
- `officient_get_vehicle`: Get vehicle. One company vehicle by id (from officient\_list\_vehicles).
- `officient_list_assets`: List assets. List company assets (laptops, phones, ...), optionally only the ones assigned to one person. Needs basics:read.
- `officient_get_asset`: Get asset. One company asset by id (from officient\_list\_assets).
- `officient_list_performance_reviews`: List performance reviews. A person's performance reviews. 30 per page. Needs performance.reviews:read.
- `officient_list_budget_items`: List budget items. The items spent from one budget of a person (for example a training or equipment budget). Needs budgets:read.
- `officient_list_dimona_declarations`: List Dimona declarations. A person's Belgian Dimona (employment start/end declaration) records. Belgium only. Needs legal:read.
- `officient_list_webhooks`: List webhooks. The webhooks registered for this Officient app. Needs webhooks:read.

### Your UsefulAPI plan (4)

- `officient_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `officient_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Exact Officient tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `officient_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Exact Officient (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `officient_cancel_subscription`: Cancel the paid plan. Cancel every paid Exact Officient subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run officient\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Exact Officient in Claude or ChatGPT?

Check which leave requests are still pending. Map the teams and reporting lines. Compare leave limits with the days off taken. Find the company cars and assets of a person. Review the role history and contract of a hire. See [what you can do](https://usefulapi.io/officient/#uses) for the details.

### Is this an official Exact Officient product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Exact Officient. The server calls the Exact Officient API with your own Exact Officient access, so it sees only the data that your account can see.

### How do I connect Exact Officient to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Exact Officient by UsefulAPI** and the URL `https://officient.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Exact Officient** app's client ID and secret, then sign in and approve the access. Then turn on **Exact Officient by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http officient https://officient.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/officient/#connect).

### How do I connect Exact Officient to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Exact Officient by UsefulAPI** and the URL `https://officient.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Exact Officient** app's client ID and secret, then sign in and approve the access. Then install **Exact Officient by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Exact Officient MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Exact Officient API app (see [Before you connect](https://usefulapi.io/officient/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Exact Officient account with API access and your own Exact Officient API app (its client ID and secret). See [Before you connect](https://usefulapi.io/officient/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Exact Officient app's client ID and secret, then sign in with your Exact Officient account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Exact Officient credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Exact Officient API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Exact Officient at any time.

### Can the AI change my Exact Officient data?

All 28 Exact Officient tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`officient_usage_status` is free). They do not change the limits of the Exact Officient API, which still apply. Each subscription covers this Exact Officient server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `officient_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `officient_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `officient_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Exact Officient tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `officient_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Exact Officient MCP server page](https://usefulapi.io/officient/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
