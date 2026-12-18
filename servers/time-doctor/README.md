# Time Doctor MCP server

> Read users, projects, tracked time, activity timelines and work schedules in Time Doctor. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Time Doctor).

- Server URL: https://time-doctor.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/time-doctor/

## Connect Time Doctor to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Time Doctor by UsefulAPI, URL https://time-doctor.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Time%20Doctor%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftime-doctor.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http time-doctor https://time-doctor.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install time-doctor@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Time Doctor by UsefulAPI' https://time-doctor.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add time-doctor --url https://time-doctor.usefulapi.io/mcp`, then `codex mcp login time-doctor`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Time Doctor by UsefulAPI, URL https://time-doctor.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Time Doctor by UsefulAPI, URL https://time-doctor.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://time-doctor.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Time Doctor email** and **Time Doctor password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a user who can see the data you want to query. Time Doctor limits each call to what that user's role allows. The token lasts about six months; connect again when Time Doctor asks. If two-factor sign-in is on, enter the current 6-digit code too.

## Example requests

- Who tracked the most hours in the Sales group last week?
- Show the activity timeline for Maria on 2026-11-17.
- Which projects did the team log time to this month?
- What share of tracked time was productive for the Support group in October?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Time Doctor server only.

## Tools (17)

### Read only (13)

- `timedoctor_whoami`: Show connected user and companies. Show the connected Time Doctor user, their role and the companies this token can reach, with company ids. Call this first to get company ids.
- `timedoctor_list_company_timezones`: List company timezones. List the distinct IANA timezones used by the company's users. Use it to pick a reporting timezone.
- `timedoctor_list_users`: List users. List the company's users with their ids, names, roles and group assignments. Filter by group, manager or name.
- `timedoctor_get_user`: Get user. Get one user by id: profile, role and settings.
- `timedoctor_list_groups`: List groups. List the company's groups (Time Doctor calls them tags), with their ids. Use the ids as `tag` in other tools.
- `timedoctor_get_group`: Get group. Get one group (tag) by id, with its settings.
- `timedoctor_list_projects`: List projects. List the company's projects with their ids.
- `timedoctor_list_tasks`: List tasks. List tasks, optionally only those in some projects.
- `timedoctor_get_task`: Get task. Get one task by id.
- `timedoctor_get_worklog`: Get activity timeline. Get the tracked activity intervals (the timeline) for users in a time range. Dates: a plain yyyy-mm-dd `from` is the start of that UTC day and `to` includes that whole day.
- `timedoctor_get_time_summary`: Get tracked time summary. Get totals of tracked time, idle time and related counts for users or groups in a range. Dates: a plain yyyy-mm-dd `from` is the start of that UTC day and `to` includes that whole day.
- `timedoctor_get_productivity_breakdown`: Get productivity breakdown. Get tracked time per productivity category (productive, unproductive, neutral, unrated) for users or groups in a range. Dates: a plain yyyy-mm-dd `from` is the start of that UTC day and `to` includes that whole day. Time Doctor's plan rules apply.
- `timedoctor_list_work_schedules`: List work schedules. List scheduled shifts and leave for users in a range, with approval state. Dates: a plain yyyy-mm-dd `from` is the start of that UTC day and `to` includes that whole day.

### Your UsefulAPI plan (4)

- `timedoctor_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `timedoctor_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Time Doctor tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `timedoctor_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Time Doctor (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `timedoctor_cancel_subscription`: Cancel the paid plan. Cancel every paid Time Doctor subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run timedoctor\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Time Doctor in Claude or ChatGPT?

Compare tracked time across groups. Read the activity timeline of one user. Check the productive share of time. Review projects and tasks. Check shifts and approved leave. Pick a reporting timezone. See [what you can do](https://usefulapi.io/time-doctor/#uses) for the details.

### Is this an official Time Doctor product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Time Doctor. The server calls the Time Doctor API with your own Time Doctor access, so it sees only the data that your account can see.

### How do I connect Time Doctor to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Time Doctor by UsefulAPI** and the URL `https://time-doctor.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Time Doctor email** and **Time Doctor password**. Then turn on **Time Doctor by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http time-doctor https://time-doctor.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/time-doctor/#connect).

### How do I connect Time Doctor to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Time Doctor by UsefulAPI** and the URL `https://time-doctor.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Time Doctor email** and **Time Doctor password**. Then install **Time Doctor by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Time Doctor MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Time Doctor email** and **Time Doctor password**. See [Before you connect](https://usefulapi.io/time-doctor/#setup) for where to find them.

### Do I put my Time Doctor key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Time Doctor email** and **Time Doctor password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Time Doctor credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Time Doctor API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Time Doctor.

### Can the AI change my Time Doctor data?

All 13 Time Doctor tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`timedoctor_usage_status` is free). They do not change the limits of the Time Doctor API, which still apply. Each subscription covers this Time Doctor server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `timedoctor_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `timedoctor_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `timedoctor_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Time Doctor tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `timedoctor_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Time Doctor MCP server page](https://usefulapi.io/time-doctor/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
