# SpinupWP MCP server

> Read SpinupWP servers, sites and events; purge caches, restart services, run git deploys. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SpinupWP).

- Server URL: https://spinupwp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spinupwp/

## Connect SpinupWP to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SpinupWP by UsefulAPI, URL https://spinupwp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SpinupWP%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspinupwp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spinupwp https://spinupwp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spinupwp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SpinupWP by UsefulAPI' https://spinupwp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spinupwp --url https://spinupwp.usefulapi.io/mcp`, then `codex mcp login spinupwp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SpinupWP by UsefulAPI, URL https://spinupwp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SpinupWP by UsefulAPI, URL https://spinupwp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spinupwp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SpinupWP API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in SpinupWP under **My Account → API Tokens** (or **Team Settings → API Tokens** for team owners and admins) at [spinupwp.app](https://spinupwp.app). The API needs an active SpinupWP plan. This connection cannot create or delete servers or sites. Your token is used only to call the SpinupWP API on your behalf; it is never shown to anyone.

## Example requests

- Which of my servers and sites are connected and healthy?
- Show recent activity on my servers, like deploys and restarts.
- Which PHP version does each of my sites run?
- Purge the page cache for my main website.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SpinupWP server only.

## Tools (23)

### Read only (10)

- `spinupwp_list_servers`: List servers. List the servers in your SpinupWP team: name, provider, region, size, IP, Ubuntu version, disk space, connection status and whether a reboot or upgrade is required.
- `spinupwp_get_server`: Get server. One server by id: provider, size, disk usage, database server, connection status, reboot/upgrade-required flags and install notes.
- `spinupwp_list_sites`: List sites. List sites across your servers (or one server): domain, PHP version, WordPress flag, HTTPS, page cache, backups, pending WordPress core/theme/plugin updates, git deploy settings and status. Deploy-trigger URLs are hidden.
- `spinupwp_get_site`: Get site. One site by id with its full settings: domains, PHP version, page cache, HTTPS, nginx options, database reference, backup schedule and storage, WordPress update counts, git repo/branch/deploy script, basic-auth username, cron and SpinupWP subdomain. The git deploy-trigger URL is hidden.
- `spinupwp_list_site_domains`: List site domains. The additional domains of a site, with their redirect settings (enabled, type, destination).
- `spinupwp_list_site_path_redirects`: List site path redirects. The path redirects configured on a site (from, to, type permanent/redirect).
- `spinupwp_list_events`: List events. List recent events (the activity log: provisioning, restarts, deploys, cache purges) with who started them, status (queued, creating, updating, deleting, deployed, failed) and timestamps. Long command output is shortened; read one event for its full output.
- `spinupwp_get_event`: Get event. One event by id, with status and command output. Use it to see whether a purge, restart or deploy (which reply with an event\_id) has finished or failed.
- `spinupwp_list_storage_providers`: List backup storage providers. The backup storage providers connected to the team (id, service, name).
- `spinupwp_list_team_ssh_keys`: List team SSH keys. The team's saved SSH public keys (id, name, fingerprint, public key). Public keys only; read-only.

### Changes data (9)

- `spinupwp_purge_page_cache`: Purge page cache. WRITE: purge the nginx page cache of one site. Pages are rebuilt on the next visit, so the site may be slower for a moment; nothing is lost. Asynchronous: returns an event\_id.
- `spinupwp_purge_object_cache`: Purge object cache. WRITE: flush the Redis object cache of one site (the site must have object caching). The cache refills on demand. Asynchronous: returns an event\_id.
- `spinupwp_correct_file_permissions`: Correct file permissions. WRITE: reset a site's files and folders to the permissions and ownership SpinupWP recommends (usually after a manual upload as the wrong user). Can take a while on big sites. Asynchronous: returns an event\_id.
- `spinupwp_deploy_site_git`: Run site git deploy. WRITE: pull the latest commit of the site's connected git branch and run its deploy script on the server. This changes the live site's files (and may run build/migration commands); it fails if git is not connected. Asynchronous: returns an event\_id.
- `spinupwp_restart_nginx`: Restart nginx. WRITE: restart nginx (web server) on one server. Visitors may see a brief interruption. Asynchronous: returns an event\_id.
- `spinupwp_restart_php`: Restart php. WRITE: restart PHP-FPM (every PHP version) on one server. Running PHP requests can fail or be cut off while it restarts. Asynchronous: returns an event\_id.
- `spinupwp_restart_mysql`: Restart mysql. WRITE: restart MySQL (database) on one server. All sites on the server lose database access for a short time; running queries are interrupted. Asynchronous: returns an event\_id.
- `spinupwp_restart_redis`: Restart redis. WRITE: restart Redis (object cache) on one server. Cached objects are lost and rebuilt on demand. Asynchronous: returns an event\_id.
- `spinupwp_reboot_server`: Reboot server. WRITE: reboot a whole server. Every site on it is offline for the duration (typically a minute or two). Use it when spinupwp\_get\_server shows reboot\_required. Asynchronous: returns an event\_id.

### Your UsefulAPI plan (4)

- `spinupwp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spinupwp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SpinupWP tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spinupwp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SpinupWP (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spinupwp_cancel_subscription`: Cancel the paid plan. Cancel every paid SpinupWP subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spinupwp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SpinupWP in Claude or ChatGPT?

Check the health of servers and sites. Review recent activity and failed events. Look up domains and redirects of a site. Purge the cache of a site. Deploy a site from git. Restart a service or reboot a server. See [what you can do](https://usefulapi.io/spinupwp/#uses) for the details.

### Is this an official SpinupWP product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SpinupWP. The server calls the SpinupWP API with your own SpinupWP access, so it sees only the data that your account can see.

### How do I connect SpinupWP to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SpinupWP by UsefulAPI** and the URL `https://spinupwp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SpinupWP API token**. Then turn on **SpinupWP by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spinupwp https://spinupwp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spinupwp/#connect).

### How do I connect SpinupWP to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SpinupWP by UsefulAPI** and the URL `https://spinupwp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SpinupWP API token**. Then install **SpinupWP by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SpinupWP MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SpinupWP API token**. See [Before you connect](https://usefulapi.io/spinupwp/#setup) for where to find it.

### Do I put my SpinupWP key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SpinupWP API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SpinupWP credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SpinupWP API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SpinupWP.

### Can the AI change my SpinupWP data?

Yes, if you approve it. 9 of the 19 SpinupWP tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spinupwp_usage_status` is free). They do not change the limits of the SpinupWP API, which still apply. Each subscription covers this SpinupWP server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spinupwp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spinupwp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spinupwp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SpinupWP tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spinupwp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SpinupWP MCP server page](https://usefulapi.io/spinupwp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
