# RunCloud MCP server

> Read RunCloud servers, web apps, databases and logs; deploy, restart services, renew SSL. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RunCloud).

- Server URL: https://runcloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/runcloud/

## Connect RunCloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RunCloud by UsefulAPI, URL https://runcloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RunCloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fruncloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http runcloud https://runcloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install runcloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RunCloud by UsefulAPI' https://runcloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add runcloud --url https://runcloud.usefulapi.io/mcp`, then `codex mcp login runcloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RunCloud by UsefulAPI, URL https://runcloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RunCloud by UsefulAPI, URL https://runcloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://runcloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RunCloud API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in RunCloud under **Workspace → Settings → API Management** (the API is available on the Business and Enterprise plans). Leave the key's **IP restriction empty**: requests come from Cloudflare addresses, so a key limited to your own IP would be refused. The key has the access of your workspace; revoke it there at any time. Your key is used only to call the RunCloud API on your behalf; it is never shown to anyone.

## Example requests

- Which of my servers are online and how much memory is free?
- Which websites are hosted on my main server?
- When does the SSL certificate for my main website expire?
- Which backups ran recently and did they succeed?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this RunCloud server only.

## Tools (40)

### Read only (29)

- `runcloud_ping`: Check API connection. Check that the API key works: RunCloud answers with a message ('pong').
- `runcloud_list_servers`: List servers. List the servers connected to the workspace: id, name, provider, IP address, OS, stack, online/connected state, agent and PHP CLI version, auto-update settings and tags.
- `runcloud_get_server`: Get server. One server by id: provider, IP, OS and version, stack, online state, agent version, update settings, tags.
- `runcloud_get_server_stats`: Get server counts. How many web applications, databases, cron jobs and supervisor jobs a server has, and its country.
- `runcloud_get_server_hardware`: Get server hardware info. Kernel version, CPU model and cores, memory and disk totals/free, load average and uptime of a server.
- `runcloud_get_server_health`: Get latest server health. The latest health sample of a server: total/available/used memory and disk space (MB) and load average.
- `runcloud_list_server_logs`: List server activity logs. The server's activity log (what was changed in RunCloud and when), newest first.
- `runcloud_list_services`: List server services. The services on a server (nginx, php-fpm, mariadb, redis, supervisor...) with real name, running state, CPU, memory and version. The realName is what runcloud\_control\_service needs.
- `runcloud_list_system_users`: List system users. The system (Linux) users on a server: id, username, whether deletable. Deployment keys and passwords are never returned.
- `runcloud_list_webapps`: List web applications. List the web applications on a server: id, name, root/public path, PHP version, stack, type (wordpress, custom...), default flag, alias. Deployment webhook keys are not returned.
- `runcloud_get_webapp`: Get web application. One web application by id (path, PHP version, stack, type, default flag).
- `runcloud_get_webapp_settings`: Get web application settings. PHP and FPM/Nginx settings of a web application (disabled functions, timezone, memory and upload limits, process manager...).
- `runcloud_list_webapp_logs`: List web application activity logs. The activity log of a web application (settings changes, PHP version changes, deployments), newest first.
- `runcloud_list_domains`: List domain names. The domain names of a web application: id, name, type (primary/alias), www, redirection, wildcard, DNS integration, status.
- `runcloud_get_domain_dns`: Get domain DNS setup instructions. The DNS records (A, CNAME...) a domain name needs to point at the server.
- `runcloud_get_webapp_ssl`: Get web application SSL. The web application's SSL certificate (basic / web-app-level SSL): provider, validity, HTTPS settings. Private keys are never returned.
- `runcloud_get_ssl_method`: Check SSL method and AutoSSL status. Whether the web application uses basic (one certificate for the app) or advanced (one per domain) SSL, and its AutoSSL status. Advanced SSL is a Business/Enterprise feature.
- `runcloud_get_git_deployment`: Get Git deployment. The Git deployment configured on a web application: provider, branch, repository URL, auto-deploy flag, deployment script and whether it is an atomic deployment. The deployment webhook keys are not returned. The id of the result is the git\_id for runcloud\_deploy\_git.
- `runcloud_list_databases`: List databases. The databases on a server: id, name, collation. No credentials.
- `runcloud_list_database_users`: List database users. The database users on a server (id, username). Passwords are never returned.
- `runcloud_list_cronjobs`: List cron jobs. The cron jobs of a server: id, label, user, schedule, command, enabled flag. The id is what runcloud\_run\_cronjob needs.
- `runcloud_list_supervisors`: List supervisor jobs. The supervisor (background worker) jobs of a server: id, label, user, process count, auto start/restart, directory, command.
- `runcloud_get_supervisor_status`: Get supervisor job status. The live status (RUNNING, FATAL, BACKOFF...), pid and uptime of every supervisor process, by job label.
- `runcloud_list_firewall_rules`: List firewall rules. The firewall rules of a server: type (global/rich), port, protocol, IP address, action.
- `runcloud_list_blocked_ips`: List Fail2Ban blocked IPs. The IP addresses Fail2Ban currently blocks on a server.
- `runcloud_list_backups`: List backups. The backup instances of the workspace: label, what they cover (web app / database), storage, type, frequency, size, status. Filter by server, storage, status or name.
- `runcloud_list_backup_snapshots`: List backup snapshots. The snapshots of one backup instance: run date, status, type and size.
- `runcloud_list_atomic_projects`: List atomic deployment projects. The atomic Git deployment projects of the workspace: name, provider, repository, branch, auto-deploy, success/failure counts and the latest deployment. Webhook keys are not returned.
- `runcloud_list_atomic_deployments`: List atomic deployments. The deployments of an atomic project: commit hash, branch, message, committer, release name, status (DEPLOYING, COMPLETED, FAILED), start and end time.

