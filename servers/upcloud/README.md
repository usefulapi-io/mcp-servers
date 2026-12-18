# UpCloud MCP server

> Inspect servers, storage, networks, databases and billing, and start, stop or back up servers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by UpCloud).

- Server URL: https://upcloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/upcloud/

## Connect UpCloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name UpCloud by UsefulAPI, URL https://upcloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=UpCloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fupcloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http upcloud https://upcloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install upcloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'UpCloud by UsefulAPI' https://upcloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add upcloud --url https://upcloud.usefulapi.io/mcp`, then `codex mcp login upcloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name UpCloud by UsefulAPI, URL https://upcloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name UpCloud by UsefulAPI, URL https://upcloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://upcloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **UpCloud API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in the [UpCloud Control Panel](https://hub.upcloud.com/account/api-tokens) → **Account → API tokens** (or with `upctl account token create`). The account needs API access enabled; you can restrict the token's expiry and IP ranges. Your token is used only to call the UpCloud API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my servers are running, and which are stopped?
- What did my hosting bill come to last month, by resource?
- List the firewall rules on my web server.
- Show the disks and existing backups attached to my main web server.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this UpCloud server only.

## Tools (26)

### Read only (17)

- `upcloud_get_account`: Get account. The calling account: username, remaining credits and resource limits (cores, memory, storage per tier, IPs, networks, managed services). A cheap way to confirm the token works.
- `upcloud_list_zones`: List zones. Available zones (data centres) with id (e.g. fi-hel1, de-fra1, us-chi1), description and whether they are public or private-cloud. Zone ids are used by every other resource.
- `upcloud_list_plans`: List server plans. Fixed-price server plans: name (e.g. 2xCPU-4GB), cores, memory, included storage size/tier and transfer, plus GPU model/amount for GPU plans. Paged client-side: use limit and offset, the reply carries total, returned and next\_offset.
- `upcloud_list_prices`: List prices. The price list per zone in the account's currency: per-hour prices for plans, cores, memory, storage tiers, backups, IPv4 addresses and traffic. Paged by zone (each zone carries many prices): use limit and offset, the reply carries total (zone count), returned and next\_offset.
- `upcloud_get_billing_summary`: Get monthly billing summary. Billing summary for one month with per-resource details (servers, storages, managed databases, object storage, …: amount, hours, plan, zone, labels) and totals. Needs an account allowed to read billing.
- `upcloud_list_servers`: List servers. Cloud servers on the account (summary: uuid, title, hostname, zone, plan, cores, memory, state, tags, labels). Filter by state, a free-text search (name, title, uuid, zone, IP, hostname, tag or template), tags or labels. Use upcloud\_get\_server for IPs and disks.
- `upcloud_get_server`: Get server details. Full details of one server: state, plan, cores/memory, network interfaces and IP addresses, attached storage devices, firewall on/off, simple-backup schedule, labels, tags and remote-access settings.
- `upcloud_list_storages`: List storages. Storage devices: disks, backups, CD-ROM images and OS templates (uuid, title, type, tier, size GB, state, zone, labels). Narrow by `kind`: private (yours), public (UpCloud-provided), normal (disks), backup, cdrom, template or favorite.
- `upcloud_get_storage`: Get storage details. Details of one storage: size, tier, state (e.g. online, backuping), encryption, the servers it is attached to, its backups and backup\_rule. Poll this to follow a backup started with upcloud\_create\_storage\_backup.
- `upcloud_list_ip_addresses`: List IP addresses. Every IP address on the account: address, family (IPv4/IPv6), access (public/utility/private), the server it is assigned to, zone, PTR record, floating flag and release policy.
- `upcloud_list_firewall_rules`: List server firewall rules. The firewall rules of one server in evaluation order (position, direction, action, family, protocol, address and port ranges, comment). Whether the firewall is enabled at all is the `firewall` field of upcloud\_get\_server.
- `upcloud_list_networks`: List networks. Networks visible to the account — public, utility and private SDN networks — with their IP subnets, DHCP settings, routes, attached servers and peerings. Optionally only one zone.
- `upcloud_list_databases`: List managed databases. Managed Database services (PostgreSQL, MySQL, Valkey, OpenSearch): uuid, title, type, plan, zone, state, component hosts/ports, backups and labels. Note the response can include connection URIs with credentials.
- `upcloud_list_load_balancers`: List managed load balancers. Managed Load Balancer services with their frontends, backends and members, networks, plan, zone, configured status and operational state.
- `upcloud_list_kubernetes_clusters`: List Kubernetes clusters. Managed Kubernetes clusters: name, uuid, zone, plan, state, network/CIDR, control-plane IP filter, labels and node groups (plan, count, state).
- `upcloud_list_object_storages`: List managed object storages. Managed Object Storage (S3-compatible) services: uuid, name, region, configured status and operational state, public/private endpoints, custom domains and labels.
- `upcloud_list_audit_logs`: List audit logs. Security audit trail of the account (up to 180 days): who did what to which resource, when, from which IP and via API or Hub. Filter by action, origin, resource type, time window or a keyword (UUID, username or IP). Returns total\_count for paging.

