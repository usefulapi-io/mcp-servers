# Civo MCP server

> List Civo instances, Kubernetes clusters, networks and DNS; reboot instances, add rules. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Civo).

- Server URL: https://civo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/civo/

## Connect Civo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Civo by UsefulAPI, URL https://civo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Civo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcivo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http civo https://civo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install civo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Civo by UsefulAPI' https://civo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add civo --url https://civo.usefulapi.io/mcp`, then `codex mcp login civo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Civo by UsefulAPI, URL https://civo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Civo by UsefulAPI, URL https://civo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://civo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Civo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your API key in the Civo dashboard → **Settings → Profile → Security** (API key). Civo resources are regional; the default region is used when a tool call doesn't name one (every regional tool also takes a per-call `region`). Your key is used only to call the Civo API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my servers are running in my default region and what IPs do they have?
- How much of my account quota am I using for CPU, RAM and disk?
- Show last month's billable usage by resource, including hours and region.
- Show my staging servers with their current status and public addresses.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Civo server only.

## Tools (26)

### Read only (16)

- `civo_list_regions`: List regions. List the Civo regions available to the account, with which one is the default, whether each is out of capacity, and the features each supports (IaaS, Kubernetes, object store, load balancers, GPU, databases). A cheap way to confirm the API key works.
- `civo_get_quota`: Get account quota. The account's limits and current usage: instances, CPU cores, RAM, disk, volumes, snapshots, public IPs, networks, firewalls and rules, load balancers, object storage and databases. Answers 'can I launch another one?'.
- `civo_list_charges`: List charges. List billable usage for a period: each resource's product code, label, region, time span and hours (size\_gb for volumes). The range may be at most 31 days; defaults to the start of the current month until now.
- `civo_list_instance_sizes`: List sizes. List the sizes (plans) that can be launched — instances, Kubernetes nodes and databases — with CPU cores, RAM, disk, transfer allowance and GPU.
- `civo_list_instances`: List instances. List compute instances in a region, optionally filtered by tags. Paginated: returns {page, per\_page, pages, items}. Passwords are redacted.
- `civo_get_instance`: Get one instance. Fetch one instance: status, size, CPU/RAM/disk, public and private IPs, network, firewall, tags, attached volumes and source image. Passwords are redacted.
- `civo_list_kubernetes_clusters`: List Kubernetes clusters. List the Kubernetes (K3s/Talos) clusters in a region with status, version, node pools, API endpoint and installed applications. Paginated: {page, per\_page, pages, items}. Kubeconfigs are redacted.
- `civo_get_kubernetes_cluster`: Get one Kubernetes cluster. Fetch one Kubernetes cluster: status, readiness, conditions, version and available upgrade, pools and their instances, network, firewall, CNI and installed marketplace apps. The kubeconfig is redacted.
- `civo_list_networks`: List networks. List the private networks in a region: label, CIDR, whether it is the default network, status and nameservers.
- `civo_list_firewalls`: List firewalls. List the firewalls in a region with their network, rule count and how many instances, clusters and load balancers use each.
- `civo_list_firewall_rules`: List a firewall's rules. List the rules of one firewall: protocol, port range, CIDRs, direction (ingress/egress), action (allow/deny) and label — the answer to 'what is exposed to the internet?'.
- `civo_list_load_balancers`: List load balancers. List the load balancers in a region: algorithm, backends (IP, protocol, source/target ports), public IP, state and the Kubernetes service each fronts.
- `civo_list_volumes`: List volumes. List the block-storage volumes in a region: size, status, type, and the instance or cluster each is attached to (unattached volumes still bill).
- `civo_list_databases`: List databases. List the managed databases (MySQL, PostgreSQL) in a region: software and version, size, nodes, IPs, port, network, firewall and status. Paginated: {page, per\_page, pages, items}. Passwords are redacted.
- `civo_list_dns_domains`: List DNS domains. List the domains whose DNS Civo hosts for the account.
- `civo_list_dns_records`: List DNS records. List the records of one hosted domain (name, type, value, priority, TTL), optionally filtered by type or name.

### Changes data (6)

- `civo_reboot_instance`: Reboot an instance. Reboot one instance. `soft` (default) asks the OS to restart cleanly; `hard` cuts power and boots it again, like pulling the plug — use only when soft does not work. Causes brief downtime.
- `civo_stop_instance`: Stop an instance. Power off one instance. Anything it serves goes offline until it is started again with civo\_start\_instance. A stopped instance is still billed.
- `civo_start_instance`: Start an instance. Boot a stopped instance. Undoes civo\_stop\_instance.
- `civo_set_instance_tags`: Set an instance's tags. REPLACE the full tag list of one instance (tags are used for filtering and by load-balancer instance pools, so changing them can move an instance in or out of a pool). Pass the complete desired list; an empty list clears all tags.
- `civo_create_firewall_rule`: Add a firewall rule. Add one rule to a firewall — e.g. allow TCP 443 ingress from 0.0.0.0/0. This changes what is reachable on every instance, cluster and load balancer using the firewall, so prefer narrow CIDRs. Undo by deleting the rule in the Civo dashboard or CLI.
- `civo_create_dns_record`: Add a DNS record. Add one record to a Civo-hosted domain. Live DNS changes propagate to the world; undo by deleting the record in the Civo dashboard or CLI.

### Your UsefulAPI plan (4)

- `civo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `civo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Civo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `civo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Civo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `civo_cancel_subscription`: Cancel the paid plan. Cancel every paid Civo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run civo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Civo in Claude or ChatGPT?

List our instances with their status and IP addresses. Check our quota and billable usage. Check what a firewall exposes or add a rule. Review clusters, databases and volumes in a region. Check DNS records or add one. Reboot, stop or start an instance, or change its tags. See [what you can do](https://usefulapi.io/civo/#uses) for the details.

### Is this an official Civo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Civo. The server calls the Civo API with your own Civo access, so it sees only the data that your account can see.

### How do I connect Civo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Civo by UsefulAPI** and the URL `https://civo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Civo API key**. Then turn on **Civo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http civo https://civo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/civo/#connect).

### How do I connect Civo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Civo by UsefulAPI** and the URL `https://civo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Civo API key**. Then install **Civo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Civo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Civo API key**. See [Before you connect](https://usefulapi.io/civo/#setup) for where to find it.

### Do I put my Civo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Civo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Civo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Civo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Civo.

### Can the AI change my Civo data?

Yes, if you approve it. 6 of the 22 Civo tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`civo_usage_status` is free). They do not change the limits of the Civo API, which still apply. Each subscription covers this Civo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `civo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `civo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `civo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Civo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `civo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Civo MCP server page](https://usefulapi.io/civo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
