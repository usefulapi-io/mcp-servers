# deSEC MCP server

> Read deSEC domains, DNSSEC keys, zone files and RRsets; create or replace one DNS record set. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by deSEC).

- Server URL: https://desec.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/desec/

## Connect deSEC to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name deSEC by UsefulAPI, URL https://desec.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=deSEC%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdesec.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http desec https://desec.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install desec@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'deSEC by UsefulAPI' https://desec.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add desec --url https://desec.usefulapi.io/mcp`, then `codex mcp login desec`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name deSEC by UsefulAPI, URL https://desec.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name deSEC by UsefulAPI, URL https://desec.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://desec.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **deSEC API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the deSEC console under **Token Management** and copy the secret value (shown only once). Leave the allowed subnets open to all addresses. Changing records needs a token that may write DNS, and DNS changes go live immediately. For a safer setup create a dedicated token with a scoping policy limited to the domains you want to manage. deSEC limits each account to 2000 requests a day. Your token is used only to call the deSEC API on your behalf; it is never shown to anyone.

## Example requests

- Show me every DNS record currently set for the domain acme-example.com.
- Which domains do I have in my account, and when was each last changed?
- What are the MX records for acme-example.com right now?
- Show the A records for acme-example.com and their time to live.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this deSEC server only.

## Tools (11)

### Read only (5)

- `desec_list_domains`: List domains. List the DNS domains (zones) in this deSEC account, newest first, with creation and last-published times and minimum TTL. DNSSEC keys are omitted here (see desec\_get\_domain). Use owns\_qname to find which of your domains is responsible for a DNS name (for example before adding a record for www.dev.example.net). Up to 500 per page.
- `desec_get_domain`: Get domain. One domain with its DNSSEC key material: the DNSKEY and the DS records to publish at the registrar for the chain of trust, plus minimum TTL and publication times.
- `desec_export_zonefile`: Export zonefile. The whole zone as a plain-text BIND-format zonefile (all RRsets except DNSSEC types). Handy as a backup before changing records. Counts as an expensive deSEC operation (300/min).
- `desec_list_rrsets`: List RRsets. List the DNS records of a domain as RRsets (all records of one name and type, sharing one TTL), newest first. Filter by type and/or subname. Up to 500 per page.
- `desec_get_rrset`: Get RRset. One RRset by subname and type, e.g. the A records of "www" or the MX records of the apex.

### Changes data (2)

- `desec_create_rrset`: Create RRset. WRITE: create ONE new RRset (a set of DNS records of one type at one name) in a domain. It goes live in DNS immediately and a wrong record can take a site or mail offline. Fails if an RRset with this subname and type already exists (use desec\_replace\_rrset for that) or if a CNAME would conflict with other records. Never touches the apex NS or DNSSEC records and cannot delete anything. Subject to deSEC's write limits (15/min, 300/day per domain).
- `desec_replace_rrset`: Replace RRset. WRITE (overwrites): set ONE RRset to exactly the given TTL and records, creating it if it does not exist and REPLACING all its current records if it does. It goes live in DNS immediately; a wrong value can take a site or mail offline. The previous RRset is read first and returned as `previous` so the change can be undone with another call. An empty record list is refused (this tool never deletes), and the apex NS and DNSSEC records cannot be changed. Subject to deSEC's write limits (15/min, 300/day per domain). PUT /domains/{name}/rrsets/ with a one-element array.

### Your UsefulAPI plan (4)

- `desec_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `desec_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the deSEC tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `desec_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for deSEC (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `desec_cancel_subscription`: Cancel the paid plan. Cancel every paid deSEC subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run desec\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with deSEC in Claude or ChatGPT?

See all DNS records of a domain. List your domains and when they last changed. Get the DNSSEC records to publish at your registrar. Back up a zone before you change records. Create or replace a DNS record set. See [what you can do](https://usefulapi.io/desec/#uses) for the details.

### Is this an official deSEC product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by deSEC. The server calls the deSEC API with your own deSEC access, so it sees only the data that your account can see.

### How do I connect deSEC to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **deSEC by UsefulAPI** and the URL `https://desec.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **deSEC API token**. Then turn on **deSEC by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http desec https://desec.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/desec/#connect).

### How do I connect deSEC to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **deSEC by UsefulAPI** and the URL `https://desec.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **deSEC API token**. Then install **deSEC by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted deSEC MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **deSEC API token**. See [Before you connect](https://usefulapi.io/desec/#setup) for where to find it.

### Do I put my deSEC key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **deSEC API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my deSEC credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the deSEC API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in deSEC.

### Can the AI change my deSEC data?

Yes, if you approve it. 2 of the 7 deSEC tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`desec_usage_status` is free). They do not change the limits of the deSEC API, which still apply. Each subscription covers this deSEC server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `desec_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `desec_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `desec_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a deSEC tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `desec_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [deSEC MCP server page](https://usefulapi.io/desec/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
