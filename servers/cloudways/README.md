# Cloudways MCP server

> Read servers, apps, logs, traffic and billing; restart servers and clear app caches in Cloudways. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cloudways).

- Server URL: https://cloudways.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cloudways/

## Connect Cloudways to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cloudways by UsefulAPI, URL https://cloudways.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cloudways%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcloudways.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cloudways https://cloudways.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cloudways@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cloudways by UsefulAPI' https://cloudways.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cloudways --url https://cloudways.usefulapi.io/mcp`, then `codex mcp login cloudways`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cloudways by UsefulAPI, URL https://cloudways.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cloudways by UsefulAPI, URL https://cloudways.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cloudways.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cloudways Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Cloudways Platform → **API Integration** (primary account owner only). Use a Limited or Read-Only token where possible. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our servers are stopped right now?
- Show the traffic top URLs for our main WordPress site over the last day.
- Clear the cache of the shop application on server 12345.
- List the CloudwaysBot alerts from this week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cloudways server only.

## Tools (26)

### Read only (19)

- `cloudways_list_servers`: List servers. List the Flexible servers on the account with status, provider, region and app count. Good first call to find a server\_id.
- `cloudways_get_server`: Get server. Get the details of one Flexible server: label, cloud, region, instance type, IP and status.
- `cloudways_get_server_settings`: Get server settings. Get the PHP and server settings of a server (memory\_limit, upload\_size, execution\_limit, timezone) and its installed package versions.
- `cloudways_get_server_usage`: Get server usage. Get bandwidth usage (type bw) for a server, or disk size per application (type db).
- `cloudways_get_operation`: Get operation status. Check a background operation (for example a server restart or a backup) by its operation\_id. Returns whether it is still running, completed or failed.
- `cloudways_list_regions`: List regions. List the cloud regions available for each provider (for new servers).
- `cloudways_list_server_sizes`: List server sizes. List the server sizes (instance types) available for each cloud provider.
- `cloudways_list_apps`: List applications. List the Flexible applications on the account (WordPress, Laravel, Magento and others), with their server and state. Use the app\_id with the other app tools.
- `cloudways_get_app`: Get application. Get the details of one Flexible application: label, domain, server, app type and version.
- `cloudways_list_app_types`: List application types. List the application types and their available versions (use these when choosing an app for a new server).
- `cloudways_get_app_traffic`: Get application traffic. Get traffic analytics for an application over a period: top IPs, bots, URLs or status codes.
- `cloudways_get_app_logs`: Get application logs. Get recent access or error log lines of an application. Pick the log type and the source tab.
- `cloudways_get_app_cron_jobs`: Get application cron jobs. List the cron jobs of an application on a server.
- `cloudways_get_app_vulnerabilities`: Get application vulnerabilities. List the known vulnerabilities found for an application (from the Cloudways security scan).
- `cloudways_list_projects`: List projects. List the projects that group servers and applications on the account.
- `cloudways_list_team_members`: List team members. List the team members that have access to the account.
- `cloudways_list_alerts`: List CloudwaysBot alerts. List the server and application alerts raised by CloudwaysBot, newest first.
- `cloudways_get_billing_summary`: Get billing summary. Get the billing summary of the account: current month charges and the estimated amount due.
- `cloudways_list_invoices`: List invoices. List the invoices of the account, newest first.

### Changes data (3)

- `cloudways_restart_server`: Restart server. Restart a server. Every app on it goes offline for a short time. Returns an operation\_id to poll with cloudways\_get\_operation.
- `cloudways_clear_app_cache`: Clear application cache. Clear all cache of an application (page cache and object cache). Safe to repeat.
- `cloudways_update_server_label`: Rename server. Change the label (display name) of a server. Safe to repeat with the same label.

### Your UsefulAPI plan (4)

- `cloudways_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cloudways_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cloudways tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cloudways_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cloudways (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cloudways_cancel_subscription`: Cancel the paid plan. Cancel every paid Cloudways subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cloudways\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cloudways in Claude or ChatGPT?

Check server status and usage. Read app traffic and logs. Check app vulnerabilities and cron jobs. Review billing and invoices. Restart a server or clear an app cache. See [what you can do](https://usefulapi.io/cloudways/#uses) for the details.

### Is this an official Cloudways product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cloudways. The server calls the Cloudways API with your own Cloudways access, so it sees only the data that your account can see.

### How do I connect Cloudways to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cloudways by UsefulAPI** and the URL `https://cloudways.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cloudways Access Token**. Then turn on **Cloudways by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cloudways https://cloudways.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cloudways/#connect).

### How do I connect Cloudways to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cloudways by UsefulAPI** and the URL `https://cloudways.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cloudways Access Token**. Then install **Cloudways by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cloudways MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cloudways Access Token**. See [Before you connect](https://usefulapi.io/cloudways/#setup) for where to find it.

### Do I put my Cloudways key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cloudways Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cloudways credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cloudways API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cloudways.

### Can the AI change my Cloudways data?

Yes, if you approve it. 3 of the 22 Cloudways tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cloudways_usage_status` is free). They do not change the limits of the Cloudways API, which still apply. Each subscription covers this Cloudways server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cloudways_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cloudways_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cloudways_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cloudways tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cloudways_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cloudways MCP server page](https://usefulapi.io/cloudways/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
