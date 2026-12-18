# Kinsta MCP server

> Read Kinsta sites, environments, backups, logs and analytics; clear caches, restart PHP, back up. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kinsta).

- Server URL: https://kinsta.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kinsta/

## Connect Kinsta to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kinsta by UsefulAPI, URL https://kinsta.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kinsta%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkinsta.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kinsta https://kinsta.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kinsta@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kinsta by UsefulAPI' https://kinsta.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kinsta --url https://kinsta.usefulapi.io/mcp`, then `codex mcp login kinsta`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kinsta by UsefulAPI, URL https://kinsta.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kinsta by UsefulAPI, URL https://kinsta.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kinsta.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kinsta API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in MyKinsta → your user name → **Company settings → API Keys → Create API Key** (company owners, administrators and developers can). The key is shown only once. It acts with the permissions of the role of the person who created it. Your key is used only to call the Kinsta API on your behalf; it is never shown to anyone.

## Example requests

- Which sites are on my account, and what is each one's status?
- How many visits did my main site get this month?
- Which plugins on my live site have updates available?
- Clear the cache on the live version of my main site.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this Kinsta server only.

## Tools (27)

### Read only (18)

- `kinsta_get_api_key_info`: Get API key info. Details of the Kinsta API key in use: its name, status, expiry and the company id it belongs to. The key itself is never shown.
- `kinsta_list_available_regions`: List data center regions. The data center regions (name and region code) the company can host sites in.
- `kinsta_list_activity_logs`: List activity logs. The company's activity log (who did what: site actions, DNS, migrations, billing, notifications, user management), newest first, with type, status, time, initiator and a description. Page with limit and offset (the reply's total tells how many exist).
- `kinsta_list_sites`: List sites. List the company's WordPress sites (id, name, display name, status, labels). With include\_environments the live/staging environment ids, primary domain, PHP version, WordPress version and SSH host/port come too: use those environment ids for the other tools.
- `kinsta_get_site`: Get site. One site by id, with its status and environments.
- `kinsta_list_site_environments`: List site environments. The environments (live, staging, ...) of one site: id, name, PHP engine version, WordPress version, primary domain, edge cache and CDN ids.
- `kinsta_get_site_usage`: Get site usage this month. A site's usage for the current billing month: visits, bandwidth or CDN bandwidth.
- `kinsta_list_environment_domains`: List environment domains. The domains attached to one environment (id, name, whether Kinsta DNS/Cloudflare is used).
- `kinsta_list_company_domains`: List company domains. All domains the company has in Kinsta DNS / hosting, across sites.
- `kinsta_list_backups`: List backups. The backups of one environment (manual, scheduled and system): id, name, note, type and creation time (epoch ms). Backups cannot be restored or deleted from here.
- `kinsta_list_plugins`: List WordPress plugins. The plugins of one environment: name, title, status (active/inactive), version, available update version, vulnerability flags and the auto-update type.
- `kinsta_list_themes`: List WordPress themes. The themes of one environment: name, title, status, version, available update version and vulnerability flags.
- `kinsta_get_logs`: Get environment logs. Recent lines of an environment's error log, access log or Kinsta cache performance log, optionally within a time range and filtered by a search text. Returns the log as text (the newest lines the API gives). Access logs contain visitor IP addresses.
- `kinsta_get_analytics`: Get environment analytics. Traffic and resource analytics for one environment: visits, bandwidth, CDN bandwidth, disk space, response codes, visit dispersion, or the top countries, cities, browsers, hosts, referrers, user agents or ASNs. Choose a time\_span or a from/to date range (yyyy-mm-dd). The company id is filled in automatically.
- `kinsta_get_force_https_status`: Get force-HTTPS status. Whether the environment forces HTTPS (ENABLED\_FOR\_ALL, ENABLED\_REDIRECT\_TO\_PRIMARY or DISABLED).
- `kinsta_list_redirect_rules`: List redirect rules. The environment's redirect rules (from, to, type, domain, optional country/city targeting), paged.
- `kinsta_list_denied_ips`: List denied IPs. The IP addresses and ranges blocked from the environment.
- `kinsta_get_operation_status`: Get operation status. The status of an asynchronous operation (cache clear, PHP restart, manual backup, ...) by the operation\_id the write tool returned. status 200 = finished, 202 = still running, other = failed.

### Changes data (5)

- `kinsta_clear_site_cache`: Clear site cache. WRITE: clear the page cache of one environment (the site is briefly slower while the cache warms up; nothing is lost). Returns an operation\_id: check it with kinsta\_get\_operation\_status.
- `kinsta_clear_edge_cache`: Clear edge cache. WRITE: clear Kinsta's edge cache for one environment, optionally only for one URL (and its subdirectories). Nothing is lost; pages are cached again on the next visits. Returns an operation\_id.
- `kinsta_clear_cdn_cache`: Clear CDN cache. WRITE: clear the CDN cache of one environment (nothing is lost; files are fetched from the origin again). Needs the environment's cdn\_cache\_id from kinsta\_list\_sites. Returns an operation\_id.
- `kinsta_restart_php`: Restart PHP engine. WRITE: restart the PHP engine of one environment. Requests in flight fail and the site may be unavailable for a few seconds. Returns an operation\_id.
- `kinsta_create_manual_backup`: Create manual backup. WRITE: start a manual backup of one environment, with an optional note. Kinsta limits the number of manual backups per environment; when the limit is reached the request fails and nothing is deleted. Returns an operation\_id.

### Your UsefulAPI plan (4)

- `kinsta_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kinsta_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kinsta tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kinsta_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kinsta (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kinsta_cancel_subscription`: Cancel the paid plan. Cancel every paid Kinsta subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kinsta\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kinsta in Claude or ChatGPT?

List our sites with status and environments. Check traffic and usage of a site. Find plugins and themes that need an update. Read error, access or cache performance logs. Review domains, redirects, blocked IPs and HTTPS. Clear a cache, restart PHP or create a backup. See [what you can do](https://usefulapi.io/kinsta/#uses) for the details.

### Is this an official Kinsta product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kinsta. The server calls the Kinsta API with your own Kinsta access, so it sees only the data that your account can see.

### How do I connect Kinsta to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kinsta by UsefulAPI** and the URL `https://kinsta.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kinsta API key**. Then turn on **Kinsta by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kinsta https://kinsta.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kinsta/#connect).

### How do I connect Kinsta to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kinsta by UsefulAPI** and the URL `https://kinsta.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kinsta API key**. Then install **Kinsta by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kinsta MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kinsta API key**. See [Before you connect](https://usefulapi.io/kinsta/#setup) for where to find it.

### Do I put my Kinsta key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kinsta API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kinsta credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kinsta API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kinsta.

### Can the AI change my Kinsta data?

Yes, if you approve it. 5 of the 23 Kinsta tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kinsta_usage_status` is free). They do not change the limits of the Kinsta API, which still apply. Each subscription covers this Kinsta server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kinsta_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kinsta_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kinsta_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kinsta tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kinsta_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kinsta MCP server page](https://usefulapi.io/kinsta/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
