# DeployHQ MCP server

> Read projects, servers, deployments, logs and undeployed commits in DeployHQ. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DeployHQ).

- Server URL: https://deployhq.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/deployhq/

## Connect DeployHQ to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DeployHQ by UsefulAPI, URL https://deployhq.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DeployHQ%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdeployhq.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http deployhq https://deployhq.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install deployhq@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DeployHQ by UsefulAPI' https://deployhq.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add deployhq --url https://deployhq.usefulapi.io/mcp`, then `codex mcp login deployhq`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DeployHQ by UsefulAPI, URL https://deployhq.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DeployHQ by UsefulAPI, URL https://deployhq.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://deployhq.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DeployHQ account**, **DeployHQ login email** and **DeployHQ API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The account is the first part of your DeployHQ address (`https://**yourcompany**.deployhq.com`). Create the key in DeployHQ → **Settings → Developers**. We recommend a **read-only** key: it can read everything this server offers and cannot start, retry or roll back deployments. The key acts with your user's rights. Your key is used only to call the DeployHQ API on your behalf; it is never shown to anyone.

## Example requests

- Which of our projects deployed in the last 24 hours, and did they succeed?
- Show the log of the last failed deployment of the acme-web project.
- What commits are waiting to be deployed to production?
- Which servers of the shop project have a connection error right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this DeployHQ server only.

## Tools (15)

### Read only (11)

- `deployhq_get_account`: Get account. Get the settings of the DeployHQ account this API key belongs to: plan, status and project usage.
- `deployhq_get_profile`: Get profile. Get the profile of the user that owns the API key (name, email, account).
- `deployhq_list_zones`: List deployment zones. List all available deployment zones. Maintenance zones show only for admin users.
- `deployhq_list_projects`: List projects. List all projects in the account with their permalink, repository, zone and last deployment time. Start here to find a project permalink for the other tools.
- `deployhq_get_project`: Get project. Get one project: its repository, zone, folder, public key and last deployment time.
- `deployhq_list_servers`: List servers. List the deployment servers of a project: hostname, protocol, branch, environment, last revision and connection status.
- `deployhq_get_server`: Get server. Get one deployment server of a project, including its last revision and connection error (if any).
- `deployhq_list_deployments`: List deployments. List recent deployments of a project with status, branch, revisions and deployer. Set currently\_running to see only running deployments.
- `deployhq_get_deployment`: Get deployment. Get one deployment: status, timestamps, revisions, servers and the list of steps (use a step id with deployhq\_get\_deployment\_log).
- `deployhq_get_deployment_log`: Get deployment step log. Get the log lines of one step of a deployment. Use the deployment id and a step id from deployhq\_get\_deployment.
- `deployhq_list_undeployed_changes`: List undeployed commits. List the commits between the last completed deployment on the default branch and HEAD. The list is capped at 100; truncated is true when it is cut.

### Your UsefulAPI plan (4)

- `deployhq_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `deployhq_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DeployHQ tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `deployhq_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DeployHQ (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `deployhq_cancel_subscription`: Cancel the paid plan. Cancel every paid DeployHQ subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run deployhq\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DeployHQ in Claude or ChatGPT?

See which projects deployed recently. Read the step log of a failed deployment. Check servers for connection errors. List commits waiting for the next deployment. Check the account and the deployment zones. See [what you can do](https://usefulapi.io/deployhq/#uses) for the details.

### Is this an official DeployHQ product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DeployHQ. The server calls the DeployHQ API with your own DeployHQ access, so it sees only the data that your account can see.

### How do I connect DeployHQ to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DeployHQ by UsefulAPI** and the URL `https://deployhq.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DeployHQ account**, **DeployHQ login email** and **DeployHQ API key**. Then turn on **DeployHQ by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http deployhq https://deployhq.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/deployhq/#connect).

### How do I connect DeployHQ to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DeployHQ by UsefulAPI** and the URL `https://deployhq.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DeployHQ account**, **DeployHQ login email** and **DeployHQ API key**. Then install **DeployHQ by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DeployHQ MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DeployHQ account**, **DeployHQ login email** and **DeployHQ API key**. See [Before you connect](https://usefulapi.io/deployhq/#setup) for where to find them.

### Do I put my DeployHQ key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DeployHQ account**, **DeployHQ login email** and **DeployHQ API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DeployHQ credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DeployHQ API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DeployHQ.

### Can the AI change my DeployHQ data?

All 11 DeployHQ tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`deployhq_usage_status` is free). They do not change the limits of the DeployHQ API, which still apply. Each subscription covers this DeployHQ server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `deployhq_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `deployhq_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `deployhq_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DeployHQ tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `deployhq_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DeployHQ MCP server page](https://usefulapi.io/deployhq/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
