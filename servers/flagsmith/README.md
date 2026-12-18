# Flagsmith MCP server

> Read flags, segments and audit logs; switch flags on or off in Flagsmith. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Flagsmith).

- Server URL: https://flagsmith.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/flagsmith/

## Connect Flagsmith to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Flagsmith by UsefulAPI, URL https://flagsmith.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Flagsmith%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fflagsmith.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http flagsmith https://flagsmith.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install flagsmith@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Flagsmith by UsefulAPI' https://flagsmith.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add flagsmith --url https://flagsmith.usefulapi.io/mcp`, then `codex mcp login flagsmith`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Flagsmith by UsefulAPI, URL https://flagsmith.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Flagsmith by UsefulAPI, URL https://flagsmith.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://flagsmith.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Flagsmith organisation API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Flagsmith → **Organisation Settings → API Access → Create API Key**. Your token is used only to call the Management API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which feature flags are turned on in production right now?
- Show me the audit log of changes to the checkout project this week.
- List the segments in our mobile project that match 'beta'.
- Turn off the new-search flag in staging.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Flagsmith server only.

## Tools (17)

### Read only (12)

- `flagsmith_list_organisations`: List organisations. List the organisations this API token can access. Good first call to find the organisation scope.
- `flagsmith_list_projects`: List projects. List the projects in the organisations this token can access, with their settings.
- `flagsmith_get_project`: Get project. Get one project's settings (name, organisation, migration status, edge identities).
- `flagsmith_list_environments`: List environments. List environments (for example Development, Staging, Production), optionally for one project. Each item has an api\_key you pass to the other environment tools.
- `flagsmith_get_environment`: Get environment. Get one environment's settings and its project, by environment API key.
- `flagsmith_list_features`: List features. List the feature flags in one project, with type, default state and tags. Use search to filter by name.
- `flagsmith_get_feature`: Get feature. Get one feature flag: its name, type, default value, description and tags.
- `flagsmith_list_feature_states`: List feature states. List the on/off state and value of each flag in one environment. Filter by feature id or feature name. Each item has an id you can pass to flagsmith\_set\_feature\_state\_enabled.
- `flagsmith_list_segments`: List segments. List the segments (rule-based groups of identities) in one project. Use q to search by name.
- `flagsmith_get_segment`: Get segment. Get one segment with its rules, description and membership counts.
- `flagsmith_list_identities`: List identities. List the identities (end users or devices with traits) known to one environment.
- `flagsmith_list_audit_log`: List audit log. List the audit log of one project: who changed which flag, segment or setting, and when.

### Changes data (1)

- `flagsmith_set_feature_state_enabled`: Turn a flag on or off in one environment. Set a flag on or off in one environment. This changes live behaviour for every SDK that reads that environment, so check the environment first (use Production with care). Use the id from flagsmith\_list\_feature\_states.

### Your UsefulAPI plan (4)

- `flagsmith_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `flagsmith_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Flagsmith tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `flagsmith_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Flagsmith (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `flagsmith_cancel_subscription`: Cancel the paid plan. Cancel every paid Flagsmith subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run flagsmith\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Flagsmith in Claude or ChatGPT?

Check which flags are on in one environment. Review who changed a flag or segment. Inspect the rules of a segment. Turn a flag on or off in one environment. See [what you can do](https://usefulapi.io/flagsmith/#uses) for the details.

### Is this an official Flagsmith product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Flagsmith. The server calls the Flagsmith API with your own Flagsmith access, so it sees only the data that your account can see.

### How do I connect Flagsmith to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Flagsmith by UsefulAPI** and the URL `https://flagsmith.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Flagsmith organisation API token**. Then turn on **Flagsmith by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http flagsmith https://flagsmith.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/flagsmith/#connect).

### How do I connect Flagsmith to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Flagsmith by UsefulAPI** and the URL `https://flagsmith.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Flagsmith organisation API token**. Then install **Flagsmith by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Flagsmith MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Flagsmith organisation API token**. See [Before you connect](https://usefulapi.io/flagsmith/#setup) for where to find it.

### Do I put my Flagsmith key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Flagsmith organisation API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Flagsmith credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Flagsmith API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Flagsmith.

### Can the AI change my Flagsmith data?

Yes, if you approve it. 1 of the 13 Flagsmith tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`flagsmith_usage_status` is free). They do not change the limits of the Flagsmith API, which still apply. Each subscription covers this Flagsmith server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `flagsmith_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `flagsmith_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `flagsmith_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Flagsmith tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `flagsmith_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Flagsmith MCP server page](https://usefulapi.io/flagsmith/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
