# Baseten MCP server

> Read models, deployments, logs, metrics and training jobs in Baseten. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Baseten).

- Server URL: https://baseten.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/baseten/

## Connect Baseten to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Baseten by UsefulAPI, URL https://baseten.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Baseten%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbaseten.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http baseten https://baseten.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install baseten@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Baseten by UsefulAPI' https://baseten.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add baseten --url https://baseten.usefulapi.io/mcp`, then `codex mcp login baseten`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Baseten by UsefulAPI, URL https://baseten.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Baseten by UsefulAPI, URL https://baseten.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://baseten.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Baseten API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in your Baseten workspace under **API keys**. The key is used only to call the Baseten management API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our model deployments are unhealthy right now?
- Show the last 50 error log lines from the production deployment of our reranker model.
- How many replicas does each environment of our chat model run, and what instance type do they use?
- List the training jobs in our fine-tuning project and their latest status.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Baseten server only.

## Tools (23)

### Read only (19)

- `baseten_list_teams`: List teams. List the teams in the Baseten workspace with ids, names and the default flag. Good first call: team ids scope the team-level tools.
- `baseten_get_team`: Get team. Get one team by id: name, default flag and creation time.
- `baseten_list_regions`: List regions. List the cloud regions available to the organization, where deployments can run.
- `baseten_list_instance_types`: List instance types. List the instance types that deployments can use, as the Baseten API reports them.
- `baseten_list_instance_type_prices`: List instance type prices. List the prices of each instance type, as the Baseten API reports them. Read only: no charge is made here.
- `baseten_list_models`: List models. List models in the workspace, or in one team when team\_id is set, with their production and development deployment ids.
- `baseten_get_model`: Get model. Get one model: name, team, instance type, deployment count and the production and development deployment ids.
- `baseten_list_model_deployments`: List model deployments. List the deployments of one model, with status, region, environment, instance type and active replica count.
- `baseten_get_model_deployment`: Get model deployment. Get one deployment: status, failure reason, autoscaling and backpressure settings, labels and region. Pass `production` or `development` as deployment\_id for those.
- `baseten_get_deployment_logs`: Get deployment logs. Read log lines of one deployment, filtered by time, level, replica, request id or text. At most 1000 lines per call (default 500).
- `baseten_get_deployment_metrics`: Get deployment metrics. Read metrics of one deployment: CURRENT values, a SUMMARY, or a time SERIES between two times.
- `baseten_list_deployment_replicas`: List deployment replicas. List the replicas of one deployment with their status (starting, active, unhealthy, terminated).
- `baseten_list_model_environments`: List model environments. List the environments of one model, with the deployment promoted to each.
- `baseten_get_model_environment`: Get model environment. Get one environment of a model: its current and candidate deployments, any promotion in progress, and autoscaling settings.
- `baseten_list_training_projects`: List training projects. List training projects in the workspace.
- `baseten_list_training_jobs`: List training jobs. List the training jobs of one training project.
- `baseten_get_training_job`: Get training job. Get one training job with its training project.
- `baseten_list_secrets`: List secrets. List the workspace secrets, metadata only (no plain text values).
- `baseten_list_audit_logs`: List audit logs. List workspace audit events, filtered by time, text or source (UI, API, MCP, SYSTEM, OTHER).

### Your UsefulAPI plan (4)

- `baseten_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `baseten_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Baseten tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `baseten_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Baseten (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `baseten_cancel_subscription`: Cancel the paid plan. Cancel every paid Baseten subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run baseten\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Baseten in Claude or ChatGPT?

Find unhealthy model deployments. Read recent errors in deployment logs. Check the replicas and metrics of a deployment. Compare environments and instance types. Review the training jobs of a project. Review workspace audit events. See [what you can do](https://usefulapi.io/baseten/#uses) for the details.

### Is this an official Baseten product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Baseten. The server calls the Baseten API with your own Baseten access, so it sees only the data that your account can see.

### How do I connect Baseten to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Baseten by UsefulAPI** and the URL `https://baseten.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Baseten API key**. Then turn on **Baseten by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http baseten https://baseten.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/baseten/#connect).

### How do I connect Baseten to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Baseten by UsefulAPI** and the URL `https://baseten.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Baseten API key**. Then install **Baseten by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Baseten MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Baseten API key**. See [Before you connect](https://usefulapi.io/baseten/#setup) for where to find it.

### Do I put my Baseten key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Baseten API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Baseten credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Baseten API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Baseten.

### Can the AI change my Baseten data?

All 19 Baseten tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`baseten_usage_status` is free). They do not change the limits of the Baseten API, which still apply. Each subscription covers this Baseten server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `baseten_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `baseten_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `baseten_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Baseten tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `baseten_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Baseten MCP server page](https://usefulapi.io/baseten/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
