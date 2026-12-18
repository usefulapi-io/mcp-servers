# Portkey MCP server

> Read AI-gateway analytics, configs, virtual keys, workspaces and users; log request feedback. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Portkey).

- Server URL: https://portkey.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/portkey/

## Connect Portkey to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Portkey by UsefulAPI, URL https://portkey.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Portkey%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fportkey.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http portkey https://portkey.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install portkey@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Portkey by UsefulAPI' https://portkey.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add portkey --url https://portkey.usefulapi.io/mcp`, then `codex mcp login portkey`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Portkey by UsefulAPI, URL https://portkey.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Portkey by UsefulAPI, URL https://portkey.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://portkey.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Portkey API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Portkey app → **API Keys** (an organization-level key is needed for admin/analytics endpoints). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How much did our AI requests cost over the last 7 days?
- Which models used the most tokens this month?
- Show the error rate trend for the past week.
- List the members of our workspace and the role each one has.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Portkey server only.

## Tools (20)

### Read only (15)

- `portkey_get_analytics_graph`: Get analytics graph. Get a time-series analytics graph for a single metric (cost, requests, tokens, latency, error-rate, cache-hit-rate, …) over a time window. Optionally scope by virtual keys, configs, or metadata.
- `portkey_get_analytics_group`: Get analytics group. Get grouped analytics (aggregated by models, users, or metadata) over a time window.
- `portkey_list_configs`: List configs. List gateway configs (routing/fallback/retry/cache rulesets applied to requests).
- `portkey_get_config`: Get config. Get a single gateway config by slug (or id), including its routing rules.
- `portkey_list_api_keys`: List API keys. List API keys in the organization/workspace (metadata only — secrets are never returned).
- `portkey_get_api_key`: Get API key. Get a single API key's metadata by id (the secret is never returned).
- `portkey_list_virtual_keys`: List virtual keys. List virtual keys (the aliases that map to provider credentials + budget/rate limits used in requests).
- `portkey_get_virtual_key`: Get virtual key. Get a single virtual key by slug, including its provider + limits.
- `portkey_list_workspaces`: List workspaces. List workspaces in the organization.
- `portkey_get_workspace`: Get workspace. Get a single workspace by slug/id.
- `portkey_list_workspace_members`: List workspace members. List members of a workspace (users + their roles).
- `portkey_list_users`: List users. List users in the organization. Filter by role or email.
- `portkey_get_user`: Get user. Get a single user by id.
- `portkey_list_user_invites`: List user invites. List pending user invitations to the organization.
- `portkey_list_audit_logs`: List audit logs. List audit log entries (admin actions across the organization).

### Changes data (1)

- `portkey_create_feedback`: Create feedback. WRITES a feedback record into the Portkey account, attached to a request/trace by trace\_id. Use for logging a quality score (typically -10..10) with an optional weight (0..1) and metadata.

### Your UsefulAPI plan (4)

- `portkey_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `portkey_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Portkey tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `portkey_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Portkey (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `portkey_cancel_subscription`: Cancel the paid plan. Cancel every paid Portkey subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run portkey\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Portkey in Claude or ChatGPT?

Track cost, tokens, errors and latency over time. Compare models, users or metadata by usage. Review gateway configs and their routing rules. Check virtual keys, their limits and API keys. Review users, invites and admin actions. Log a quality score for a request. See [what you can do](https://usefulapi.io/portkey/#uses) for the details.

### Is this an official Portkey product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Portkey. The server calls the Portkey API with your own Portkey access, so it sees only the data that your account can see.

### How do I connect Portkey to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Portkey by UsefulAPI** and the URL `https://portkey.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Portkey API key**. Then turn on **Portkey by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http portkey https://portkey.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/portkey/#connect).

### How do I connect Portkey to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Portkey by UsefulAPI** and the URL `https://portkey.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Portkey API key**. Then install **Portkey by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Portkey MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Portkey API key**. See [Before you connect](https://usefulapi.io/portkey/#setup) for where to find it.

### Do I put my Portkey key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Portkey API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Portkey credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Portkey API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Portkey.

### Can the AI change my Portkey data?

Yes, if you approve it. 1 of the 16 Portkey tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`portkey_usage_status` is free). They do not change the limits of the Portkey API, which still apply. Each subscription covers this Portkey server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `portkey_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `portkey_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `portkey_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Portkey tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `portkey_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Portkey MCP server page](https://usefulapi.io/portkey/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
