# Laravel Forge MCP server

> Manage Laravel Forge servers, sites, and deployments from your AI assistant. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Laravel Forge).

- Server URL: https://laravel-forge.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/laravel-forge/

## Connect Laravel Forge to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Laravel Forge by UsefulAPI, URL https://laravel-forge.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Laravel%20Forge%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flaravel-forge.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http laravel-forge https://laravel-forge.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install laravel-forge@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Laravel Forge by UsefulAPI' https://laravel-forge.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add laravel-forge --url https://laravel-forge.usefulapi.io/mcp`, then `codex mcp login laravel-forge`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Laravel Forge by UsefulAPI, URL https://laravel-forge.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Laravel Forge by UsefulAPI, URL https://laravel-forge.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://laravel-forge.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Laravel Forge API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Laravel Forge → **API dashboard** (forge.laravel.com/user-profile/api). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List my servers with their details and configured monitors.
- Show me the deployment history for my main site.
- What did the last deployment log say, did it succeed?
- Show the scheduled jobs configured on my production server.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Laravel Forge server only.

## Tools (29)

### Read only (18)

- `forge_list_organizations`: List organizations. List organizations you belong to. Call this FIRST to get the organization id used by nearly every other tool.
- `forge_get_current_user`: Get current user. Get the authenticated Forge user.
- `forge_list_servers`: List servers. List servers in an organization. Call forge\_list\_organizations first to get the organization id.
- `forge_get_server`: Get server. Get a single server's details.
- `forge_list_server_events`: List server events. List provisioning/activity events for a server.
- `forge_list_sites`: List sites. List sites hosted on a server.
- `forge_get_site`: Get site. Get a single site's details (org-level lookup — no server id needed).
- `forge_list_deployments`: List deployments. List a site's deployment history.
- `forge_get_deployment`: Get deployment. Get a single deployment's details.
- `forge_get_deployment_log`: Get deployment log. Get a deployment's output/log.
- `forge_get_deployment_status`: Get deployment status. Get the current deployment status for a site.
- `forge_list_databases`: List databases. List database schemas on a server.
- `forge_list_scheduled_jobs`: List scheduled jobs. List cron/scheduled jobs on a server.
- `forge_list_monitors`: List monitors. List server monitors (CPU/disk/etc.).
- `forge_get_site_env`: Get site environment (.env). Get a site's .env file content. ⚠️ Returns SENSITIVE config (secrets, DB credentials, API keys).
- `forge_list_firewall_rules`: List firewall rules. List a server's firewall rules (allow or deny, by IP and port). Use a rule id with forge\_delete\_firewall\_rule.
- `forge_list_domains`: List site domains. List the domains of a site. Use a domain id with forge\_list\_domain\_certificates and forge\_request\_letsencrypt\_certificate.
- `forge_list_domain_certificates`: List domain certificates. List all SSL certificates of a domain (the list is not paginated), with their type, request status and whether each is active.

### Changes data (7)

- `forge_deploy_site`: Deploy site. ⚠️ Triggers a new deployment of the site (runs the deployment script). Returns the created deployment.
- `forge_run_site_command`: Run site command. ⚠️ Runs an arbitrary shell command in the site's directory on the server. Use with care.
- `forge_create_firewall_rule`: Create firewall rule. WRITE: Adds an allow or deny firewall rule to a server. Ask the user before calling. Installed in the background; check it with forge\_list\_firewall\_rules. Refuses a name that exists already (ignoring case).
- `forge_delete_firewall_rule`: Delete firewall rule. WRITE (destructive): Removes a firewall rule from a server. Ask the user before calling. Without confirm: true it only returns the rule for review and deletes nothing.
- `forge_create_site`: Create site. WRITE: Creates a site (app or domain) on a server. Ask the user before calling. Runs in the background; check it with forge\_get\_site. Refuses a name that exists already (ignoring case).
- `forge_request_letsencrypt_certificate`: Request Let's Encrypt certificate. WRITE: Requests a Let's Encrypt SSL certificate for a domain. Ask the user before calling. Refuses while another Let's Encrypt request is still verifying or creating. Check the result with forge\_list\_domain\_certificates.
- `forge_run_certificate_action`: Enable or disable certificate. WRITE (destructive when disabling): Enables or disables a domain certificate. Disabling turns HTTPS off for the domain, so ask the user before. Without confirm: true a disable only reports what it would do.

### Your UsefulAPI plan (4)

- `laravel_forge_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `laravel_forge_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Laravel Forge tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `laravel_forge_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Laravel Forge (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `laravel_forge_cancel_subscription`: Cancel the paid plan. Cancel every paid Laravel Forge subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run laravel\_forge\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Laravel Forge in Claude or ChatGPT?

List our servers and the sites on them. Find out why a deployment failed. Review a server's scheduled jobs, databases and monitors. Check the recent events of a server. Deploy a site and check the result. Run a shell command in a site's directory. See [what you can do](https://usefulapi.io/laravel-forge/#uses) for the details.

### Is this an official Laravel Forge product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Laravel Forge. The server calls the Laravel Forge API with your own Laravel Forge access, so it sees only the data that your account can see.

### How do I connect Laravel Forge to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Laravel Forge by UsefulAPI** and the URL `https://laravel-forge.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Laravel Forge API token**. Then turn on **Laravel Forge by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http laravel-forge https://laravel-forge.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/laravel-forge/#connect).

### How do I connect Laravel Forge to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Laravel Forge by UsefulAPI** and the URL `https://laravel-forge.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Laravel Forge API token**. Then install **Laravel Forge by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Laravel Forge MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Laravel Forge API token**. See [Before you connect](https://usefulapi.io/laravel-forge/#setup) for where to find it.

### Do I put my Laravel Forge key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Laravel Forge API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Laravel Forge credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Laravel Forge API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Laravel Forge.

### Can the AI change my Laravel Forge data?

Yes, if you approve it. 7 of the 25 Laravel Forge tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`laravel_forge_usage_status` is free). They do not change the limits of the Laravel Forge API, which still apply. Each subscription covers this Laravel Forge server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `laravel_forge_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `laravel_forge_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `laravel_forge_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Laravel Forge tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `laravel_forge_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Laravel Forge MCP server page](https://usefulapi.io/laravel-forge/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
