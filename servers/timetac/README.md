# TimeTac MCP server

> Read hours, absences and projects; start timers, add entries, approve leave in TimeTac. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TimeTac).

- Server URL: https://timetac.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/timetac/

## Connect TimeTac to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TimeTac by UsefulAPI, URL https://timetac.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TimeTac%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftimetac.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http timetac https://timetac.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install timetac@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TimeTac by UsefulAPI' https://timetac.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add timetac --url https://timetac.usefulapi.io/mcp`, then `codex mcp login timetac`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TimeTac by UsefulAPI, URL https://timetac.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TimeTac by UsefulAPI, URL https://timetac.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://timetac.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TimeTac account name**, **Client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In TimeTac open **Account settings → API Credentials** (Manager role) and create a client. If you do not see it, ask support@timetac.com to enable the API. The credentials are used only to call the API for you and to derive a private account id.

## Example requests

- Who is clocked in right now, and on which task?
- Show the hours Anna booked last week, grouped by project.
- Which absence requests are still open, and who must approve them?
- Request two days of holiday for Max from 12 to 13 November.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TimeTac server only.

## Tools (20)

### Read only (10)

- `timetac_list_users`: List users. List employees (users) of the TimeTac account: id, name, department, active flag, entry/exit dates. Only work-related fields are returned (no credentials, payroll, address or birth data). TimeTac API: GET users/read.
- `timetac_get_user`: Get user. Get one employee by user id. Only work-related fields are returned (no credentials, payroll, address or birth data). TimeTac API: GET users/read?id=.
- `timetac_list_time_trackings`: List time trackings. List time entries (start, end, duration, task, notes, approval), newest first. Filter by user, task or approval. start\_date/end\_date filter the returned page only; page with offset. TimeTac API: GET timeTrackings/read.
- `timetac_current_time_trackings`: Running timers. List the timers that run right now (who is clocked in, on which task). TimeTac API: GET timeTrackings/current.
- `timetac_list_absences`: List absences. List absence and leave requests (holiday, sick leave and others) with dates, duration and approval status. from\_date/to\_date keep requests that overlap the range, on the returned page only. TimeTac API: GET absences/read.
- `timetac_list_absence_types`: List absence types. List the absence types of the account (holiday, sick leave, special leave) with their ids. TimeTac API: GET absenceTypes/read.
- `timetac_list_projects`: List projects. List projects (task tree nodes that group tasks) with ids, deadlines and status. TimeTac API: GET projects/read.
- `timetac_list_tasks`: List tasks. List tasks that time can be booked on, with their project (mother\_id) and status. TimeTac API: GET tasks/read.
- `timetac_list_departments`: List departments. List departments with ids and parent departments. TimeTac API: GET departments/read.
- `timetac_list_teams`: List teams. List teams with ids and names. TimeTac API: GET teams/read.

### Changes data (6)

- `timetac_start_time_tracking`: Start timer. WRITE: start a timer for a user, now or at a given time. Each call can create a new running entry, so do not repeat it. TimeTac API: POST timeTrackings/start.
- `timetac_stop_time_tracking`: Stop timer. WRITE: stop the running timer of a user, now or at a given time. TimeTac API: PUT timeTrackings/stop.
- `timetac_create_time_tracking`: Add time entry. WRITE: add a finished time entry for a user. Each call creates a new entry, so do not repeat it. TimeTac API: POST timeTrackings/create.
- `timetac_create_absence`: Request absence. WRITE: create an absence or leave request for a user. Each call creates a new request, so do not repeat it. type\_id is the category (1 holiday, 2 overtime reduction, 3 other paid leave); subtype\_id picks the leave type from timetac\_list\_absence\_types. TimeTac API: POST absences/create.
- `timetac_approve_absence`: Approve absence. WRITE: approve an open absence request. The employee is notified by TimeTac. TimeTac API: PUT absences/approve.
- `timetac_reject_absence`: Reject absence. WRITE: reject an open absence request. The employee is notified by TimeTac. TimeTac API: PUT absences/reject.

### Your UsefulAPI plan (4)

- `timetac_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `timetac_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TimeTac tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `timetac_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TimeTac (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `timetac_cancel_subscription`: Cancel the paid plan. Cancel every paid TimeTac subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run timetac\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TimeTac in Claude or ChatGPT?

See who is clocked in right now. Report the hours booked last week. Review open absence requests. Start timers and add missing time entries. Request, approve or reject leave. See [what you can do](https://usefulapi.io/timetac/#uses) for the details.

### Is this an official TimeTac product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TimeTac. The server calls the TimeTac API with your own TimeTac access, so it sees only the data that your account can see.

### How do I connect TimeTac to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TimeTac by UsefulAPI** and the URL `https://timetac.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TimeTac account name**, **Client id** and **Client secret**. Then turn on **TimeTac by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http timetac https://timetac.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/timetac/#connect).

### How do I connect TimeTac to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TimeTac by UsefulAPI** and the URL `https://timetac.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TimeTac account name**, **Client id** and **Client secret**. Then install **TimeTac by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TimeTac MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TimeTac account name**, **Client id** and **Client secret**. See [Before you connect](https://usefulapi.io/timetac/#setup) for where to find them.

### Do I put my TimeTac key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TimeTac account name**, **Client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TimeTac credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TimeTac API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TimeTac.

### Can the AI change my TimeTac data?

Yes, if you approve it. 6 of the 16 TimeTac tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`timetac_usage_status` is free). They do not change the limits of the TimeTac API, which still apply. Each subscription covers this TimeTac server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `timetac_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `timetac_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `timetac_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TimeTac tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `timetac_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TimeTac MCP server page](https://usefulapi.io/timetac/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
