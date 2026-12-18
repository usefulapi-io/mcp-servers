# Railway MCP server

> Read projects, deployments and logs, and redeploy services in Railway. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Railway).

- Server URL: https://railway.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/railway/

## Connect Railway to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Railway by UsefulAPI, URL https://railway.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Railway%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frailway.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http railway https://railway.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install railway@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Railway by UsefulAPI' https://railway.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add railway --url https://railway.usefulapi.io/mcp`, then `codex mcp login railway`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Railway by UsefulAPI, URL https://railway.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Railway by UsefulAPI, URL https://railway.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://railway.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Railway account token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Railway under **Account Settings → Tokens**, and pick **No workspace** so the token covers your whole account. The token is used only to call the Railway API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which Railway deployments failed in the last day, and why?
- Show the build logs of the latest failed deployment of our API service.
- List our Railway projects and their production environments.
- Restart the deployment that is crash-looping on our worker service.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Railway server only.

## Tools (22)

### Read only (16)

- `railway_get_me`: Get the signed-in account. Return the Railway account that owns the token: id, name, username and email. Railway API: query me.
- `railway_list_workspaces`: List workspaces. List the workspaces the account is a member of (id and name). Use the id as workspace\_id in other tools.
- `railway_get_workspace`: Get a workspace. Return one workspace: id, name, created and updated times. Railway API: query workspace(workspaceId).
- `railway_list_projects`: List projects. List projects the token can see, optionally in one workspace. Returns id, name, description and your role. Use a project id with the other tools.
- `railway_get_project`: Get a project. Return one project with its environments and services (ids and names). Railway API: query project(id).
- `railway_list_environments`: List environments. List the environments of a project (for example production, staging). Railway API: query environments(projectId).
- `railway_get_service`: Get a service. Return one service (an app or database in a project): id, name, kind and project id. Railway API: query service(id).
- `railway_get_service_instance`: Get a service in an environment. Return how a service runs in one environment: builder, build command, Dockerfile path, health check path, cron schedule. Railway API: query serviceInstance(environmentId, serviceId).
- `railway_list_deployments`: List deployments. List deployments of a project, optionally narrowed to one environment and service. Returns id, status, times and URLs. Railway API: query deployments(input).
- `railway_get_deployment`: Get a deployment. Return one deployment: status (for example SUCCESS, FAILED, CRASHED, BUILDING), times, URLs and whether it can be redeployed or rolled back. Railway API: query deployment(id).
- `railway_get_deployment_logs`: Get deployment logs. Return runtime log lines of one deployment (timestamp, severity, message). Railway API: query deploymentLogs.
- `railway_get_build_logs`: Get build logs. Return build log lines of one deployment: use it to find why a build failed. Railway API: query buildLogs.
- `railway_get_environment_logs`: Get environment logs. Return the latest log lines across all services of one environment. Railway API: query environmentLogs.
- `railway_get_http_logs`: Get HTTP request logs. Return recent HTTP requests served by one deployment (method, path, status, duration, edge region). Railway API: query httpLogs.
- `railway_list_domains`: List domains of a service. List the Railway-generated and custom domains of one service in one environment. Railway API: query domains.
- `railway_list_variable_names`: List variable names. List the names of the variables set for an environment (or one service in it). Values are never returned, only names. Railway API: query variables.

### Changes data (2)

- `railway_redeploy_service`: Redeploy a service. Start a new deployment of one service in one environment, from its latest source. This causes a new build and a short restart. Railway API: mutation serviceInstanceRedeploy.
- `railway_restart_deployment`: Restart a deployment. Restart the running container of one deployment without a new build. Railway API: mutation deploymentRestart.

### Your UsefulAPI plan (4)

- `railway_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `railway_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Railway tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `railway_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Railway (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `railway_cancel_subscription`: Cancel the paid plan. Cancel every paid Railway subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run railway\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Railway in Claude or ChatGPT?

Find failed deployments and read the build logs. Read runtime and HTTP logs of a deployment. Review projects, environments and domains. Check variable names without values. Redeploy a service or restart a deployment. See [what you can do](https://usefulapi.io/railway/#uses) for the details.

### Is this an official Railway product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Railway. The server calls the Railway API with your own Railway access, so it sees only the data that your account can see.

### How do I connect Railway to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Railway by UsefulAPI** and the URL `https://railway.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Railway account token**. Then turn on **Railway by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http railway https://railway.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/railway/#connect).

### How do I connect Railway to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Railway by UsefulAPI** and the URL `https://railway.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Railway account token**. Then install **Railway by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Railway MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Railway account token**. See [Before you connect](https://usefulapi.io/railway/#setup) for where to find it.

### Do I put my Railway key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Railway account token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Railway credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Railway API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Railway.

### Can the AI change my Railway data?

Yes, if you approve it. 2 of the 18 Railway tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`railway_usage_status` is free). They do not change the limits of the Railway API, which still apply. Each subscription covers this Railway server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `railway_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `railway_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `railway_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Railway tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `railway_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Railway MCP server page](https://usefulapi.io/railway/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
