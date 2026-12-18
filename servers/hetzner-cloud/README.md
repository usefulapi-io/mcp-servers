# Hetzner Cloud MCP server

> Servers, volumes, networks, firewalls, load balancers, pricing and safe power operations. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hetzner Cloud).

- Server URL: https://hetzner-cloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hetzner-cloud/

## Connect Hetzner Cloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hetzner Cloud by UsefulAPI, URL https://hetzner-cloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hetzner%20Cloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhetzner-cloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hetzner-cloud https://hetzner-cloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hetzner-cloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hetzner Cloud by UsefulAPI' https://hetzner-cloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hetzner-cloud --url https://hetzner-cloud.usefulapi.io/mcp`, then `codex mcp login hetzner-cloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hetzner Cloud by UsefulAPI, URL https://hetzner-cloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hetzner Cloud by UsefulAPI, URL https://hetzner-cloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hetzner-cloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hetzner Cloud API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in the Hetzner Cloud Console → your project → **Security → API tokens**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my servers are running, and what types are they?
- How much does each server cost per month at current pricing?
- Show me CPU usage for my web server over the last 24 hours.
- Which firewalls do I have and what servers are they applied to?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Hetzner Cloud server only.

## Tools (49)

### Read only (29)

- `hetzner_list_servers`: List servers. List the servers in the token's project, optionally filtered by name, status or a label selector.
- `hetzner_get_server`: Get one server. Fetch a single server with its type, image, IPs, volumes, networks and protection flags.
- `hetzner_get_server_metrics`: Get server metrics. Fetch CPU, disk or network time series for one server over a window.
- `hetzner_list_server_types`: List server types. List the available server types with their cores, memory, disk and hourly and monthly prices — read this before creating a server.
- `hetzner_list_images`: List images. List OS images, snapshots and backups you can boot or restore from.
- `hetzner_list_locations`: List locations. List the datacentre locations (city, country, network zone) servers can run in.
- `hetzner_get_pricing`: Get pricing. Fetch the full price list for the project's currency — server types, volumes, traffic, floating IPs, load balancers and backups.
- `hetzner_get_action`: Get one action. Fetch the status of one asynchronous action. Most write tools here return an action id — poll it with this to see whether the operation finished.
- `hetzner_list_volumes`: List volumes. List block-storage volumes, their size and which server they are attached to.
- `hetzner_get_volumes`: Get one volume. Fetch a single resource by id.
- `hetzner_list_networks`: List networks. List private networks, their IP ranges, subnets and routes.
- `hetzner_get_networks`: Get one network. Fetch a single resource by id.
- `hetzner_list_firewalls`: List firewalls. List firewalls, their rules and which resources they are applied to.
- `hetzner_get_firewalls`: Get one firewall. Fetch a single resource by id.
- `hetzner_list_load_balancers`: List load balancers. List load balancers, their services, targets and health status.
- `hetzner_get_load_balancers`: Get one load balancer. Fetch a single resource by id.
- `hetzner_list_ssh_keys`: List SSH keys. List the SSH public keys available to inject when creating a server.
- `hetzner_get_ssh_keys`: Get one SSH key. Fetch a single resource by id.
- `hetzner_list_floating_ips`: List floating IPs. List floating IPs and which server each is assigned to.
- `hetzner_get_floating_ips`: Get one floating IP. Fetch a single resource by id.
- `hetzner_list_primary_ips`: List primary IPs. List primary IPs and their assignments.
- `hetzner_get_primary_ips`: Get one primary IP. Fetch a single resource by id.
- `hetzner_list_certificates`: List certificates. List TLS certificates, managed or uploaded, and their expiry.
- `hetzner_get_certificates`: Get one certificate. Fetch a single resource by id.
- `hetzner_list_zones`: List DNS zones. List the DNS zones in the token's project, optionally filtered by name, mode or label.
- `hetzner_get_zone`: Get one DNS zone. Fetch a single DNS zone by name or id.
- `hetzner_list_zone_rrsets`: List DNS record sets. List the record sets (A, MX, TXT and so on) of one PRIMARY DNS zone, optionally filtered by name or type (a secondary zone is refused by Hetzner with incorrect\_zone\_mode). The apex is named @.
- `hetzner_get_zone_rrset`: Get one DNS record set. Fetch one record set of a PRIMARY DNS zone by name and type: its records, comments, TTL and protection. The apex is named @.
- `hetzner_export_zone_file`: Export a DNS zone file. Export a PRIMARY DNS zone as a BIND zone file (RFC 1034/1035 text with every record set), for a backup or a move to another DNS provider. A secondary zone is refused by Hetzner with incorrect\_zone\_mode.

### Changes data (16)

