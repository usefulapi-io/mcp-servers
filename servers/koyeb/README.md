# Koyeb MCP server

> Read apps, services, logs and metrics; pause, resume and redeploy services in Koyeb. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Koyeb).

- Server URL: https://koyeb.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/koyeb/

## Connect Koyeb to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Koyeb by UsefulAPI, URL https://koyeb.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Koyeb%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkoyeb.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http koyeb https://koyeb.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install koyeb@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Koyeb by UsefulAPI' https://koyeb.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add koyeb --url https://koyeb.usefulapi.io/mcp`, then `codex mcp login koyeb`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Koyeb by UsefulAPI, URL https://koyeb.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Koyeb by UsefulAPI, URL https://koyeb.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://koyeb.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Koyeb API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Koyeb → **Settings → API**. Your key is used only to call the Koyeb API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our Koyeb services are not running right now?
- Show me the last 100 error lines from the production API service.
- Redeploy the web service from commit abc1234 and tell me when it is live.
- How much CPU and memory did the worker service use over the last 24 hours?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Koyeb server only.

## Tools (30)

### Read only (20)

- `koyeb_get_account`: Get current user. Return the Koyeb user that owns the API key. Cheapest check that the key works.
- `koyeb_list_regions`: List regions. List the Koyeb regions a service can run in.
- `koyeb_list_instance_types`: List instance types. List the instance types (CPU, memory, GPU, pricing) a service can use.
- `koyeb_get_usage`: Get organization usage. Return the organization's usage totals for a time window.
- `koyeb_list_activities`: List activities. List recent account activity (deploys, pauses, scaling and other events).
- `koyeb_list_apps`: List apps. List the apps in the organization, with their domains. Good first call.
- `koyeb_get_app`: Get app. Return one app by id.
- `koyeb_list_services`: List services. List services (web, worker, sandbox, database and others) with status, region and definition. Filter by app.
- `koyeb_get_service`: Get service. Return one service by id, including its definition and current status.
- `koyeb_get_service_scaling`: Get service scaling. Return the scaling settings of a service (instance count or autoscaling rules).
- `koyeb_list_deployments`: List deployments. List deployments (builds and rollouts) for an app or a service, newest first with status.
- `koyeb_get_deployment`: Get deployment. Return one deployment by id, with its status and definition.
- `koyeb_list_instances`: List instances. List running instances (replicas) with status, region and start time.
- `koyeb_get_instance`: Get instance. Return one instance by id.
- `koyeb_query_logs`: Query logs. Read stored logs for an app, service, deployment or instance, filtered by time, stream, text or regex. Use it to find errors.
- `koyeb_get_metrics`: Get metrics. Return one metric time series (CPU, memory, HTTP response time and throughput, public data transfer) for a service or an instance.
- `koyeb_list_domains`: List domains. List custom and Koyeb-provided domains, with their status and the app they point to.
- `koyeb_get_domain`: Get domain. Return one domain by id, including its verification status.
- `koyeb_list_volumes`: List volumes. List persistent volumes, with their region and the service they attach to.
- `koyeb_get_volume`: Get volume. Return one persistent volume by id.

### Changes data (6)

- `koyeb_pause_app`: Pause app. PAUSE an app: stops all its services and their instances, so its public URLs stop serving traffic.
- `koyeb_resume_app`: Resume app. RESUME a paused app so its services start again.
- `koyeb_pause_service`: Pause service. PAUSE a service: stops its instances, so its public URL stops serving traffic.
- `koyeb_resume_service`: Resume service. RESUME a paused service and start its instances again. skip\_build reuses the last image; use\_cache reuses build cache.
- `koyeb_redeploy_service`: Redeploy service. REDEPLOY a service: starts a new deployment, optionally from a git commit (sha) or to a deployment group. Replaces running instances when it succeeds.
- `koyeb_cancel_deployment`: Cancel deployment. CANCEL a deployment that is still building or rolling out.

### Your UsefulAPI plan (4)

- `koyeb_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `koyeb_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Koyeb tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `koyeb_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Koyeb (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `koyeb_cancel_subscription`: Cancel the paid plan. Cancel every paid Koyeb subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run koyeb\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Koyeb in Claude or ChatGPT?

Find failing services and their errors. Check CPU, memory and traffic of a service. Redeploy a service from a commit. Pause and resume an app or a service. Review domains and persistent volumes. See [what you can do](https://usefulapi.io/koyeb/#uses) for the details.

### Is this an official Koyeb product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Koyeb. The server calls the Koyeb API with your own Koyeb access, so it sees only the data that your account can see.

### How do I connect Koyeb to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Koyeb by UsefulAPI** and the URL `https://koyeb.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Koyeb API key**. Then turn on **Koyeb by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http koyeb https://koyeb.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/koyeb/#connect).

### How do I connect Koyeb to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Koyeb by UsefulAPI** and the URL `https://koyeb.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Koyeb API key**. Then install **Koyeb by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Koyeb MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Koyeb API key**. See [Before you connect](https://usefulapi.io/koyeb/#setup) for where to find it.

### Do I put my Koyeb key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Koyeb API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Koyeb credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Koyeb API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Koyeb.

### Can the AI change my Koyeb data?

Yes, if you approve it. 6 of the 26 Koyeb tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`koyeb_usage_status` is free). They do not change the limits of the Koyeb API, which still apply. Each subscription covers this Koyeb server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `koyeb_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `koyeb_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `koyeb_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Koyeb tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `koyeb_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Koyeb MCP server page](https://usefulapi.io/koyeb/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
