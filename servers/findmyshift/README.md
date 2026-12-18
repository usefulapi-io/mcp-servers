# Findmyshift MCP server

> Read shifts, staff and time off; approve time off and clock staff in or out in Findmyshift. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Findmyshift).

- Server URL: https://findmyshift.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/findmyshift/

## Connect Findmyshift to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Findmyshift by UsefulAPI, URL https://findmyshift.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Findmyshift%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffindmyshift.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http findmyshift https://findmyshift.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install findmyshift@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Findmyshift by UsefulAPI' https://findmyshift.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add findmyshift --url https://findmyshift.usefulapi.io/mcp`, then `codex mcp login findmyshift`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Findmyshift by UsefulAPI, URL https://findmyshift.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Findmyshift by UsefulAPI, URL https://findmyshift.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://findmyshift.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Findmyshift site** and **Findmyshift API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the API key your Findmyshift account gives you for API access. It is used only to call the Findmyshift API on your behalf, is never shown to anyone, and is never put in a URL.

## Example requests

- Who is clocked in right now at our main team?
- Show the planned shifts for next week, per staff member.
- List the pending time-off requests for March and approve the ones for the Dublin team.
- Compare the schedule with the timesheets for last month and show the gaps.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Findmyshift server only.

## Tools (23)

### Read only (15)

- `findmyshift_list_teams`: List teams. List the teams this API key can see, with their ids. Start here: most other tools need a teamId.
- `findmyshift_get_team`: Get team. Get one team's details (name, settings).
- `findmyshift_get_team_last_modified`: Get team last-modified time. Get when a team last changed (UTC), for any change to its shifts, staff, facilities or settings. Use it to skip a full re-read when nothing changed.
- `findmyshift_list_facilities`: List facilities. List the facilities (sites or locations) of a team.
- `findmyshift_get_facility`: Get facility. Get one facility of a team.
- `findmyshift_list_staff`: List staff. List the staff members visible to this key, with job titles and team membership. Fields the key cannot see come back null.
- `findmyshift_get_staff`: Get staff member. Get one staff member's profile.
- `findmyshift_list_time_off`: List time off. List time off records visible to this key, optionally for one staff member and a date range.
- `findmyshift_get_time_off`: Get time off record. Get one time off record, including its approval state.
- `findmyshift_get_clock_status`: Get clock status. Get who is clocked in right now, for one staff member or the whole team.
- `findmyshift_report_shifts`: Report shifts. Shifts for a date range, per staff member or per day, with times, facilities and comments. Set timesheetData to read worked hours instead of planned shifts.
- `findmyshift_report_schedule_vs_timesheets`: Report schedule vs timesheets. Compare the planned schedule with the recorded timesheets for a date range.
- `findmyshift_report_time_clock`: Report time clock. Time clock entries for a date range, with clock-in and clock-out locations and distances.
- `findmyshift_report_time_off`: Report time off. Time off taken in a date range, optionally grouped by month.
- `findmyshift_report_sent_messages`: Report sent messages. List the reminder and notification messages Findmyshift sent in a date range.

### Changes data (4)

- `findmyshift_approve_time_off`: Approve time off. WRITE: approve one time off record. Staff see it as approved. Reverse with findmyshift\_unapprove\_time\_off.
- `findmyshift_unapprove_time_off`: Unapprove time off. WRITE: remove the approval from one time off record.
- `findmyshift_clock_in`: Clock staff member in. WRITE: clock a staff member in now, for payroll time. Clock them out with findmyshift\_clock\_out. Photos and locations are not sent.
- `findmyshift_clock_out`: Clock staff member out. WRITE: clock a staff member out now, ending their open time clock entry. Photos and locations are not sent.

### Your UsefulAPI plan (4)

- `findmyshift_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `findmyshift_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Findmyshift tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `findmyshift_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Findmyshift (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `findmyshift_cancel_subscription`: Cancel the paid plan. Cancel every paid Findmyshift subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run findmyshift\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Findmyshift in Claude or ChatGPT?

See who is clocked in now. Review planned shifts and worked hours. Compare schedules with timesheets. Review time off requests. Approve or unapprove time off. Clock staff in or out. See [what you can do](https://usefulapi.io/findmyshift/#uses) for the details.

### Is this an official Findmyshift product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Findmyshift. The server calls the Findmyshift API with your own Findmyshift access, so it sees only the data that your account can see.

### How do I connect Findmyshift to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Findmyshift by UsefulAPI** and the URL `https://findmyshift.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Findmyshift site** and **Findmyshift API key**. Then turn on **Findmyshift by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http findmyshift https://findmyshift.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/findmyshift/#connect).

### How do I connect Findmyshift to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Findmyshift by UsefulAPI** and the URL `https://findmyshift.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Findmyshift site** and **Findmyshift API key**. Then install **Findmyshift by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Findmyshift MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Findmyshift site** and **Findmyshift API key**. See [Before you connect](https://usefulapi.io/findmyshift/#setup) for where to find them.

### Do I put my Findmyshift key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Findmyshift site** and **Findmyshift API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Findmyshift credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Findmyshift API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Findmyshift.

### Can the AI change my Findmyshift data?

Yes, if you approve it. 4 of the 19 Findmyshift tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`findmyshift_usage_status` is free). They do not change the limits of the Findmyshift API, which still apply. Each subscription covers this Findmyshift server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `findmyshift_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `findmyshift_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `findmyshift_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Findmyshift tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `findmyshift_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Findmyshift MCP server page](https://usefulapi.io/findmyshift/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
