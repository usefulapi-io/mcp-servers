# Honeybadger MCP server

> Read faults, notices, deploys and uptime sites; resolve faults and comment in Honeybadger. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Honeybadger).

- Server URL: https://honeybadger.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/honeybadger/

## Connect Honeybadger to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Honeybadger by UsefulAPI, URL https://honeybadger.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Honeybadger%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhoneybadger.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http honeybadger https://honeybadger.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install honeybadger@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Honeybadger by UsefulAPI' https://honeybadger.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add honeybadger --url https://honeybadger.usefulapi.io/mcp`, then `codex mcp login honeybadger`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Honeybadger by UsefulAPI, URL https://honeybadger.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Honeybadger by UsefulAPI, URL https://honeybadger.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://honeybadger.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Honeybadger API token** and **Honeybadger region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Honeybadger → **User settings → API Access** (personal token, starts with `hbu_`), or an account token (`hba_`). Use the EU site if your account is in the EU region. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which faults got the most new occurrences this week in production?
- Show the latest notices for the checkout error and the request details.
- Did any deploy happen just before the error spike on Tuesday?
- Which uptime sites or check-ins are down right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Honeybadger server only.

## Tools (28)

### Read only (22)

- `honeybadger_get_token`: Get token details. Show the details of the API token this connection uses: kind (personal or account), scopes, account id, and the project ids it can reach. The token value itself is never returned.
- `honeybadger_get_account`: Get the account. Get the Honeybadger account that owns the token: name, email and whether it is active.
- `honeybadger_list_projects`: List projects. List the projects in the account (name, id, environments, error and uptime settings). Start here to get a project\_id for the other tools.
- `honeybadger_get_project`: Get a project. Get one project by id: name, environments and settings.
- `honeybadger_get_project_stats`: Get project stats. Get the summary statistics of one project.
- `honeybadger_list_project_occurrences`: List occurrence counts for all projects. Count error occurrences per project for a period (hour, day, week or month). Good for finding which project has the most errors.
- `honeybadger_list_faults`: List faults. List the error groups (faults) of one project. Filter with q, a time window, and order by recent or frequent.
- `honeybadger_get_fault`: Get a fault. Get one fault (error group) by id: class, message, counts, first and last seen, status (resolved, ignored, snoozed) and assignee.
- `honeybadger_get_fault_summary`: Get fault counts. Get counts of faults in a project, optionally filtered by q and a time window.
- `honeybadger_list_fault_notices`: List notices of a fault. List the notices (single error reports) of one fault, newest first, with request and environment details.
- `honeybadger_get_notice`: Get a notice. Get one notice (a single error report) by its uuid, with backtrace and context.
- `honeybadger_list_fault_comments`: List comments on a fault. List the comments left on one fault.
- `honeybadger_list_deploys`: List deploys. List recorded deploys of a project (time, environment, revision, who deployed). Use it to match an error spike with a release.
- `honeybadger_list_uptime_sites`: List uptime sites. List the uptime monitors (sites) of a project with their current state. Custom request headers and request body are never returned.
- `honeybadger_list_uptime_outages`: List outages of an uptime site. List the outages of one uptime site, with start and end times.
- `honeybadger_list_check_ins`: List check-ins. List the check-ins (cron or heartbeat monitors) of a project with their state and expected interval.
- `honeybadger_list_check_in_events`: List check-in events. List the events of one check-in (pings, misses, state changes).
- `honeybadger_list_environments`: List environments. List the environments of a project (for example production or staging).
- `honeybadger_list_alarms`: List alarms. List the Insights alarms of a project: their query, threshold and state.
- `honeybadger_list_alarm_history`: List alarm trigger history. List when one alarm triggered and recovered.
- `honeybadger_list_status_pages`: List status pages. List the status pages of the account with their name, domain and feature settings.
- `honeybadger_run_insights_query`: Run an Insights query. Run a read-only BadgerQL Insights query over a project's event streams, for example '@size \> 0 | limit 10'.

### Changes data (2)

- `honeybadger_resolve_faults`: Resolve faults. Mark the named faults as resolved. It changes only the fault ids you pass (up to 100). Use dry\_run true to preview without a change. Reopen a fault later by new errors or in the Honeybadger app.
- `honeybadger_create_fault_comment`: Comment on a fault. Add a comment to one fault. Visible to every project member. Mentions in the text notify the named members.

### Your UsefulAPI plan (4)

- `honeybadger_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `honeybadger_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Honeybadger tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `honeybadger_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Honeybadger (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `honeybadger_cancel_subscription`: Cancel the paid plan. Cancel every paid Honeybadger subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run honeybadger\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Honeybadger in Claude or ChatGPT?

Find the errors that happen most often. Match an error spike with a recent deploy. Read one error report with its request details. Check which uptime sites and check-ins are down. Resolve reviewed faults and leave a note. See [what you can do](https://usefulapi.io/honeybadger/#uses) for the details.

### Is this an official Honeybadger product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Honeybadger. The server calls the Honeybadger API with your own Honeybadger access, so it sees only the data that your account can see.

### How do I connect Honeybadger to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Honeybadger by UsefulAPI** and the URL `https://honeybadger.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Honeybadger API token** and **Honeybadger region**. Then turn on **Honeybadger by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http honeybadger https://honeybadger.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/honeybadger/#connect).

### How do I connect Honeybadger to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Honeybadger by UsefulAPI** and the URL `https://honeybadger.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Honeybadger API token** and **Honeybadger region**. Then install **Honeybadger by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Honeybadger MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Honeybadger API token** and **Honeybadger region**. See [Before you connect](https://usefulapi.io/honeybadger/#setup) for where to find them.

### Do I put my Honeybadger key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Honeybadger API token** and **Honeybadger region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Honeybadger credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Honeybadger API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Honeybadger.

### Can the AI change my Honeybadger data?

Yes, if you approve it. 2 of the 24 Honeybadger tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`honeybadger_usage_status` is free). They do not change the limits of the Honeybadger API, which still apply. Each subscription covers this Honeybadger server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `honeybadger_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `honeybadger_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `honeybadger_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Honeybadger tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `honeybadger_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Honeybadger MCP server page](https://usefulapi.io/honeybadger/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