### Changes data (5)

- `upcloud_start_server`: Start a server. Start a stopped server (billing for a started server resumes). Fails with 409 if it is not stopped. `async` returns immediately — poll upcloud\_get\_server for state=started.
- `upcloud_stop_server`: Stop a server. DISRUPTIVE: stop a running server — it goes offline until started again with upcloud\_start\_server. soft (default) sends an ACPI shutdown; with a timeout, a hard stop follows if it is still running. hard is like pulling the plug and can lose unsaved data.
- `upcloud_restart_server`: Restart a server. DISRUPTIVE: stop and start a running server. soft (default) needs a timeout: after it, timeout\_action=destroy hard-stops and restarts, ignore (API default) aborts and leaves the server running. hard power-cycles immediately.
- `upcloud_create_storage_backup`: Back up a storage. Take an on-demand, point-in-time backup of a storage device. Additive (nothing is overwritten) but backups are billed per GB. Asynchronous: the storage goes to a backuping/maintenance state and back to online — poll upcloud\_get\_storage.
- `upcloud_modify_server`: Rename a server / set its backup schedule. Change a server's title, hostname and/or simple-backup schedule. Only these reversible fields are exposed — no resizing or plan change (billing) and no firewall toggle. simple\_backup is `HHMM,daily|dailies|weeklies|monthlies` (UTC time) or `no` to disable.

### Your UsefulAPI plan (4)

- `upcloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `upcloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the UpCloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `upcloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for UpCloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `upcloud_cancel_subscription`: Cancel the paid plan. Cancel every paid UpCloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run upcloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with UpCloud in Claude or ChatGPT?

Check which servers are running or stopped. Review last month's bill by resource. Check firewall rules, IP addresses and networks. Find who changed a resource. Start, stop or restart a server. Back up a disk or set a server's backup schedule. See [what you can do](https://usefulapi.io/upcloud/#uses) for the details.

### Is this an official UpCloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by UpCloud. The server calls the UpCloud API with your own UpCloud access, so it sees only the data that your account can see.

### How do I connect UpCloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **UpCloud by UsefulAPI** and the URL `https://upcloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **UpCloud API token**. Then turn on **UpCloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http upcloud https://upcloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/upcloud/#connect).

### How do I connect UpCloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **UpCloud by UsefulAPI** and the URL `https://upcloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **UpCloud API token**. Then install **UpCloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted UpCloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **UpCloud API token**. See [Before you connect](https://usefulapi.io/upcloud/#setup) for where to find it.

### Do I put my UpCloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **UpCloud API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my UpCloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the UpCloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in UpCloud.

### Can the AI change my UpCloud data?

Yes, if you approve it. 5 of the 22 UpCloud tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`upcloud_usage_status` is free). They do not change the limits of the UpCloud API, which still apply. Each subscription covers this UpCloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `upcloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `upcloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `upcloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a UpCloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `upcloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [UpCloud MCP server page](https://usefulapi.io/upcloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
