# PagerTree MCP server

> Read alerts, teams and on-call shifts; create, acknowledge and resolve alerts in PagerTree. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PagerTree).

- Server URL: https://pagertree.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pagertree/

## Connect PagerTree to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PagerTree by UsefulAPI, URL https://pagertree.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PagerTree%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpagertree.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pagertree https://pagertree.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pagertree@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PagerTree by UsefulAPI' https://pagertree.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pagertree --url https://pagertree.usefulapi.io/mcp`, then `codex mcp login pagertree`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PagerTree by UsefulAPI, URL https://pagertree.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PagerTree by UsefulAPI, URL https://pagertree.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pagertree.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PagerTree API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it on your PagerTree **User Settings** page. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who is on call for our platform team right now?
- List the open alerts with critical urgency.
- Create a high-urgency alert for the payments team saying checkout is slow.
- Acknowledge the alert about the database backup and add a comment that I am on it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PagerTree server only.

## Tools (22)

### Read only (14)

- `pagertree_list_alerts`: List alerts. List alerts in the PagerTree account. Filter by state (open, dropped, suppressed, snoozed, acknowledged, resolved) or urgency.
- `pagertree_get_alert`: Get an alert. Get one alert by id: title, description, urgency, state, tags, acknowledged and resolved times.
- `pagertree_list_alert_comments`: List alert comments. List the comments on one alert, in the order PagerTree returns them.
- `pagertree_list_teams`: List teams. List the teams in the PagerTree account. Each team has one active schedule and one active escalation policy.
- `pagertree_get_team`: Get a team. Get one team by id.
- `pagertree_get_team_oncall`: Get who is on call for a team. Return the people on call for a team right now. Handles repeating events and rotations.
- `pagertree_list_team_alerts`: List a team's alerts. List the alerts assigned to one team.
- `pagertree_list_schedules`: List schedules. List the on-call schedules in the PagerTree account.
- `pagertree_get_schedule_oncall`: Get who is on call for a schedule. Return the people on call for a schedule right now. Handles repeating events and rotations.
- `pagertree_list_schedule_window_events`: List a schedule's on-call shifts in a time window. Return who is on call for a schedule between two UTC times, with repeating events and rotations expanded.
- `pagertree_list_escalation_policies`: List escalation policies. List the escalation policies. Each policy sets how an alert moves through a team's on-call schedule.
- `pagertree_list_users`: List users. List the users in the PagerTree account with their emails and phones.
- `pagertree_list_integrations`: List integrations. List the integrations that send alerts into PagerTree (monitoring tools, email, and so on).
- `pagertree_list_maintenance_windows`: List maintenance windows. List the maintenance windows: named start and end times, with a time zone, linked to integrations.

### Changes data (4)

- `pagertree_create_alert`: Create an alert. Create an alert and notify its destinations right away. Give a title, an urgency and at least one destination (team, router or account user). Set incident to flag it as an incident.
- `pagertree_acknowledge_alert`: Acknowledge an alert. Acknowledge an alert to stop its escalation. The alert must be open, dropped, suppressed or snoozed.
- `pagertree_resolve_alert`: Resolve an alert. Resolve an alert and close it. The alert must be open, dropped, acknowledged or snoozed.
- `pagertree_add_alert_comment`: Add a comment to an alert. Add a comment to an alert, for example a status note for the on-call team.

### Your UsefulAPI plan (4)

- `pagertree_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pagertree_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PagerTree tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pagertree_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PagerTree (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pagertree_cancel_subscription`: Cancel the paid plan. Cancel every paid PagerTree subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pagertree\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PagerTree in Claude or ChatGPT?

See who is on call right now. Review open alerts and their comments. Check teams, policies and integrations. Open an alert for a team. Acknowledge an alert and post a status note. Close an alert after the fix. See [what you can do](https://usefulapi.io/pagertree/#uses) for the details.

### Is this an official PagerTree product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PagerTree. The server calls the PagerTree API with your own PagerTree access, so it sees only the data that your account can see.

### How do I connect PagerTree to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PagerTree by UsefulAPI** and the URL `https://pagertree.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PagerTree API key**. Then turn on **PagerTree by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pagertree https://pagertree.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pagertree/#connect).

### How do I connect PagerTree to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PagerTree by UsefulAPI** and the URL `https://pagertree.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PagerTree API key**. Then install **PagerTree by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PagerTree MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PagerTree API key**. See [Before you connect](https://usefulapi.io/pagertree/#setup) for where to find it.

### Do I put my PagerTree key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PagerTree API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PagerTree credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PagerTree API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PagerTree.

### Can the AI change my PagerTree data?

Yes, if you approve it. 4 of the 18 PagerTree tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pagertree_usage_status` is free). They do not change the limits of the PagerTree API, which still apply. Each subscription covers this PagerTree server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pagertree_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pagertree_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pagertree_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PagerTree tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pagertree_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PagerTree MCP server page](https://usefulapi.io/pagertree/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
