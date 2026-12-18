# Toggl Track MCP server

> Read workspaces, projects and time entries; start, stop and add time entries in Toggl Track. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Toggl Track).

- Server URL: https://toggl-track.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/toggl-track/

## Connect Toggl Track to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Toggl Track by UsefulAPI, URL https://toggl-track.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Toggl%20Track%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftoggl-track.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http toggl-track https://toggl-track.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install toggl-track@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Toggl Track by UsefulAPI' https://toggl-track.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add toggl-track --url https://toggl-track.usefulapi.io/mcp`, then `codex mcp login toggl-track`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Toggl Track by UsefulAPI, URL https://toggl-track.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Toggl Track by UsefulAPI, URL https://toggl-track.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://toggl-track.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Toggl Track API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Toggl Track → **Profile settings** (API token). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What am I tracking right now, and for how long?
- Show my time entries from last week, grouped by project.
- Start a timer for the Website redesign project and tag it 'design'.
- Stop my running timer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Toggl Track server only.

## Tools (18)

### Read only (9)

- `toggl_get_me`: Get the current user. Return the account behind the API token: id, email, full name, default workspace id and timezone. Counts against the user's 30 requests per hour.
- `toggl_list_workspaces`: List workspaces. List the workspaces the user belongs to, with id, name and organization id. Call this first to find the workspace\_id the other tools need. Counts against the user's 30 requests per hour.
- `toggl_get_workspace_statistics`: Get workspace statistics. Return the statistics of one workspace: its counts of users, projects and similar totals. Counts against the workspace quota.
- `toggl_list_time_entries`: List time entries. List the user's time entries between two timestamps, as an array of entries (id, workspace id, project id, start, stop, duration in seconds, description, tags). The API returns at most 1000 entries. Counts against the user's 30 requests per hour.
- `toggl_get_current_time_entry`: Get the running time entry. Return the time entry that is running now, or null when nothing runs. Counts against the user's 30 requests per hour.
- `toggl_list_projects`: List projects. List the projects of one workspace, with id, name, client, active flag and billable flag.
- `toggl_get_project`: Get a project. Return one project of a workspace by id.
- `toggl_list_tags`: List tags. List the tags the user can attach to time entries. Counts against the user's 30 requests per hour.
- `toggl_list_clients`: List clients. List the clients the user can assign to projects. Counts against the user's 30 requests per hour.

### Changes data (5)

- `toggl_start_time_entry`: Start a time entry. Start a running time entry in a workspace now. Check toggl\_get\_current\_time\_entry first and stop any running entry. Stop this one with toggl\_stop\_time\_entry. Toggl Track API: POST /api/v9/workspaces/{workspace\_id}/time\_entries with duration -1.
- `toggl_stop_time_entry`: Stop a time entry. Stop a running time entry. Stopping an entry that already stopped returns an error.
- `toggl_create_time_entry`: Add a time entry. Add a finished time entry with a start time and a duration in seconds. Toggl computes the stop time. Each call creates a new entry.
- `toggl_create_project`: Create a project. Create a project in a workspace.
- `toggl_create_tag`: Create a tag. Create a tag in a workspace.

### Your UsefulAPI plan (4)

- `toggl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `toggl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Toggl Track tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `toggl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Toggl Track (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `toggl_cancel_subscription`: Cancel the paid plan. Cancel every paid Toggl Track subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run toggl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Toggl Track in Claude or ChatGPT?

Check the timer that is running now. Review last week's time by project. Start a timer for a project. Stop the running timer. Add a finished entry for past work. See [what you can do](https://usefulapi.io/toggl-track/#uses) for the details.

### Is this an official Toggl Track product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Toggl Track. The server calls the Toggl Track API with your own Toggl Track access, so it sees only the data that your account can see.

### How do I connect Toggl Track to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Toggl Track by UsefulAPI** and the URL `https://toggl-track.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Toggl Track API token**. Then turn on **Toggl Track by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http toggl-track https://toggl-track.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/toggl-track/#connect).

### How do I connect Toggl Track to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Toggl Track by UsefulAPI** and the URL `https://toggl-track.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Toggl Track API token**. Then install **Toggl Track by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Toggl Track MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Toggl Track API token**. See [Before you connect](https://usefulapi.io/toggl-track/#setup) for where to find it.

### Do I put my Toggl Track key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Toggl Track API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Toggl Track credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Toggl Track API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Toggl Track.

### Can the AI change my Toggl Track data?

Yes, if you approve it. 5 of the 14 Toggl Track tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`toggl_usage_status` is free). They do not change the limits of the Toggl Track API, which still apply. Each subscription covers this Toggl Track server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `toggl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `toggl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `toggl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Toggl Track tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `toggl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Toggl Track MCP server page](https://usefulapi.io/toggl-track/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