- `hetzner_create_server`: Create a server. Provision a new server. THIS STARTS BILLING: the chosen server type is charged by the hour from the moment it boots. Call hetzner\_list\_server\_types first to see prices, and hetzner\_list\_images for a bootable image.
- `hetzner_poweron_server`: Power on a server. Power on a stopped server. Returns an action id — poll it with hetzner\_get\_action.
- `hetzner_shutdown_server`: Shut down a server. Ask the guest OS to shut down gracefully via ACPI. Prefer this over a hard power-off. Note that a stopped server still costs money — only deleting it stops the bill.
- `hetzner_reboot_server`: Reboot a server. Reboot a server gracefully via ACPI.
- `hetzner_create_image_from_server`: Snapshot a server to an image. Create a snapshot image from a server's disk — the safe thing to do BEFORE a risky change. Snapshots are billed for the space they use.
- `hetzner_enable_server_backup`: Enable server backups. Turn on automatic backups for a server. This adds roughly 20% to the server's price.
- `hetzner_disable_server_backup`: Disable server backups. Turn off automatic backups for a server. Existing backups are DELETED.
- `hetzner_change_server_protection`: Change a server's protection. Turn deletion and rebuild protection on or off for a server. Turning protection ON is the safest write in this server.
- `hetzner_create_zone_rrset`: Create a DNS record set. WRITE: Add a NEW record set (for example an A record for api) to a primary DNS zone. This adds a record to live DNS, so ask the user before calling it. It never edits an existing set: call hetzner\_list\_zone\_rrsets first to check the name and type are free. The response holds an action: poll it with hetzner\_get\_action until its status is success or error.
- `hetzner_set_zone_rrset_records`: Replace the records of a DNS record set. WRITE: Replace ALL records of an EXISTING record set in a primary DNS zone with the list you give (for example point www to a new IP). Records not in the list are removed from live DNS, so read the set with hetzner\_get\_zone\_rrset, show the user the old and new values, and ask before calling it. The SOA set and the apex NS set are refused. The response holds an action: poll it with hetzner\_get\_action until its status is success or error.
- `hetzner_delete_zone_rrset`: Delete a DNS record set. WRITE, CANNOT BE UNDONE: Delete one record set (every record of that name and type) from a primary DNS zone. The name stops resolving for that type, so read the set with hetzner\_get\_zone\_rrset, show it to the user and ask before calling it. The SOA set and the apex NS set are refused; a protected set is refused by Hetzner. The response holds an action: poll it with hetzner\_get\_action until its status is success or error.
- `hetzner_create_volume`: Create a volume. WRITE: Create a block-storage volume. Volumes are charged by size, so call hetzner\_get\_pricing first. Ask the user before calling it. Give a location, or a server\_id to create it in that server's location and attach it.
- `hetzner_attach_volume`: Attach a volume to a server. WRITE: Attach a volume to a server in the same location as the volume. Ask the user before calling it. Returns an action id: poll it with hetzner\_get\_action.
- `hetzner_detach_volume`: Detach a volume. WRITE: Detach a volume from the server it is attached to. The volume can be attached again later. Ask the user before calling it. Returns an action id: poll it with hetzner\_get\_action.
- `hetzner_create_network`: Create a private network. WRITE: Create a private network with an IP range. The range can be extended later, never reduced. Ask the user before calling it. With network\_zone it adds one cloud subnet, using the first free /24.
- `hetzner_create_load_balancer`: Create a load balancer. WRITE: Create a load balancer. It costs money from creation: check the type price with hetzner\_get\_pricing first. Ask the user before calling it. It creates no services or targets.

### Your UsefulAPI plan (4)

- `hetzner_cloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hetzner_cloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hetzner Cloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hetzner_cloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hetzner Cloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hetzner_cloud_cancel_subscription`: Cancel the paid plan. Cancel every paid Hetzner Cloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hetzner\_cloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hetzner Cloud in Claude or ChatGPT?

Check which servers run and what they cost. Look at CPU, disk or network use of a server. Review firewalls, networks and load balancers. Check volumes, floating IPs and TLS certificate expiry. Snapshot a server or change its backups. Change a server's power state or protection. See [what you can do](https://usefulapi.io/hetzner-cloud/#uses) for the details.

### Is this an official Hetzner Cloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hetzner Cloud. The server calls the Hetzner Cloud API with your own Hetzner Cloud access, so it sees only the data that your account can see.

### How do I connect Hetzner Cloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hetzner Cloud by UsefulAPI** and the URL `https://hetzner-cloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hetzner Cloud API token**. Then turn on **Hetzner Cloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hetzner-cloud https://hetzner-cloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hetzner-cloud/#connect).

### How do I connect Hetzner Cloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hetzner Cloud by UsefulAPI** and the URL `https://hetzner-cloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hetzner Cloud API token**. Then install **Hetzner Cloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hetzner Cloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hetzner Cloud API token**. See [Before you connect](https://usefulapi.io/hetzner-cloud/#setup) for where to find it.

### Do I put my Hetzner Cloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hetzner Cloud API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hetzner Cloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hetzner Cloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hetzner Cloud.

### Can the AI change my Hetzner Cloud data?

Yes, if you approve it. 16 of the 45 Hetzner Cloud tools can create or change data. The other 29 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hetzner_cloud_usage_status` is free). They do not change the limits of the Hetzner Cloud API, which still apply. Each subscription covers this Hetzner Cloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hetzner_cloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hetzner_cloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hetzner_cloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hetzner Cloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hetzner_cloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hetzner Cloud MCP server page](https://usefulapi.io/hetzner-cloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
