# SIGNL4 MCP server

> Read SIGNL4 alerts, teams, users and duty schedules; raise, acknowledge, close and annotate alerts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SIGNL4).

- Server URL: https://signl4.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/signl4/

## Connect SIGNL4 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SIGNL4 by UsefulAPI, URL https://signl4.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SIGNL4%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsignl4.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http signl4 https://signl4.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install signl4@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SIGNL4 by UsefulAPI' https://signl4.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add signl4 --url https://signl4.usefulapi.io/mcp`, then `codex mcp login signl4`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SIGNL4 by UsefulAPI, URL https://signl4.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SIGNL4 by UsefulAPI, URL https://signl4.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://signl4.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SIGNL4 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the SIGNL4 web portal under **Integrations → API Keys**. The key is used only to call the SIGNL4 API on your behalf; it is never shown to anyone.

## Example requests

- Which alerts are still open and unacknowledged right now?
- Who is on duty in our team right now and who is off?
- How many alerts did each team get over the last weeks?
- Show the timeline of our most recent alert, including who responded.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this SIGNL4 server only.

## Tools (22)

### Read only (14)

- `signl4_list_teams`: List teams. List the SIGNL4 teams the API key can access: id, name, description, time zone and member ids. Team ids are needed to raise alerts and to look up categories and duties.
- `signl4_get_team`: Get team. One SIGNL4 team: name, description, time zone, member ids.
- `signl4_list_users`: List users. List the SIGNL4 users the key can access with name, e-mail, contact addresses, activation state and duty status per team (dutyMode, onDutyTime). User ids are needed to acknowledge/close/annotate alerts.
- `signl4_get_user`: Get user. One SIGNL4 user: name, e-mail, contact addresses, time zone and duty status per team.
- `signl4_list_team_users`: List users of teams. List the users of the given teams (all accessible teams by default) with duty status. Teams that cannot be read are reported under `errors`.
- `signl4_list_categories`: List alert categories. List the alert categories of a team (name, color, keywords used to auto-classify alerts). The category name can be passed to signl4\_raise\_alert.
- `signl4_list_alerts`: List alerts. Search SIGNL4 alerts (signls), newest first, with status, severity, category and history (created, acknowledged, closed). Filter by team, status, creation time, text or external id. Up to 100 per page; pass the returned continuation\_token to get the next page. POST /v3/signls/paged (a read).
- `signl4_get_alert`: Get alert. Full detail of one alert: title, text, severity, category, status and delivery status, history (who acknowledged/closed it and when), parameters, attachments and escalations with per-user delivery.
- `signl4_get_alert_timeline`: Get alert timeline. The ordered timeline of an alert: creation, notifications, acknowledgements, annotations, escalations and remote actions.
- `signl4_get_alert_report`: Get alert report. Alert volume and response statistics per team over several time periods: acknowledged, closed and unhandled counts, overall and per category (optionally for one user). Teams that cannot be read are reported under `errors`.
- `signl4_list_duty_schedules`: List duty schedules. Planned on-call duty schedules (who is on duty when): start/end, team, user, tier, stand-in and shift info. Filter by team, user and time window. POST /v3/schedules (a read).
- `signl4_get_duty_status`: Get user duty status. Whether a user is currently on or off duty in each of their teams (dutyMode, onDutyTime, tier).
- `signl4_get_duty_summary`: Get duty summary. Duty assistant info per team: whether it is enabled and the last two (or all) duty periods.
- `signl4_list_audit_logs`: List audit logs. Audit log of changes and events in the SIGNL4 subscription (who changed what, when). Filter by team, time window and message text; pass the returned continuation\_token for the next page.

### Changes data (4)

- `signl4_raise_alert`: Raise alert. WRITE: raise a new alert in a SIGNL4 team. THIS NOTIFIES REAL PEOPLE: every team member currently on duty is paged (push, SMS and/or voice call according to their settings) and the alert escalates if nobody acknowledges it. Only use it when the user clearly asked to alert the team; never for tests unless they said so. Not idempotent: a second call pages the team again. Returns the new alert incl. its id.
- `signl4_acknowledge_alert`: Acknowledge alert. WRITE: acknowledge an alert on behalf of a SIGNL4 user (recorded in its history under that user). Stops escalation to further tiers for that alert.
- `signl4_close_alert`: Close alert. WRITE: close (resolve) an alert on behalf of a SIGNL4 user; it leaves the open list and stops all further notifications.
- `signl4_annotate_alert`: Annotate alert. WRITE: add a text note to an alert's timeline on behalf of a SIGNL4 user. The note is visible to the team in the app. It does not page anyone by itself.

### Your UsefulAPI plan (4)

- `signl4_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `signl4_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SIGNL4 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `signl4_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SIGNL4 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `signl4_cancel_subscription`: Cancel the paid plan. Cancel every paid SIGNL4 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run signl4\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SIGNL4 in Claude or ChatGPT?

Find alerts that are still open. See who is on duty now and later. Read what happened to an alert. Report alert volume and response per team. Raise an alert for a team. Acknowledge, annotate or close alerts. See [what you can do](https://usefulapi.io/signl4/#uses) for the details.

### Is this an official SIGNL4 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SIGNL4. The server calls the SIGNL4 API with your own SIGNL4 access, so it sees only the data that your account can see.

### How do I connect SIGNL4 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SIGNL4 by UsefulAPI** and the URL `https://signl4.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SIGNL4 API key**. Then turn on **SIGNL4 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http signl4 https://signl4.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/signl4/#connect).

### How do I connect SIGNL4 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SIGNL4 by UsefulAPI** and the URL `https://signl4.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SIGNL4 API key**. Then install **SIGNL4 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SIGNL4 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SIGNL4 API key**. See [Before you connect](https://usefulapi.io/signl4/#setup) for where to find it.

### Do I put my SIGNL4 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SIGNL4 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SIGNL4 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SIGNL4 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SIGNL4.

### Can the AI change my SIGNL4 data?

Yes, if you approve it. 4 of the 18 SIGNL4 tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`signl4_usage_status` is free). They do not change the limits of the SIGNL4 API, which still apply. Each subscription covers this SIGNL4 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `signl4_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `signl4_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `signl4_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SIGNL4 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `signl4_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SIGNL4 MCP server page](https://usefulapi.io/signl4/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
