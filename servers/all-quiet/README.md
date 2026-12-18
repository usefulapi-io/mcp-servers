# All Quiet MCP server

> Manage incidents and on-call: list/create/update incidents, who is on call, on-call overrides. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by All Quiet).

- Server URL: https://all-quiet.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/all-quiet/

## Connect All Quiet to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name All Quiet by UsefulAPI, URL https://all-quiet.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=All%20Quiet%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fall-quiet.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http all-quiet https://all-quiet.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install all-quiet@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'All Quiet by UsefulAPI' https://all-quiet.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add all-quiet --url https://all-quiet.usefulapi.io/mcp`, then `codex mcp login all-quiet`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name All Quiet by UsefulAPI, URL https://all-quiet.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name All Quiet by UsefulAPI, URL https://all-quiet.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://all-quiet.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **All Quiet API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in All Quiet → **Settings → API keys** (the Public API requires a Pro or Enterprise plan). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who is on call for the support team right now?
- List the open incidents from the past 7 days, most serious first.
- How many hours was the support team on call last week in total?
- Who has an on-call override scheduled for Jane Smith?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this All Quiet server only.

## Tools (15)

### Read only (8)

- `allquiet_list_incidents`: List incidents. Search/list incidents with filters (status, severity, team, user, search term, archived/snoozed, date range) and pagination.
- `allquiet_get_incident`: Get incident. Get a single incident by its id.
- `allquiet_get_incident_markdown`: Get incident as markdown. Get a markdown rendering of a single incident by its id (useful for pasting into a doc or chat).
- `allquiet_who_is_on_call`: Who is on call. Get who is currently (or at a given point in time) on call, optionally filtered by team/user.
- `allquiet_on_call_report`: On-call report. Get a summed on-call duration report over a time window, optionally filtered by user/team/escalation tier.
- `allquiet_list_teams`: List teams. Search/list teams, optionally filtered by display name.
- `allquiet_list_users`: List users. Search/list users, optionally filtered by email or display name.
- `allquiet_list_on_call_overrides`: List on-call overrides. Search/list on-call overrides for a given user.

### Changes data (3)

- `allquiet_create_incident`: Create incident. Creates a new incident on the LIVE account (may trigger alerting/paging). `status` and `severity` are free-form strings the API validates against your account's configuration — common `severity` values include "Warning", "Minor", "Major", "Critical", and `status` reflects the incident lifecycle (e.g. "Open"/"Resolved"); confirm the valid values for your account before calling.
- `allquiet_update_incident`: Update incident. Applies an operation to an existing LIVE incident: change its severity and/or append an intent (a lifecycle action such as acknowledge/resolve/reopen/snooze — a status transition). At least one of `changeSeverity` or `appendIntent` is required.
- `allquiet_create_on_call_override`: Create on-call override. Creates an on-call override for a user on the LIVE account (temporarily changes who is on call). `type` is a free-form override kind and `start`/`end` govern the override window — confirm the valid `type` values for your account.

### Your UsefulAPI plan (4)

- `allquiet_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `allquiet_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the All Quiet tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `allquiet_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for All Quiet (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `allquiet_cancel_subscription`: Cancel the paid plan. Cancel every paid All Quiet subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run allquiet\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with All Quiet in Claude or ChatGPT?

Find out who is on call now or at a given time. Review recent incidents and get one as markdown. Add up on-call hours for a team or person. Open an incident or change its severity or status. Check or set an on-call override for a user. See [what you can do](https://usefulapi.io/all-quiet/#uses) for the details.

### Is this an official All Quiet product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by All Quiet. The server calls the All Quiet API with your own All Quiet access, so it sees only the data that your account can see.

### How do I connect All Quiet to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **All Quiet by UsefulAPI** and the URL `https://all-quiet.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **All Quiet API key**. Then turn on **All Quiet by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http all-quiet https://all-quiet.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/all-quiet/#connect).

### How do I connect All Quiet to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **All Quiet by UsefulAPI** and the URL `https://all-quiet.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **All Quiet API key**. Then install **All Quiet by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted All Quiet MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **All Quiet API key**. See [Before you connect](https://usefulapi.io/all-quiet/#setup) for where to find it.

### Do I put my All Quiet key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **All Quiet API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my All Quiet credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the All Quiet API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in All Quiet.

### Can the AI change my All Quiet data?

Yes, if you approve it. 3 of the 11 All Quiet tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`allquiet_usage_status` is free). They do not change the limits of the All Quiet API, which still apply. Each subscription covers this All Quiet server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `allquiet_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `allquiet_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `allquiet_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a All Quiet tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `allquiet_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [All Quiet MCP server page](https://usefulapi.io/all-quiet/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
