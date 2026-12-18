# Scalingo MCP server

> Manage Scalingo PaaS apps, deployments, containers, logs and env vars from your AI assistant. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Scalingo).

- Server URL: https://scalingo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/scalingo/

## Connect Scalingo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Scalingo by UsefulAPI, URL https://scalingo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Scalingo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fscalingo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http scalingo https://scalingo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install scalingo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Scalingo by UsefulAPI' https://scalingo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add scalingo --url https://scalingo.usefulapi.io/mcp`, then `codex mcp login scalingo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Scalingo by UsefulAPI, URL https://scalingo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Scalingo by UsefulAPI, URL https://scalingo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://scalingo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Scalingo API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one at **dashboard.scalingo.com → your name → API tokens** (it looks like `tk-us-…`). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the status and container count of each of my apps.
- Show the most recent deployment of my website and its status.
- Show the current status and recent activity of my website.
- Show the current number and size of my website's web containers.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Scalingo server only.

## Tools (25)

### Read only (17)

- `scalingo_list_apps`: List apps. List all Scalingo apps you can access in the current region. Scalingo API: GET /v1/apps. Returns { apps: \[...\] }.
- `scalingo_get_app`: Get an app. Fetch a single app's details (region, stack, status, URLs, flags). Scalingo API: GET /v1/apps/{app}. Returns { app }.
- `scalingo_list_containers`: List containers (formation). List an app's container formation — the running process types with their amount and size (the current scaling). Scalingo API: GET /v1/apps/{app}/containers. Returns { containers: \[{ name, amount, size }\] }.
- `scalingo_get_app_stats`: Get container stats. Real-time per-container resource stats (CPU / memory / swap usage) for an app. Scalingo API: GET /v1/apps/{app}/stats. Returns { stats: \[...\] }.
- `scalingo_list_deployments`: List deployments. List an app's deployments (most recent first), paginated. Scalingo API: GET /v1/apps/{app}/deployments. Returns { deployments: \[...\], meta: { pagination } }.
- `scalingo_get_deployment`: Get a deployment. Fetch a single deployment's details (status, git\_ref, pusher, image size, timestamps). Scalingo API: GET /v1/apps/{app}/deployments/{deployment\_id}. Returns { deployment }.
- `scalingo_get_app_logs`: Get recent app logs. Fetch recent application log lines. Scalingo returns an authenticated logs\_url (GET /v1/apps/{app}/logs → { logs\_url }); this tool then downloads the last N lines from it (dump mode) and returns them as text. Returns { logs\_url, lines }. If the follow-up download fails, only logs\_url is returned so you can fetch it yourself.
- `scalingo_list_variables`: List environment variables. List an app's environment variables. WARNING: this exposes secret VALUES (API keys, database URLs, etc.). Scalingo API: GET /v1/apps/{app}/variables. Returns { variables: \[{ id, name, value }\] }.
- `scalingo_list_collaborators`: List collaborators. List an app's collaborators (users invited to the app) and their status. Scalingo API: GET /v1/apps/{app}/collaborators. Returns { collaborators: \[...\] }.
- `scalingo_list_domains`: List domains. List an app's custom domains and their TLS/canonical status. Scalingo API: GET /v1/apps/{app}/domains. Returns { domains: \[...\] }.
- `scalingo_list_addons`: List addons. List the addons (databases, services) provisioned on an app. Scalingo API: GET /v1/apps/{app}/addons. Returns { addons: \[...\] }.
- `scalingo_list_addon_providers`: List addon providers. List the addon providers available on Scalingo (databases, monitoring, etc.) with their plans embedded. Scalingo API: GET /v1/addon\_providers. Returns { addon\_providers: \[{ ..., plans: \[...\] }\] }.
- `scalingo_list_app_events`: List app events. List an app's activity events (deployments, scaling, restarts, collaborator changes, etc.), paginated. Scalingo API: GET /v1/apps/{app}/events. Returns { events: \[...\], meta: { pagination } }.
- `scalingo_get_operation`: Get an operation. Poll the status of an asynchronous operation (e.g. a scale or restart returns an operation to track). Scalingo API: GET /v1/apps/{app}/operations/{operation\_id}. Returns { operation } with status pending|running|done|error.
- `scalingo_list_regions`: List regions. List the Scalingo regions available to your account, each with its API/dashboard/database hosts. Useful to discover the right SCALINGO\_REGION. Scalingo API: GET (auth host) /v1/regions. Returns { regions: \[...\] }.
- `scalingo_get_account`: Get current account. Fetch the authenticated user's account (id, email, username, fullname, company). Scalingo API: GET /v1/users/self. Returns { user }.
- `scalingo_request`: Raw read request. Power-user escape hatch: GET any Scalingo API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Path is taken after /v1 (e.g. "/apps/my-app/alerts"). By default hits the regional API; set on\_auth\_host:true for auth-host resources (regions, scm\_integrations, tokens). Scalingo API: GET {path}.

### Changes data (4)

- `scalingo_restart_app`: Restart app. MUTATES Scalingo infrastructure — restarts an app's containers. Optionally restart only specific process types via scope; omit scope to restart everything. Returns 202 Accepted (track via scalingo\_get\_operation).
- `scalingo_scale_app`: Scale app. MUTATES Scalingo infrastructure — sets the container formation (number and/or size of each process type). Only the container types you include are changed. Returns 202 Accepted (track via scalingo\_get\_operation).
- `scalingo_set_variables`: Set environment variables (bulk). MUTATES Scalingo infrastructure — creates or updates environment variables in bulk (each { name, value } is created if new or updated if it exists). This usually triggers a restart to apply the new env. Names ≤64 chars, values ≤8192 chars. Scalingo API: PUT /v1/apps/{app}/variables. Returns { variables }.
- `scalingo_trigger_deployment`: Trigger a deployment. MUTATES Scalingo infrastructure — triggers a new deployment from a source archive URL (a tar.gz reachable by Scalingo). To roll back, re-deploy a previous git\_ref/archive — there is no separate rollback endpoint. Scalingo API: POST /v1/apps/{app}/deployments. Returns { deployment }.

### Your UsefulAPI plan (4)

- `scalingo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `scalingo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Scalingo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `scalingo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Scalingo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `scalingo_cancel_subscription`: Cancel the paid plan. Cancel every paid Scalingo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run scalingo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Scalingo in Claude or ChatGPT?

Check app status, containers and resource use. Review recent deployments and app events. Read recent app logs. Audit domains, addons and collaborators of an app. Restart, scale, set variables or deploy an app. See [what you can do](https://usefulapi.io/scalingo/#uses) for the details.

### Is this an official Scalingo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Scalingo. The server calls the Scalingo API with your own Scalingo access, so it sees only the data that your account can see.

### How do I connect Scalingo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Scalingo by UsefulAPI** and the URL `https://scalingo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Scalingo API token**. Then turn on **Scalingo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http scalingo https://scalingo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/scalingo/#connect).

### How do I connect Scalingo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Scalingo by UsefulAPI** and the URL `https://scalingo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Scalingo API token**. Then install **Scalingo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Scalingo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Scalingo API token**. See [Before you connect](https://usefulapi.io/scalingo/#setup) for where to find it.

### Do I put my Scalingo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Scalingo API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Scalingo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Scalingo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Scalingo.

### Can the AI change my Scalingo data?

Yes, if you approve it. 4 of the 21 Scalingo tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`scalingo_usage_status` is free). They do not change the limits of the Scalingo API, which still apply. Each subscription covers this Scalingo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `scalingo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `scalingo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `scalingo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Scalingo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `scalingo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Scalingo MCP server page](https://usefulapi.io/scalingo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
