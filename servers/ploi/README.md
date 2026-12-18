# Ploi MCP server

> Read servers, sites, logs, deployments and certificates; start site deployments in Ploi. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ploi).

- Server URL: https://ploi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ploi/

## Connect Ploi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ploi by UsefulAPI, URL https://ploi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ploi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fploi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ploi https://ploi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ploi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ploi by UsefulAPI' https://ploi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ploi --url https://ploi.usefulapi.io/mcp`, then `codex mcp login ploi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ploi by UsefulAPI, URL https://ploi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ploi by UsefulAPI, URL https://ploi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ploi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ploi API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Ploi → **Profile → API tokens**. Your account needs a paid Ploi plan. Pick the scopes you need (read scopes for servers, sites and logs; the deploy scope only if you want deploys): scopes cannot be changed after the token is created. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our servers are running low on disk space?
- List the sites on server 12 and show when each was last deployed.
- Deploy the staging site on server 12 and tell me the deployment id.
- Show the latest log entries for the checkout site and what changed on the server today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ploi server only.

## Tools (19)

### Read only (14)

- `ploi_get_user`: Get account. Get the authenticated Ploi account: name, email, plan, plan expiry and billing details. Good first call to confirm which account the token belongs to.
- `ploi_list_servers`: List servers. List the servers in the account with PHP versions, IP address, site count and status. Use it to find server ids for the other tools.
- `ploi_get_server`: Get a server. Get one server by id: IP address, PHP and MySQL versions, site count, monitoring flag and status.
- `ploi_list_server_logs`: List server activity logs. List the activity log entries of one server (paginated, newest first). Use it to see recent changes made on the server.
- `ploi_get_server_monitoring`: Get server monitoring data. Get the latest monitoring statistics for one server (CPU, memory, disk). Monitoring must be installed on the server first.
- `ploi_list_sites`: List sites on a server. List the sites on one server with domain, project type, PHP version, status, last deploy time and disk usage.
- `ploi_get_site`: Get a site. Get one site by server and site id: domain, web directory, project root, PHP version, deploy settings and status.
- `ploi_list_site_logs`: List site logs. List the latest log entries of one site (paginated). Use a log name from this list with ploi\_get\_site\_log.
- `ploi_get_site_log`: Get a site log entry. Get one site log entry with its full content, by log name from ploi\_list\_site\_logs.
- `ploi_list_deployments`: List deployments. List the deployment history of one site, newest first (finished and scheduled deployments). The site needs a repository.
- `ploi_list_certificates`: List SSL certificates. List the SSL certificates of one site (type, domain and status).
- `ploi_list_databases`: List databases on a server. List the databases on one server with their type and name.
- `ploi_list_crontabs`: List cron jobs on a server. List the cron jobs on one server. Needs a token with the cron job read scope.
- `ploi_list_daemons`: List daemons on a server. List the background processes (daemons) on one server.

### Changes data (1)

- `ploi_deploy_site`: Deploy a site. Start a deployment of one site now. It runs the site's configured deploy script on the live server and returns a deployment\_id at once; follow it with ploi\_list\_deployments. Not safe to repeat: each call starts a new deploy.

### Your UsefulAPI plan (4)

- `ploi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ploi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ploi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ploi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ploi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ploi_cancel_subscription`: Cancel the paid plan. Cancel every paid Ploi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ploi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ploi in Claude or ChatGPT?

Find servers low on disk space. Review sites and deployments on a server. Read logs when a site misbehaves. Check certificates, databases and daemons. Start a site deployment. See [what you can do](https://usefulapi.io/ploi/#uses) for the details.

### Is this an official Ploi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ploi. The server calls the Ploi API with your own Ploi access, so it sees only the data that your account can see.

### How do I connect Ploi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ploi by UsefulAPI** and the URL `https://ploi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ploi API token**. Then turn on **Ploi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ploi https://ploi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ploi/#connect).

### How do I connect Ploi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ploi by UsefulAPI** and the URL `https://ploi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ploi API token**. Then install **Ploi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ploi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ploi API token**. See [Before you connect](https://usefulapi.io/ploi/#setup) for where to find it.

### Do I put my Ploi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ploi API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ploi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ploi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ploi.

### Can the AI change my Ploi data?

Yes, if you approve it. 1 of the 15 Ploi tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ploi_usage_status` is free). They do not change the limits of the Ploi API, which still apply. Each subscription covers this Ploi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ploi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ploi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ploi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ploi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ploi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ploi MCP server page](https://usefulapi.io/ploi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