### Changes data (7)

- `runcloud_control_service`: Start, restart or reload a service. WRITE: run systemctl start, restart or reload on one service of a server (for example nginx-rc or php81rc-fpm). A restart briefly interrupts that service and the sites behind it. 'stop' is deliberately not offered. Get the realName from runcloud\_list\_services.
- `runcloud_deploy_git`: Force a Git deployment. WRITE: force a Git deployment of a web application now: RunCloud pulls the configured branch and runs the deployment script, which changes the live site's files. Get git\_id from runcloud\_get\_git\_deployment (its id).
- `runcloud_force_deploy_atomic`: Force an atomic deployment. WRITE: start an atomic deployment of a project now (builds a new release and switches the live symlink when it succeeds).
- `runcloud_run_cronjob`: Run a cron job now. WRITE: force-run one cron job of a server once, right now, outside its schedule. The job's command runs on the server with its configured user. Get the id from runcloud\_list\_cronjobs.
- `runcloud_reload_supervisor`: Reload a supervisor job. WRITE: reload one supervisor job so its worker processes restart (running processes are interrupted). Get the id from runcloud\_list\_supervisors.
- `runcloud_renew_ssl`: Renew a Let's Encrypt certificate. WRITE: redeploy (renew) the Let's Encrypt certificate of a web application, which re-issues it and reloads the web server. Let's Encrypt certificates only. For basic SSL pass the ssl\_id from runcloud\_get\_webapp\_ssl; for advanced (per-domain) SSL, which requires advanced SSL mode (check runcloud\_get\_ssl\_method), also pass domain\_id.
- `runcloud_install_letsencrypt_ssl`: Issue a Let's Encrypt certificate. WRITE: issue and install a free Let's Encrypt certificate for a web application (basic SSL) or for one domain of it (advanced SSL, pass domain\_id; this requires advanced SSL mode, see runcloud\_get\_ssl\_method). The web server is reloaded; the domain's DNS must already point at the server. Custom certificates are not supported here.

### Your UsefulAPI plan (4)

- `runcloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `runcloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RunCloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `runcloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RunCloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `runcloud_cancel_subscription`: Cancel the paid plan. Cancel every paid RunCloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run runcloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RunCloud in Claude or ChatGPT?

Check server health, memory and disk space. List the web apps and domains on a server. Check an SSL certificate, then renew or issue it. Check that backups ran and succeeded. Start, restart or reload a server service. Deploy the latest code of a web app. See [what you can do](https://usefulapi.io/runcloud/#uses) for the details.

### Is this an official RunCloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RunCloud. The server calls the RunCloud API with your own RunCloud access, so it sees only the data that your account can see.

### How do I connect RunCloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RunCloud by UsefulAPI** and the URL `https://runcloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **RunCloud API key**. Then turn on **RunCloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http runcloud https://runcloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/runcloud/#connect).

### How do I connect RunCloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RunCloud by UsefulAPI** and the URL `https://runcloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **RunCloud API key**. Then install **RunCloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RunCloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **RunCloud API key**. See [Before you connect](https://usefulapi.io/runcloud/#setup) for where to find it.

### Do I put my RunCloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RunCloud API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my RunCloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the RunCloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in RunCloud.

### Can the AI change my RunCloud data?

Yes, if you approve it. 7 of the 36 RunCloud tools can create or change data. The other 29 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`runcloud_usage_status` is free). They do not change the limits of the RunCloud API, which still apply. Each subscription covers this RunCloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `runcloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `runcloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `runcloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RunCloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `runcloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RunCloud MCP server page](https://usefulapi.io/runcloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
