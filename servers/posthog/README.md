# PostHog MCP server

> Read insights, dashboards, events, feature flags and error issues in PostHog. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PostHog).

- Server URL: https://posthog.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/posthog/

## Connect PostHog to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PostHog by UsefulAPI, URL https://posthog.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PostHog%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fposthog.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http posthog https://posthog.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install posthog@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PostHog by UsefulAPI' https://posthog.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add posthog --url https://posthog.usefulapi.io/mcp`, then `codex mcp login posthog`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PostHog by UsefulAPI, URL https://posthog.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PostHog by UsefulAPI, URL https://posthog.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://posthog.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PostHog personal API key**, **PostHog Cloud region** and **Project ID (number)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key under PostHog → **Settings → Personal API keys**. Give it only read scopes (this server never writes). The project ID is the number under **Project settings → Project ID**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which dashboards do we have, and what does the checkout funnel insight show this week?
- Which feature flags are active, and what is the rollout percentage of each?
- Show the most recent error issues and when each one first happened.
- Find the person with email jane@example.com and list the events they sent yesterday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PostHog server only.

## Tools (23)

### Read only (19)

- `posthog_list_organizations`: List organizations. List the organizations this API key can see, with their ids. Use an id with posthog\_list\_projects.
- `posthog_list_projects`: List projects. List the projects in one organization, with their numeric project ids and names.
- `posthog_list_insights`: List insights. List saved insights (analytics charts and queries) in the project, with names, short ids and last-viewed dates. Good first call to find an insight.
- `posthog_get_insight`: Get an insight. Get one insight by id: its name, query definition and filters, and its latest results when PostHog has them.
- `posthog_list_dashboards`: List dashboards. List dashboards in the project, with names, pin state and creators.
- `posthog_get_dashboard`: Get a dashboard. Get one dashboard by id with its tiles (the insights placed on it) and their latest results.
- `posthog_list_events`: List events. List raw captured events, newest first, optionally filtered by event name, person, distinct id or time range. Use a time range to keep results small.
- `posthog_list_event_definitions`: List event names. List the event names the project has seen, with verified and last-seen details. Good for finding the right event name before posthog\_list\_events.
- `posthog_list_persons`: List persons. List persons (identified or anonymous users) with their properties and distinct ids.
- `posthog_get_person`: Get a person. Get one person by id with all properties and linked distinct ids.
- `posthog_list_actions`: List actions. List actions (named groups of events and page rules) defined in the project.
- `posthog_list_cohorts`: List cohorts. List cohorts (saved groups of persons defined by filters), with names and counts.
- `posthog_list_feature_flags`: List feature flags. List feature flags with their keys, active state, rollout and creation details.
- `posthog_get_feature_flag`: Get a feature flag. Get one feature flag by id with its filters, rollout percentage and variants.
- `posthog_list_experiments`: List experiments. List experiments (A/B tests) with their status, linked feature flag and launch dates.
- `posthog_list_surveys`: List surveys. List surveys with their names, types, status and response settings.
- `posthog_list_error_tracking_issues`: List error issues. List error tracking issues (grouped exceptions) with their names, status and occurrence data.
- `posthog_list_session_recordings`: List session recordings. List session recordings (replays of user sessions) with ids, durations and start times. Metadata only; no video.
- `posthog_list_annotations`: List annotations. List chart annotations (dated notes such as a release or an incident) that appear on PostHog charts.

### Your UsefulAPI plan (4)

- `posthog_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `posthog_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PostHog tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `posthog_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PostHog (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `posthog_cancel_subscription`: Cancel the paid plan. Cancel every paid PostHog subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run posthog\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PostHog in Claude or ChatGPT?

Check dashboards and their insight results. Find the right event name and read recent events. Review feature flag rollouts. Triage error tracking issues. Look up a person and their properties. See [what you can do](https://usefulapi.io/posthog/#uses) for the details.

### Is this an official PostHog product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PostHog. The server calls the PostHog API with your own PostHog access, so it sees only the data that your account can see.

### How do I connect PostHog to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PostHog by UsefulAPI** and the URL `https://posthog.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PostHog personal API key**, **PostHog Cloud region** and **Project ID (number)**. Then turn on **PostHog by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http posthog https://posthog.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/posthog/#connect).

### How do I connect PostHog to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PostHog by UsefulAPI** and the URL `https://posthog.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PostHog personal API key**, **PostHog Cloud region** and **Project ID (number)**. Then install **PostHog by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PostHog MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PostHog personal API key**, **PostHog Cloud region** and **Project ID (number)**. See [Before you connect](https://usefulapi.io/posthog/#setup) for where to find them.

### Do I put my PostHog key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PostHog personal API key**, **PostHog Cloud region** and **Project ID (number)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PostHog credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PostHog API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PostHog.

### Can the AI change my PostHog data?

All 19 PostHog tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`posthog_usage_status` is free). They do not change the limits of the PostHog API, which still apply. Each subscription covers this PostHog server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `posthog_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `posthog_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `posthog_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PostHog tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `posthog_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PostHog MCP server page](https://usefulapi.io/posthog/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
