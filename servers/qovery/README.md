# Qovery MCP server

> Read environments, services and deployments; deploy or stop environments; restart apps in Qovery. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Qovery).

- Server URL: https://qovery.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/qovery/

## Connect Qovery to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Qovery by UsefulAPI, URL https://qovery.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Qovery%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fqovery.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http qovery https://qovery.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install qovery@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Qovery by UsefulAPI' https://qovery.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add qovery --url https://qovery.usefulapi.io/mcp`, then `codex mcp login qovery`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Qovery by UsefulAPI, URL https://qovery.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Qovery by UsefulAPI, URL https://qovery.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://qovery.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qovery API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Qovery Console → **Settings → API Tokens**. Your token is used only to call the Qovery API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which environments in our production project are not running right now?
- Show the last five deployments of the api environment and whether they failed.
- Is the database service in staging healthy, and what does its status say?
- Redeploy the web application in the staging environment with its current commit.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Qovery server only.

## Tools (24)

### Read only (15)

- `qovery_list_organizations`: List organizations. List the Qovery organizations this API token can access, with their ids. Start here to find an organization id.
- `qovery_list_projects`: List projects. List the projects of one organization. Each project holds environments.
- `qovery_get_project`: Get a project. Get one project by id, including its name and description.
- `qovery_list_environments`: List environments. List the environments (for example production or staging) of one project.
- `qovery_get_environment`: Get an environment. Get one environment by id, including its name, cluster and mode.
- `qovery_get_environment_status`: Get environment status. Get the state and last deployment result of one environment (running, stopped, deploying, failed and so on).
- `qovery_list_services`: List services. List every service (applications, containers, databases and jobs) of one environment in one call.
- `qovery_list_applications`: List applications. List the applications (built from Git or a Dockerfile) of one environment.
- `qovery_list_containers`: List containers. List the containers (from a registry image) of one environment.
- `qovery_list_databases`: List databases. List the managed databases of one environment.
- `qovery_list_jobs`: List jobs. List the jobs (cron or one-off tasks) of one environment.
- `qovery_get_service_status`: Get service status. Get the state, deployment status and status details of one application, container, database or job.
- `qovery_list_deployments`: List environment deployments. List recent deployments of one environment: when they ran, who or what triggered them, and their result.
- `qovery_list_clusters`: List clusters. List the Kubernetes clusters of one organization, where environments run.
- `qovery_get_cluster_status`: Get cluster status. Get the status of one cluster: whether it is deployed, its state and the reason for any problem.

### Changes data (5)

- `qovery_deploy_environment`: Deploy an environment. Start a deployment of all services in one environment, using the latest configuration. Services may restart.
- `qovery_stop_environment`: Stop an environment. Stop all services in one environment. The services go offline until someone deploys them again.
- `qovery_redeploy_application`: Redeploy an application. Redeploy one application with the same Git commit or image it runs now. Use it to rebuild or restart the app with its current source.
- `qovery_restart_application`: Restart an application. Restart the running pods of one application without a new build.
- `qovery_stop_application`: Stop an application. Stop one application. Its public URL goes offline until someone deploys it again.

### Your UsefulAPI plan (4)

- `qovery_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `qovery_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Qovery tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `qovery_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Qovery (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `qovery_cancel_subscription`: Cancel the paid plan. Cancel every paid Qovery subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run qovery\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Qovery in Claude or ChatGPT?

Check whether environments and services are running. Review recent deployments and their results. Check the health of a Kubernetes cluster. Redeploy an application with its current commit. Stop an environment or restart an application. See [what you can do](https://usefulapi.io/qovery/#uses) for the details.

### Is this an official Qovery product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Qovery. The server calls the Qovery API with your own Qovery access, so it sees only the data that your account can see.

### How do I connect Qovery to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Qovery by UsefulAPI** and the URL `https://qovery.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Qovery API token**. Then turn on **Qovery by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http qovery https://qovery.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/qovery/#connect).

### How do I connect Qovery to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Qovery by UsefulAPI** and the URL `https://qovery.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Qovery API token**. Then install **Qovery by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Qovery MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Qovery API token**. See [Before you connect](https://usefulapi.io/qovery/#setup) for where to find it.

### Do I put my Qovery key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qovery API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Qovery credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Qovery API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Qovery.

### Can the AI change my Qovery data?

Yes, if you approve it. 5 of the 20 Qovery tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`qovery_usage_status` is free). They do not change the limits of the Qovery API, which still apply. Each subscription covers this Qovery server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `qovery_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `qovery_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `qovery_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Qovery tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `qovery_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Qovery MCP server page](https://usefulapi.io/qovery/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
