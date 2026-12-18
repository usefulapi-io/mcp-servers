# Chili Piper MCP server

> Read routers, routing logs, meetings and bookable slots in Chili Piper. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Chili Piper).

- Server URL: https://chili-piper.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/chili-piper/

## Connect Chili Piper to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Chili Piper by UsefulAPI, URL https://chili-piper.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Chili%20Piper%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchili-piper.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http chili-piper https://chili-piper.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install chili-piper@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Chili Piper by UsefulAPI' https://chili-piper.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add chili-piper --url https://chili-piper.usefulapi.io/mcp`, then `codex mcp login chili-piper`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Chili Piper by UsefulAPI, URL https://chili-piper.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Chili Piper by UsefulAPI, URL https://chili-piper.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://chili-piper.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Chili Piper API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Chili Piper **Command Center** (an Admin creates the key). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Why did this lead not get a meeting? Trace the Concierge router decision for it.
- Which reps had the most round-robin meetings last week, and which were cancelled?
- Show the Distro routers in our EMEA workspace that are not active.
- List the bookable slots for our 30-minute demo next Tuesday for two attendees.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Chili Piper server only.

## Tools (31)

### Read only (27)

- `chilipiper_get_tenant`: Get tenant info. Get the organization's top-level configuration and metadata for the API key.
- `chilipiper_list_workspaces`: List workspaces. List the workspaces that split the organization, with their workspaceIds.
- `chilipiper_list_workspace_users`: List workspace users. List the members of a workspace, or all org users when workspaceId is omitted.
- `chilipiper_find_users`: Find users. Find users by email or name and get their userIds.
- `chilipiper_get_user`: Get a user. Get the full profile of one user by userId, including licenses and managed workspaces.
- `chilipiper_list_teams`: List teams. List teams and their ids. Filter by workspace, name or member. Chili Piper API: PUT /v2/org/team (read; JSON filter body).
- `chilipiper_list_concierge_routers`: List concierge routers. List every Concierge router with its config and CRM data-field mappings.
- `chilipiper_get_concierge_router`: Get a concierge router. Get one Concierge router's identity, routing summary and full config.
- `chilipiper_get_concierge_logs`: Get concierge routing logs. Audit a Concierge router's routing decisions in a time window.
- `chilipiper_list_distro_routers`: List distro routers. List every Distro router with its routerId, status and triggers.
- `chilipiper_get_distro_router`: Get a distro router. Get one Distro router's identity, activation status and routing summary.
- `chilipiper_list_distro_logs`: List distro routing logs. List a workspace's Distro router runs, one row per record, with filters.
- `chilipiper_get_distro_log`: Get a distro routing trace. Get the per-stage evaluation trace that explains one Distro routing decision.
- `chilipiper_list_handoff_routers`: List handoff routers. List Handoff routers and what each one routes.
- `chilipiper_get_handoff_router`: Get a handoff router. Get one Handoff router's identity and routing summary.
- `chilipiper_list_rules`: List routing rules. Browse reusable routing rules to find ruleIds and revisions.
- `chilipiper_list_meetings`: List meetings. List meetings that start in a time window. The window must be at most 7 days wide. Chili Piper API: PUT /v2/org/meetings/meetings (read; JSON filter body).
- `chilipiper_get_meeting`: Get a meeting. Get the full record of one meeting by its UUID.
- `chilipiper_list_meeting_types`: List team meeting types. List the team meeting types (durations, invite text, locations) of a workspace.
- `chilipiper_get_meeting_type`: Get a team meeting type. Get one team meeting type by id, including its reminders.
- `chilipiper_list_available_slots`: List available meeting slots. List bookable start times for a meeting type over a time interval, paginated. Pass the vendor request body as-is: expectedHost, attendees, meetingTypeRef {id, timestamp}, interval {startsAt, duration} and optional pagination.
- `chilipiper_list_round_robin_links`: List round-robin scheduling links. List round-robin scheduling links (distribution-backed booking URLs), with optional filters.
- `chilipiper_list_distributions`: List distributions. List round-robin distributions in the organization, filtered by name or assignment type. Chili Piper API: PUT /v2/org/distribution/list (read; JSON filter body).
- `chilipiper_get_distribution_settings`: Get distribution fairness settings. Read a workspace's round-robin fairness settings (vacation calibration, credit-back, reset period).
- `chilipiper_list_chat_logs`: List chat AI conversation logs. List a workspace's Chat AI conversation logs over a time window, with filters.
- `chilipiper_get_chat_transcript`: Get a guest's chat transcript. Read one guest's full Chat AI conversation, newest message first, in pages.
- `chilipiper_list_data_fields`: List data fields. List the organization's data fields (custom, default and internal) with their reference, object type and data type.

### Your UsefulAPI plan (4)

- `chilipiper_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `chilipiper_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Chili Piper tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `chilipiper_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Chili Piper (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `chilipiper_cancel_subscription`: Cancel the paid plan. Cancel every paid Chili Piper subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run chilipiper\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Chili Piper in Claude or ChatGPT?

Trace why a lead did not get a meeting. Find Distro routers that are not active. Review meetings and round-robin fairness settings. Find bookable slots for a demo. Read a guest's Chat AI conversation. See [what you can do](https://usefulapi.io/chili-piper/#uses) for the details.

### Is this an official Chili Piper product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Chili Piper. The server calls the Chili Piper API with your own Chili Piper access, so it sees only the data that your account can see.

### How do I connect Chili Piper to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Chili Piper by UsefulAPI** and the URL `https://chili-piper.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Chili Piper API key**. Then turn on **Chili Piper by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http chili-piper https://chili-piper.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/chili-piper/#connect).

### How do I connect Chili Piper to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Chili Piper by UsefulAPI** and the URL `https://chili-piper.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Chili Piper API key**. Then install **Chili Piper by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Chili Piper MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Chili Piper API key**. See [Before you connect](https://usefulapi.io/chili-piper/#setup) for where to find it.

### Do I put my Chili Piper key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Chili Piper API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Chili Piper credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Chili Piper API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Chili Piper.

### Can the AI change my Chili Piper data?

All 27 Chili Piper tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`chilipiper_usage_status` is free). They do not change the limits of the Chili Piper API, which still apply. Each subscription covers this Chili Piper server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `chilipiper_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `chilipiper_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `chilipiper_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Chili Piper tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `chilipiper_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Chili Piper MCP server page](https://usefulapi.io/chili-piper/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
