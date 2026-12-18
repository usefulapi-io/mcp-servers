# ipdata MCP server

> Look up location, network, company and threat data for IP addresses and ASNs in ipdata. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ipdata).

- Server URL: https://ipdata.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ipdata/

## Connect ipdata to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ipdata by UsefulAPI, URL https://ipdata.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ipdata%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fipdata.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ipdata https://ipdata.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ipdata@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ipdata by UsefulAPI' https://ipdata.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ipdata --url https://ipdata.usefulapi.io/mcp`, then `codex mcp login ipdata`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ipdata by UsefulAPI, URL https://ipdata.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ipdata by UsefulAPI, URL https://ipdata.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ipdata.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ipdata API key** and **Endpoint**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**A paid ipdata plan is required**: ipdata does not allow free-tier keys in commercial products such as this server. Find your key in your [ipdata dashboard](https://dashboard.ipdata.co/). **Every lookup uses one request of your daily ipdata quota** (a bulk lookup uses one per address). If the key has a host whitelist, remove it: this server calls ipdata from Cloudflare addresses. Your key is used only to call the ipdata API on your behalf; it is never shown to anyone.

## Example requests

- Where is the IP address 8.8.8.8 located, and which network does it belong to?
- Is 185.220.101.1 a known Tor exit node or a threat?
- Which company owns the IP address 17.253.144.10?
- Show the details of AS13335.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ipdata server only.

## Tools (10)

### Read only (6)

- `ipdata_lookup_ip`: Look up an IP address. Geolocation and network data for one IP address: city, region, country, continent, coordinates, postal code, time zone, currency, languages, mobile carrier, ASN, plus company and threat data where the key's plan includes them. Pass `fields` to get only some of it. The reply also carries `count`, the requests this key made in the last 24 hours. GET /{ip}. Uses 1 request of the key's daily ipdata quota and is never retried.
- `ipdata_get_threat`: Get threat data for an IP address. Threat profile of one IP address: is\_tor, is\_proxy, is\_anonymous, is\_datacenter, is\_known\_attacker, is\_known\_abuser, is\_threat, is\_bogon, is\_icloud\_relay and the blocklists it appears on. Business and Enterprise plans also get is\_vpn and reputation scores (vpn, proxy, threat and trust, 0-100). GET /{ip}/threat. Uses 1 request of the key's daily ipdata quota and is never retried.
- `ipdata_get_asn_for_ip`: Get the ASN of an IP address. The autonomous system that announces one IP address: AS number, organisation name, domain, network route and usage type (hosting, isp, edu, gov, mil, business). GET /{ip}/asn. Uses 1 request of the key's daily ipdata quota and is never retried.
- `ipdata_get_company`: Get the company behind an IP address. The end-user organisation that a network is assigned to: name, domain, network prefix and usage type. Needs the ipdata Startup plan or higher. GET /{ip}/company. Uses 1 request of the key's daily ipdata quota and is never retried.
- `ipdata_lookup_asn`: Look up an AS number. Details of one autonomous system: organisation, domain, usage type, IPv4 and IPv6 prefixes, number of IPs, registry, country, allocation date, status, and upstream, downstream and peer AS numbers. GET /AS{number}. Uses 1 request of the key's daily ipdata quota and is never retried.
- `ipdata_bulk_lookup`: Look up many IP addresses. Look up up to 100 IP addresses in one call (paid ipdata plans only). Duplicates are removed first. Replies are a list in the same order, one entry per address. Each address uses 1 request of the daily quota (100 addresses = 100 requests). Use `fields` to keep the reply small. POST /bulk. The call is never retried.

### Your UsefulAPI plan (4)

- `ipdata_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ipdata_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ipdata tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ipdata_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ipdata (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ipdata_cancel_subscription`: Cancel the paid plan. Cancel every paid ipdata subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ipdata\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ipdata in Claude or ChatGPT?

Locate an IP address. Screen an IP address for threats. Find the company behind a network. Look up an autonomous system. Enrich a list of IP addresses. See [what you can do](https://usefulapi.io/ipdata/#uses) for the details.

### Is this an official ipdata product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ipdata. The server calls the ipdata API with your own ipdata access, so it sees only the data that your account can see.

### How do I connect ipdata to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ipdata by UsefulAPI** and the URL `https://ipdata.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ipdata API key** and **Endpoint**. Then turn on **ipdata by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ipdata https://ipdata.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ipdata/#connect).

### How do I connect ipdata to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ipdata by UsefulAPI** and the URL `https://ipdata.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ipdata API key** and **Endpoint**. Then install **ipdata by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ipdata MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ipdata API key** and **Endpoint**. See [Before you connect](https://usefulapi.io/ipdata/#setup) for where to find them.

### Do I put my ipdata key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ipdata API key** and **Endpoint**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ipdata credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ipdata API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ipdata.

### Can the AI change my ipdata data?

All 6 ipdata tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ipdata_usage_status` is free). They do not change the limits of the ipdata API, which still apply. Each subscription covers this ipdata server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ipdata_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ipdata_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ipdata_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ipdata tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ipdata_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ipdata MCP server page](https://usefulapi.io/ipdata/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
