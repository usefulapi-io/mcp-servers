# Vultr MCP server

> List instances, bills, DNS records, firewall rules and Kubernetes clusters in Vultr. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vultr).

- Server URL: https://vultr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vultr/

## Connect Vultr to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vultr by UsefulAPI, URL https://vultr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vultr%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvultr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vultr https://vultr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vultr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vultr by UsefulAPI' https://vultr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vultr --url https://vultr.usefulapi.io/mcp`, then `codex mcp login vultr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vultr by UsefulAPI, URL https://vultr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vultr by UsefulAPI, URL https://vultr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vultr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vultr API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Vultr → **Settings → API**. Your key is used only to call the Vultr API on your behalf and to derive a private account id; it is never shown to anyone. If the key is limited to IP addresses in Vultr settings, allow all addresses or remove the limit, because this service calls Vultr from shared addresses.

## Example requests

- Which of our cloud instances are running, and in which regions?
- What are our pending charges this month, and which resources cost the most?
- Show the DNS records for our main domain.
- List the firewall rules on our production firewall group.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vultr server only.

## Tools (30)

### Read only (26)

- `vultr_get_account`: Get account. Show the Vultr account: name, email, balance, pending charges and account limits.
- `vultr_get_pending_charges`: Get pending charges. Show the charges that have built up since the last invoice, grouped by resource. Use it to see what the account costs now.
- `vultr_list_invoices`: List invoices. List billing invoices with their date, amount and status.
- `vultr_list_instances`: List instances. List cloud compute instances, with status, region, plan, IP address and tags. Filter by region, tag, label, main IP, hostname or firewall group.
- `vultr_get_instance`: Get instance. Show one cloud compute instance: status, power state, plan, OS, IP addresses and region.
- `vultr_get_instance_bandwidth`: Get instance bandwidth. Show the bandwidth used by one cloud compute instance over the last month, in bytes.
- `vultr_list_regions`: List regions. List the Vultr regions with their id, city, country and the services each one offers.
- `vultr_list_plans`: List plans. List the cloud compute plans with price, vCPUs, memory and disk. Filter by plan type.
- `vultr_list_region_plan_availability`: List plans available in a region. List the plan ids that one region can run right now.
- `vultr_list_ssh_keys`: List SSH keys. List the SSH keys stored on the account, with name and date created.
- `vultr_list_snapshots`: List snapshots. List the snapshots on the account, with size, status and description.
- `vultr_list_bare_metal_servers`: List bare metal servers. List bare metal servers with status, region, plan and main IP.
- `vultr_list_block_volumes`: List block storage volumes. List block storage volumes with size, region, status and the instance each one is attached to.
- `vultr_list_reserved_ips`: List reserved IPs. List reserved IPv4 and IPv6 addresses on the account, with the instance each one is attached to.
- `vultr_list_firewall_groups`: List firewall groups. List firewall groups with their description, rule count and instance count.
- `vultr_list_firewall_rules`: List firewall rules. List the inbound rules of one firewall group: protocol, port, subnet and action.
- `vultr_list_load_balancers`: List load balancers. List load balancers with region, status, IP address and forwarding rules.
- `vultr_get_load_balancer`: Get load balancer. Show one load balancer: status, IP address, health check and backend nodes.
- `vultr_list_dns_domains`: List DNS domains. List the DNS domains hosted on Vultr DNS, with their date created.
- `vultr_list_dns_records`: List DNS records. List the DNS records of one domain: name, type, data and TTL. Filter by record name or type.
- `vultr_list_object_storages`: List object storage. List object storage subscriptions with region, status, hostname and capacity.
- `vultr_list_kubernetes_clusters`: List Kubernetes clusters. List Vultr Kubernetes Engine clusters with region, version and status.
- `vultr_get_kubernetes_cluster`: Get Kubernetes cluster. Show one Kubernetes cluster: version, status, endpoint and node pools.
- `vultr_list_kubernetes_nodes`: List Kubernetes nodes. List the nodes of one Kubernetes cluster, with status and version.
- `vultr_list_databases`: List managed databases. List managed database clusters with engine, version, region, plan and status.
- `vultr_get_database`: Get managed database. Show one managed database cluster: engine, version, status, connection details and plan.

### Your UsefulAPI plan (4)

- `vultr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vultr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vultr tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vultr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vultr (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vultr_cancel_subscription`: Cancel the paid plan. Cancel every paid Vultr subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vultr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vultr in Claude or ChatGPT?

Review what the account costs now. Check which instances run and what they use. Audit firewall rules before a change. Check the DNS records of a domain. Check the nodes of a Kubernetes cluster. See [what you can do](https://usefulapi.io/vultr/#uses) for the details.

### Is this an official Vultr product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vultr. The server calls the Vultr API with your own Vultr access, so it sees only the data that your account can see.

### How do I connect Vultr to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vultr by UsefulAPI** and the URL `https://vultr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vultr API key**. Then turn on **Vultr by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vultr https://vultr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vultr/#connect).

### How do I connect Vultr to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vultr by UsefulAPI** and the URL `https://vultr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vultr API key**. Then install **Vultr by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vultr MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vultr API key**. See [Before you connect](https://usefulapi.io/vultr/#setup) for where to find it.

### Do I put my Vultr key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vultr API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vultr credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vultr API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vultr.

### Can the AI change my Vultr data?

All 26 Vultr tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vultr_usage_status` is free). They do not change the limits of the Vultr API, which still apply. Each subscription covers this Vultr server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vultr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vultr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vultr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vultr tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vultr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vultr MCP server page](https://usefulapi.io/vultr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
