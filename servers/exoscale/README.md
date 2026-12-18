# Exoscale MCP server

> Inspect Exoscale: instances, volumes, SKS, DNS, IPs, quotas and usage; start, stop, reboot VMs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Exoscale).

- Server URL: https://exoscale.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/exoscale/

## Connect Exoscale to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Exoscale by UsefulAPI, URL https://exoscale.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Exoscale%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fexoscale.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http exoscale https://exoscale.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install exoscale@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Exoscale by UsefulAPI' https://exoscale.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add exoscale --url https://exoscale.usefulapi.io/mcp`, then `codex mcp login exoscale`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Exoscale by UsefulAPI, URL https://exoscale.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Exoscale by UsefulAPI, URL https://exoscale.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://exoscale.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key**, **API secret** and **Default zone**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the Exoscale portal open **IAM → API Keys** and create a key. A role limited to read access (it must allow reading the organization) is enough for every tool except start, stop and reboot of instances. The secret is shown only once. Pick the zone where most of your resources live; every tool can still ask for another zone. Your key and secret are used only to sign requests to the Exoscale API on your behalf; the secret is never sent and never shown to anyone.

## Example requests

- Which of my cloud instances are running in the Frankfurt zone?
- How close am I to my cloud instance quota and my other resource limits?
- What was my cloud usage for last month, broken down by product?
- Which DNS records do I have for my domain acme-example.com?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Exoscale server only.

## Tools (30)

### Read only (23)

- `exoscale_list_zones`: List zones. List the Exoscale zones (data centers) with their API and object-storage endpoints. Compute, storage and network resources live in one zone each.
- `exoscale_get_organization`: Get organization. The Exoscale organization of the API key: id, name, address, country, account balance and currency.
- `exoscale_list_quotas`: List quotas. Resource quotas of the organization: for each resource its current usage and limit (instances, volumes, elastic IPs, and so on).
- `exoscale_get_quota`: Get quota. Usage and limit of one quota entity, for example 'instance'. Use exoscale\_list\_quotas for the names.
- `exoscale_get_usage_report`: Get usage report. Aggregated usage of the organization for one month: product, variable, quantity and unit per line.
- `exoscale_list_instances`: List compute instances. List the compute instances of one zone: id, name, state, instance type, template, IP addresses and security groups. Call once per zone for a full inventory.
- `exoscale_get_instance`: Get compute instance. Details of one compute instance: state, type, template, disk size, networks, security groups, elastic IPs, snapshots. The cloud-init user-data is never returned.
- `exoscale_get_operation`: Get operation. State of an asynchronous operation (pending, success, failure, timeout), for example the reply of a start, stop or reboot. Use the same zone as the call that created it.
- `exoscale_list_instance_types`: List instance types. List the compute instance types: family, size, CPUs, GPUs, memory and the zones that offer them.
- `exoscale_get_instance_type`: Get instance type. Details of one instance type: family, size, CPUs, GPUs, memory, zones.
- `exoscale_list_templates`: List templates. List the compute templates (OS images) of a zone: name, family, version, default user, size, visibility. The public list is long: filter by family or page with limit/offset.
- `exoscale_get_template`: Get template. Details of one template: name, family, version, default user, size, boot mode, checksum, zones.
- `exoscale_list_security_groups`: List security groups. List the security groups of a zone: id, name, description and external sources (firewall), with the rules when the API includes them.
- `exoscale_get_security_group`: Get security group. Details of one security group: description and external sources, with the rules (protocol, ports, network, direction) when the API includes them.
- `exoscale_list_elastic_ips`: List elastic IPs. List the elastic IP addresses of a zone with description, address family, health-check settings and labels.
- `exoscale_get_elastic_ip`: Get elastic IP. Details of one elastic IP: address, CIDR, family, description, health check and labels.
- `exoscale_list_block_storage_volumes`: List block storage volumes. List the block storage volumes of a zone: name, size, state, the instance each is attached to, encryption and snapshots.
- `exoscale_get_block_storage_volume`: Get block storage volume. Details of one block storage volume: size, block size, state, attached instance, encryption, labels and snapshots.
- `exoscale_list_sks_clusters`: List SKS clusters. List the Scalable Kubernetes Service (SKS) clusters of a zone: name, version, state, level, CNI, endpoint and node pools.
- `exoscale_get_sks_cluster`: Get SKS cluster. Details of one SKS cluster: version, state, level, CNI, add-ons, OIDC settings (no secrets), endpoint and node pools.
- `exoscale_list_dns_domains`: List DNS domains. List the DNS domains (zones) hosted at Exoscale: id, unicode name, creation date. DNS is the same in every zone.
- `exoscale_get_dns_domain`: Get DNS domain. Details of one DNS domain.
- `exoscale_list_dns_records`: List DNS records. List the records of one DNS domain: name, type, content, TTL, priority. Use exoscale\_list\_dns\_domains for the domain id.

### Changes data (3)

- `exoscale_start_instance`: Start compute instance. WRITE: start a stopped compute instance (normal boot, no rescue profile). Billing for the instance resumes. Returns an operation; poll it with exoscale\_get\_operation.
- `exoscale_stop_instance`: Stop compute instance. WRITE: stop a running compute instance. Running services go down and the public IP may change unless it is an elastic IP. Returns an operation; poll it with exoscale\_get\_operation.
- `exoscale_reboot_instance`: Reboot compute instance. WRITE: reboot a running compute instance. Running services restart and unsaved data in memory is lost. Returns an operation; poll it with exoscale\_get\_operation.

### Your UsefulAPI plan (4)

- `exoscale_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `exoscale_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Exoscale tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `exoscale_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Exoscale (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `exoscale_cancel_subscription`: Cancel the paid plan. Cancel every paid Exoscale subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run exoscale\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Exoscale in Claude or ChatGPT?

List the instances in a zone and their state. Check how close you are to your quotas. Break down last month's usage by product. Check the DNS records of a domain. Start, stop or reboot an instance. Review firewall rules, elastic IPs and volumes. See [what you can do](https://usefulapi.io/exoscale/#uses) for the details.

### Is this an official Exoscale product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Exoscale. The server calls the Exoscale API with your own Exoscale access, so it sees only the data that your account can see.

### How do I connect Exoscale to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Exoscale by UsefulAPI** and the URL `https://exoscale.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key**, **API secret** and **Default zone**. Then turn on **Exoscale by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http exoscale https://exoscale.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/exoscale/#connect).

### How do I connect Exoscale to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Exoscale by UsefulAPI** and the URL `https://exoscale.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key**, **API secret** and **Default zone**. Then install **Exoscale by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Exoscale MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key**, **API secret** and **Default zone**. See [Before you connect](https://usefulapi.io/exoscale/#setup) for where to find them.

### Do I put my Exoscale key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key**, **API secret** and **Default zone**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Exoscale credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Exoscale API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Exoscale.

### Can the AI change my Exoscale data?

Yes, if you approve it. 3 of the 26 Exoscale tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`exoscale_usage_status` is free). They do not change the limits of the Exoscale API, which still apply. Each subscription covers this Exoscale server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `exoscale_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `exoscale_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `exoscale_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Exoscale tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `exoscale_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Exoscale MCP server page](https://usefulapi.io/exoscale/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
