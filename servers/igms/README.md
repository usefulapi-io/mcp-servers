# iGMS MCP server

> Read calendars, listings and cleaning tasks; change prices, availability and tasks in iGMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by iGMS).

- Server URL: https://igms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/igms/

## Connect iGMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name iGMS by UsefulAPI, URL https://igms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=iGMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Figms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http igms https://igms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install igms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'iGMS by UsefulAPI' https://igms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add igms --url https://igms.usefulapi.io/mcp`, then `codex mcp login igms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name iGMS by UsefulAPI, URL https://igms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name iGMS by UsefulAPI, URL https://igms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://igms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your iGMS account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your properties, listings, hosts, calendars, team members and tasks. When you ask it, it can change calendar prices, availability and minimum stays, list or unlist a property on Airbnb and create, update or cancel cleaning tasks. It does not read guest messages, guest details or bookings, and it never sends guest messages or accepts, declines or cancels reservations. You can revoke access in iGMS under your account's Developer Program / connected apps.

## Example requests

- Which cleaning tasks are planned for this week, and who is assigned to each one?
- Show the calendar of the Harbor flat for next month: which nights are open and at what price?
- Block the Harbor flat from 20 to 23 December and set a 3-night minimum stay for January.
- Create a cleaning task for the Harbor flat on Friday at 10:00 and assign it to Maria.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this iGMS server only.

## Tools (19)

### Read only (10)

- `igms_get_company`: Get the company. The connected iGMS company: uid, name, location, country and the contact name, email and phone.
- `igms_list_team_members`: List team members. List the company's team members (cleaners, managers, handymen, ...) with uid, name, email, phone, roles and status. Use a team\_member\_uid as cleaner\_uid in igms\_create\_task. Needs the tasks scope.
- `igms_list_properties`: List properties. List the physical properties (uid, name, address, check-in/out hours, beds, rooms, cleaning settings, currency, and the uids of their channel listings). A property covers all of its connected channel listings.
- `igms_get_property`: Get a property. One property by uid. If the property was merged into another, the error names the valid uid to use instead.
- `igms_list_listings`: List listings. List the channel listings (Airbnb, Vrbo, Booking.com, direct) with uid, name, status, URL, platform, the property and host they belong to, and coordinates. Needs the messaging or listings scope.
- `igms_list_hosts`: List hosts. List the host accounts (one per connected Airbnb, Vrbo, Booking.com or direct account) with uid, platform, name, emails and phone numbers. Needs the messaging or listings scope.
- `igms_list_tasks`: List tasks. List active cleaning and maintenance tasks with type, status, assigned team member, property, description and local start/end time. Needs the tasks scope.
- `igms_task_workload_report`: Task workload report. Cleaning and maintenance workload for a date range (at most 366 days), computed here from every task in ONE call: per property (default), per month, per property and month, or per team member — the number of tasks, tasks by type and by status, unassigned tasks and scheduled minutes (end minus start), plus totals. A task counts once, in the month of its local start date; only tasks that start inside the range count. iGMS lists only active tasks, so cancelled tasks do not count. No guest data is read. Reads at most 40 pages of tasks; complete is false when there were more (use a shorter range or property\_uids). Needs the tasks scope. GET /api/v1/tasks (paged), plus GET /api/v1/property or GET /api/v1/team-members for the names. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `igms_get_calendar`: Get a property calendar. A property's calendar for a period of at most one year: per listing and day the availability and block reason, nightly price (before channel markups), currency, minimum stay and notes. Needs the calendar-control, direct-bookings or external-cleaning-management scope.
- `igms_get_request_status`: Get a queued request's status. The status (processing, completed, error, disabled, paused, queued) of a listing-status change made with igms\_set\_listing\_status, with the error text when it failed. Not for igms\_set\_calendar: its request\_uids do not track the change (read the calendar back with igms\_get\_calendar). Needs the listings, calendar-control, airbnb-reservations or message-reactions scope.

### Changes data (5)

- `igms_set_calendar`: Set calendar price, availability or minimum stay. WRITE: changes the property's calendar for a date range (start\_date to end\_date): the nightly price (currency required with a price), availability (1 open, 0 blocked), minimum stay and notes. It is pushed to the connected channels and changes live prices and what guests can book. Only the fields you pass change. iGMS returns request\_uids only for compatibility: they do not track the change. To confirm it, read the calendar back with igms\_get\_calendar. Needs the calendar-control scope.
- `igms_set_listing_status`: List or unlist a property. WRITE: lists or unlists the property's listing (Airbnb only for now). Unlisting hides it from new bookings; listing makes it bookable again. Returns a request\_uid: check the result with igms\_get\_request\_status. Needs the listings scope.
- `igms_create_task`: Create a cleaning task. WRITE: creates a cleaning task for a property on a date. Time and duration default to the property's cleaning settings. With cleaner\_uid (a team member from igms\_list\_team\_members, who must be assignable to the property) the cleaner is assigned and may be notified. Needs the tasks scope.
- `igms_update_task`: Update a task. WRITE: changes an existing task: reschedule (dt, tm, hr), reassign (cleaner\_uid; an empty string unassigns the current cleaner), move it to another property or edit the description. Only the fields you pass change. Needs the tasks scope.
- `igms_cancel_task`: Cancel a task. WRITE: cancels a task (iGMS soft-removes it, so it disappears from the active list). The assigned cleaner may be notified. Needs the tasks scope.

### Your UsefulAPI plan (4)

- `igms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `igms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the iGMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `igms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for iGMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `igms_cancel_subscription`: Cancel the paid plan. Cancel every paid iGMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run igms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with iGMS in Claude or ChatGPT?

Review the cleaning schedule for the week. Read the calendar of one property. Check which listings are live on each channel. Change prices, availability or minimum stay. Create, move or cancel a cleaning task. List or unlist a property on Airbnb. See [what you can do](https://usefulapi.io/igms/#uses) for the details.

### Is this an official iGMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by iGMS. The server calls the iGMS API with your own iGMS access, so it sees only the data that your account can see.

### How do I connect iGMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **iGMS by UsefulAPI** and the URL `https://igms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **iGMS** login page: sign in and approve the access. Then turn on **iGMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http igms https://igms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/igms/#connect).

### How do I connect iGMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **iGMS by UsefulAPI** and the URL `https://igms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **iGMS** login page: sign in and approve the access. Then install **iGMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted iGMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An iGMS account. You sign in to iGMS and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your iGMS account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my iGMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the iGMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in iGMS at any time.

### Can the AI change my iGMS data?

Yes, if you approve it. 5 of the 15 iGMS tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`igms_usage_status` is free). They do not change the limits of the iGMS API, which still apply. Each subscription covers this iGMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `igms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `igms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `igms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a iGMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `igms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [iGMS MCP server page](https://usefulapi.io/igms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
