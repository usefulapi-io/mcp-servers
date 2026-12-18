# Raygun MCP server

> List error groups, traces and deployments, and resolve errors or create deployments in Raygun. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Raygun).

- Server URL: https://raygun.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/raygun/

## Connect Raygun to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Raygun by UsefulAPI, URL https://raygun.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Raygun%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fraygun.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http raygun https://raygun.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install raygun@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Raygun by UsefulAPI' https://raygun.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add raygun --url https://raygun.usefulapi.io/mcp`, then `codex mcp login raygun`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Raygun by UsefulAPI, URL https://raygun.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Raygun by UsefulAPI, URL https://raygun.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://raygun.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Raygun personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Raygun → **My Settings → Personal access tokens**, with the scopes you want this server to use (for example applications:read and deployments:write). Your token is used only to call the Raygun API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which errors are new in our latest deployment, and how often did they happen?
- Show the slowest API traces from the last 24 hours.
- Resolve the error group about the checkout timeout and add a comment with the fix.
- Create a deployment marker for version 2.4.0 with today's commit.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Raygun server only.

## Tools (32)

### Read only (23)

- `raygun_list_applications`: List applications. List the Raygun applications the token can access. Start here to get application identifiers. GET /applications (scope applications:read).
- `raygun_get_application`: Get application. Get one application by identifier: name, plan, whether crash, APM and RUM data have arrived.
- `raygun_list_error_groups`: List error groups. List error groups (distinct errors) for an application, with status and last occurrence.
- `raygun_get_error_group`: Get error group. Get one error group: message, status (active, resolved, ignored), first and last occurrence.
- `raygun_list_error_instances`: List error instances. List individual occurrences of one error group, newest first.
- `raygun_get_error_instance`: Get error instance. Get one error occurrence with its stack trace, client, request and breadcrumbs. Omit error\_instance\_id to get the latest occurrence of the group. GET .../instance/{instance} or .../instance/latest.
- `raygun_list_deployments`: List deployments. List deployments of an application (release markers used for error tracking).
- `raygun_get_latest_deployment`: Get latest deployment. Get the most recent deployment of an application.
- `raygun_get_deployment`: Get deployment. Get one deployment by identifier: version, owner, commit and deploy time.
- `raygun_list_customers`: List customers. List end-user customers seen by an application (identified users).
- `raygun_get_customer`: Get customer. Get one customer seen by an application.
- `raygun_list_sessions`: List sessions. List real-user sessions for an application.
- `raygun_get_session`: Get session. Get one real-user session: page views and errors in order.
- `raygun_list_pages`: List pages. List monitored web or mobile pages of an application with their performance data.
- `raygun_get_page`: Get page. Get one monitored page by identifier.
- `raygun_search_apm_issues`: Search APM issues. Search APM issues (performance problems such as slow queries or N+1 queries) in a time window of at most 30 days.
- `raygun_get_apm_issue`: Get APM issue. Get one APM issue with its occurrence metrics and example traces.
- `raygun_search_apm_traces`: Search APM traces. Search APM request traces in a time window of at most 30 days, optionally by duration or HTTP status.
- `raygun_get_apm_trace`: Get APM trace. Get one APM trace: its calls, threads and issues.
- `raygun_get_error_time_series`: Get error time series. Count error instances over time for an application, optionally for some error groups.
- `raygun_list_teams`: List teams. List the teams of the plan the token belongs to. GET /teams (scope teams:read).
- `raygun_get_team`: Get team. Get one team by identifier.
- `raygun_list_plans`: List plans. List the Raygun plan(s) the token belongs to, with limits.

### Changes data (5)

- `raygun_resolve_error_group`: Resolve error group. Mark an error group as resolved. Reversible with raygun\_activate\_error\_group.
- `raygun_ignore_error_group`: Ignore error group. Ignore an error group, so new occurrences do not raise alerts. Reversible with raygun\_activate\_error\_group. POST .../ignore.
- `raygun_activate_error_group`: Activate error group. Set an error group back to active (undo resolve or ignore). POST .../activate.
- `raygun_comment_error_group`: Comment on error group. Add a comment to an error group. Creates a new comment each call. POST .../comment.
- `raygun_create_deployment`: Create deployment. Record a deployment (release marker) for an application. Creates a new record each call.

### Your UsefulAPI plan (4)

- `raygun_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `raygun_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Raygun tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `raygun_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Raygun (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `raygun_cancel_subscription`: Cancel the paid plan. Cancel every paid Raygun subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run raygun\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Raygun in Claude or ChatGPT?

Review errors after the latest deployment. Read one error with its stack trace. Find slow API traces. Check the error trend over time. Resolve an error group after a fix. Record a deployment for a release. See [what you can do](https://usefulapi.io/raygun/#uses) for the details.

### Is this an official Raygun product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Raygun. The server calls the Raygun API with your own Raygun access, so it sees only the data that your account can see.

### How do I connect Raygun to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Raygun by UsefulAPI** and the URL `https://raygun.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Raygun personal access token**. Then turn on **Raygun by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http raygun https://raygun.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/raygun/#connect).

### How do I connect Raygun to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Raygun by UsefulAPI** and the URL `https://raygun.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Raygun personal access token**. Then install **Raygun by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Raygun MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Raygun personal access token**. See [Before you connect](https://usefulapi.io/raygun/#setup) for where to find it.

### Do I put my Raygun key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Raygun personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Raygun credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Raygun API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Raygun.

### Can the AI change my Raygun data?

Yes, if you approve it. 5 of the 28 Raygun tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`raygun_usage_status` is free). They do not change the limits of the Raygun API, which still apply. Each subscription covers this Raygun server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `raygun_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `raygun_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `raygun_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Raygun tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `raygun_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Raygun MCP server page](https://usefulapi.io/raygun/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
