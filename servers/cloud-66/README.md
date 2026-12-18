# Cloud 66 MCP server

> Read stacks, servers, deployments and backups; redeploy stacks and cancel deployments in Cloud 66. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cloud 66).

- Server URL: https://cloud-66.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cloud-66/

## Connect Cloud 66 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cloud 66 by UsefulAPI, URL https://cloud-66.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cloud%2066%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcloud-66.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cloud-66 https://cloud-66.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cloud-66@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cloud 66 by UsefulAPI' https://cloud-66.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cloud-66 --url https://cloud-66.usefulapi.io/mcp`, then `codex mcp login cloud-66`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cloud 66 by UsefulAPI, URL https://cloud-66.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cloud 66 by UsefulAPI, URL https://cloud-66.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cloud-66.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cloud 66 API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Cloud 66 → **Your Account → Apps**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our stacks are unhealthy right now?
- Show the last five deployments of the checkout stack and their status.
- List the servers and processes of the production stack.
- Redeploy the main branch of the staging stack.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cloud 66 server only.

## Tools (23)

### Read only (17)

- `cloud66_list_stacks`: List stacks. List the stacks (apps) the user can access: name, environment, cloud, status, health, git branch. Good first call. Cloud 66 API: GET /stacks.
- `cloud66_get_stack`: Get a stack. Get one stack by uid: status, health, maintenance mode, load balancer, git repo and branch, cloud. Cloud 66 API: GET /stacks/{id}.
- `cloud66_list_stack_actions`: List stack actions. List the actions run on a stack (for example clear\_caches or a deployment step), with their status. Cloud 66 API: GET /stacks/{id}/actions.
- `cloud66_get_stack_action`: Get a stack action. Get one stack action by id, including its status and result. Cloud 66 API: GET /stacks/{stack\_id}/actions/{id}.
- `cloud66_list_deployments`: List deployments. List the deployments (redeploys) of a stack, newest first, with status and git ref. Cloud 66 API: GET /stacks/{stack\_id}/deployments.
- `cloud66_get_deployment`: Get a deployment. Get one deployment of a stack by id: status, git ref, services, timestamps. Cloud 66 API: GET /stacks/{stack\_id}/deployments/{deployment\_id}.
- `cloud66_list_servers`: List servers. List the servers of a stack with their state, cloud, size and IP details. Cloud 66 API: GET /stacks/{stack\_id}/servers.
- `cloud66_get_server`: Get a server. Get one server of a stack by uid: state, cloud, size, IP details. Cloud 66 API: GET /stacks/{stack\_id}/servers/{server\_id}.
- `cloud66_list_server_groups`: List server groups. List the server groups of a stack (for example web, worker, database). Their ids feed the database tools. Cloud 66 API: GET /stacks/{stack\_id}/server\_groups.
- `cloud66_list_services`: List services. List the services defined for a stack (from its service.yml), with their status. Cloud 66 API: GET /stacks/{stack\_id}/services.
- `cloud66_list_processes`: List processes. List the processes (running services and workers) of a stack, optionally for one server. Cloud 66 API: GET /stacks/{stack\_id}/processes.
- `cloud66_get_process`: Get a process. Get one process of a stack by id: state, command, server. Cloud 66 API: GET /stacks/{stack\_id}/processes/{id}.
- `cloud66_list_containers`: List containers. List the running containers of a stack, optionally for one server. Cloud 66 API: GET /stacks/{stack\_id}/containers.
- `cloud66_list_jobs`: List scheduled jobs. List the scheduled jobs (cron tasks) of a stack with their schedule and last run. Cloud 66 API: GET /stacks/{stack\_id}/jobs.
- `cloud66_list_backups`: List backups. List the database backups of a stack, optionally for one server group or database type. Cloud 66 API: GET /stacks/{id}/backups.
- `cloud66_list_databases`: List databases. List the databases of one server group of a stack. Cloud 66 API: GET /stacks/{stack\_id}/server\_groups/{server\_group\_id}/databases.
- `cloud66_list_database_users`: List database users. List the database users of one server group of a stack (no passwords). Cloud 66 API: GET /stacks/{stack\_id}/server\_groups/{server\_group\_id}/database\_users.

### Changes data (2)

- `cloud66_redeploy_stack`: Redeploy a stack. Start a redeploy of a stack. This changes live code on the stack's servers. Optional git\_ref picks the commit or branch; services limits the deploy. Cloud 66 API: POST /stacks/{stack\_id}/deployments.
- `cloud66_cancel_deployment`: Cancel a deployment. Cancel a deployment of a stack that has not finished. Cloud 66 API: DELETE /stacks/{stack\_id}/deployments/{deployment\_id}.

### Your UsefulAPI plan (4)

- `cloud66_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cloud66_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cloud 66 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cloud66_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cloud 66 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cloud66_cancel_subscription`: Cancel the paid plan. Cancel every paid Cloud 66 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cloud66\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cloud 66 in Claude or ChatGPT?

Find unhealthy stacks and recent deployments. Inspect servers, processes and containers. Check scheduled jobs and database backups. Track stack actions. Redeploy a stack or cancel a deployment. See [what you can do](https://usefulapi.io/cloud-66/#uses) for the details.

### Is this an official Cloud 66 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cloud 66. The server calls the Cloud 66 API with your own Cloud 66 access, so it sees only the data that your account can see.

### How do I connect Cloud 66 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cloud 66 by UsefulAPI** and the URL `https://cloud-66.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cloud 66 API token**. Then turn on **Cloud 66 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cloud-66 https://cloud-66.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cloud-66/#connect).

### How do I connect Cloud 66 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cloud 66 by UsefulAPI** and the URL `https://cloud-66.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cloud 66 API token**. Then install **Cloud 66 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cloud 66 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cloud 66 API token**. See [Before you connect](https://usefulapi.io/cloud-66/#setup) for where to find it.

### Do I put my Cloud 66 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cloud 66 API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cloud 66 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cloud 66 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cloud 66.

### Can the AI change my Cloud 66 data?

Yes, if you approve it. 2 of the 19 Cloud 66 tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cloud66_usage_status` is free). They do not change the limits of the Cloud 66 API, which still apply. Each subscription covers this Cloud 66 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cloud66_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cloud66_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cloud66_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cloud 66 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cloud66_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cloud 66 MCP server page](https://usefulapi.io/cloud-66/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
