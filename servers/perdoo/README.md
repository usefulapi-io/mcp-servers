# Perdoo MCP server

> Read OKR objectives, key results, KPIs, initiatives, pillars and timeframes in Perdoo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Perdoo).

- Server URL: https://perdoo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/perdoo/

## Connect Perdoo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Perdoo by UsefulAPI, URL https://perdoo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Perdoo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fperdoo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http perdoo https://perdoo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install perdoo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Perdoo by UsefulAPI' https://perdoo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add perdoo --url https://perdoo.usefulapi.io/mcp`, then `codex mcp login perdoo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Perdoo by UsefulAPI, URL https://perdoo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Perdoo by UsefulAPI, URL https://perdoo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://perdoo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Perdoo Personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Perdoo → **Personal settings → API tokens**. The API needs a Premium or Supreme plan. The token uses your user rights, and it is never shown to anyone.

## Example requests

- Which objectives are behind their progress this quarter?
- List the key results led by Sam and show their current values.
- Show the KPIs that are off track with their commit status.
- Which strategic pillars are active in the current timeframe?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Perdoo server only.

## Tools (17)

### Read only (13)

- `perdoo_get_me`: Get current user. Get the Perdoo user that owns this API token: id, name, and email. The token uses this user's rights. No arguments.
- `perdoo_list_timeframes`: List timeframes. List planning timeframes (cycles such as quarters) newest first, with pagination. Optional: active, excludeArchived. Returns edges\[\].node and pageInfo.
- `perdoo_list_users`: List users. List users in the Perdoo account (names, emails, roles). Optional: isActive, filter by name. Returns edges\[\].node and pageInfo.
- `perdoo_list_groups`: List groups. List teams and groups in the Perdoo account, ordered by name. Optional: filter by name, archived flag. Returns edges\[\].node and pageInfo.
- `perdoo_list_objectives`: List objectives. List OKR objectives with pagination. Optional filters: name contains, lead user UUID, group UUID, cadence UUID, parent objective UUID. Returns progress, status, lead, timeframe, and child count.
- `perdoo_get_objective`: Get objective. Get one OKR objective by UUID: progress, status, stage, dates, lead, timeframe, groups, key results, children, contributors, and tags.
- `perdoo_list_key_results`: List key results. List key results with pagination. Optional filters: name contains, objective UUID, lead user UUID, parent UUID, archived. Returns values, progress status, lead, and objective.
- `perdoo_get_key_result`: Get key result. Get one key result by UUID: start, current, and target values, unit, type, dates, lead, objective, contributors, and tags.
- `perdoo_list_kpis`: List KPIs. List KPIs (metrics) with pagination. Optional filters: name contains, lead user UUID, goal UUID, parent UUID, company goal flag, archived. Returns values, unit, commit status, lead, and goal.
- `perdoo_get_kpi`: Get KPI. Get one KPI by UUID: start, current, and target values, unit, aggregation, thresholds, lead, goal, groups, tags, and children.
- `perdoo_list_initiatives`: List initiatives. List initiatives (projects that support an objective) with pagination. Optional filters: name contains, objective UUID, lead user UUID, archived. Returns status, dates, lead, and objective.
- `perdoo_list_strategic_pillars`: List strategic pillars. List strategic pillars (top-level strategy goals) with pagination. Optional filters: lead user UUID, parent UUID, archived. Returns progress, dates, lead, and timeframe.
- `perdoo_get_strategic_pillar`: Get strategic pillar. Get one strategic pillar by UUID: progress, dates, lead, timeframe, groups, children, and tags.

### Your UsefulAPI plan (4)

- `perdoo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `perdoo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Perdoo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `perdoo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Perdoo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `perdoo_cancel_subscription`: Cancel the paid plan. Cancel every paid Perdoo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run perdoo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Perdoo in Claude or ChatGPT?

Review objectives and their progress. Check key result values against targets. Check KPI values and commit status. Review strategic pillars and initiatives. Look up users, groups and their objectives. See [what you can do](https://usefulapi.io/perdoo/#uses) for the details.

### Is this an official Perdoo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Perdoo. The server calls the Perdoo API with your own Perdoo access, so it sees only the data that your account can see.

### How do I connect Perdoo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Perdoo by UsefulAPI** and the URL `https://perdoo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Perdoo Personal API token**. Then turn on **Perdoo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http perdoo https://perdoo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/perdoo/#connect).

### How do I connect Perdoo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Perdoo by UsefulAPI** and the URL `https://perdoo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Perdoo Personal API token**. Then install **Perdoo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Perdoo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Perdoo Personal API token**. See [Before you connect](https://usefulapi.io/perdoo/#setup) for where to find it.

### Do I put my Perdoo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Perdoo Personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Perdoo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Perdoo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Perdoo.

### Can the AI change my Perdoo data?

All 13 Perdoo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`perdoo_usage_status` is free). They do not change the limits of the Perdoo API, which still apply. Each subscription covers this Perdoo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `perdoo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `perdoo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `perdoo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Perdoo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `perdoo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Perdoo MCP server page](https://usefulapi.io/perdoo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
