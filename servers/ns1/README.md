# NS1 Connect MCP server

> Read NS1 zones, records, monitors, data feeds and usage; create or update one DNS record. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NS1 Connect).

- Server URL: https://ns1.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ns1/

## Connect NS1 Connect to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NS1 Connect by UsefulAPI, URL https://ns1.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NS1%20Connect%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fns1.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ns1 https://ns1.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ns1@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NS1 Connect by UsefulAPI' https://ns1.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ns1 --url https://ns1.usefulapi.io/mcp`, then `codex mcp login ns1`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NS1 Connect by UsefulAPI, URL https://ns1.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NS1 Connect by UsefulAPI, URL https://ns1.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ns1.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NS1 Connect API key secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In NS1 Connect open **User Settings → Users & teams → API keys → Create API key**, grant only the permissions you need (for read-only use: view zones, view monitoring jobs, view data sources), and copy the key secret (it is shown once). **Create a new key only for this server:** IBM advises not to share API key secrets between multiple users or third-party integrations. A key with an IP allow list may connect but then fail on every call, because this server's address is not on the list. Your key is used only to call the NS1 API on your behalf; it is never shown to anyone.

## Example requests

- Which DNS zones do I have, and how many records does my account use in total?
- How many DNS queries did acme-example.com get in the last 30 days?
- Find every DNS record with 'shop' in its name across my zones.
- Which health checks do I have set up, and are any of them failing?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this NS1 Connect server only.

## Tools (22)

### Read only (16)

- `ns1_list_zones`: List zones. List the DNS zones in the account: name, id, TTL/SOA settings, primary/secondary setup, linked zones and tags. If next\_page is not null, call again with its after/offset to get more.
- `ns1_get_zone`: Get zone. One zone with its settings and its record list (each record: domain, type, TTL, short answers, linked/tier info). Large zones are paged: if next\_page is not null, call again with its after/offset to get the next records. TSIG secrets are redacted.
- `ns1_get_record`: Get record. One DNS record by zone, domain and type: TTL, answers (with per-answer metadata), filter chain (traffic steering), linked record and region settings.
- `ns1_search`: Search zones and records. Search the account's zones and records by name (substring match). Returns matching zones and/or records with their answers when expand is true. Returns at most 25 results unless max is given (up to 1000); raise max for more.
- `ns1_list_monitoring_jobs`: List monitoring jobs. List the account's NS1 monitoring jobs (health checks that feed traffic steering): id, name, type, regions, frequency, rules, current status, active flag and notify list id. Request header values and credentials are redacted.
- `ns1_get_monitoring_job`: Get monitoring job. One monitoring job by id with its configuration, rules, regions and status. Header values and credentials are redacted.
- `ns1_list_notify_lists`: List notifier lists. List the notifier lists that monitoring alerts are sent to: id, name and the notifier types and labels (email, Slack, PagerDuty, webhook). Notifier settings (webhook URLs, tokens, service keys, addresses) are redacted.
- `ns1_list_data_sources`: List data sources. List the data sources (connections to third-party monitoring or custom push sources used for traffic steering): id, name, source type, status and their feeds. Connection settings and credentials are redacted.
- `ns1_get_data_source`: Get data source. One data source by id with its feeds. Connection settings and credentials are redacted.
- `ns1_list_data_feeds`: List data feeds of a source. List the feeds of one data source (each feed is one monitored item, e.g. one server's health) with id, name and settings.
- `ns1_get_data_feed`: Get data feed. One data feed of a source by id.
- `ns1_get_account_summary`: Get account summary. The account's subscription, resources and utilization (queries, records, filter chains, monitors, ... against the plan limits).
- `ns1_get_usage_stats`: Get query usage statistics. DNS query counts for the whole account, one zone, or one record (give zone, or zone + domain + type). period is 1h, 24h or 30d; aggregate, expand, limit and after apply to the account and zone levels only (a record takes just period). If next\_page is not null, call again with its after/limit.
- `ns1_get_qps_stats`: Get queries per second. Current queries per second for the whole account, one zone, or one record (give zone, or zone + domain + type).
- `ns1_get_billing_records`: Get records usage (billing). How many DNS records the account uses against its plan limit in the current billing cycle.
- `ns1_get_billing_queries`: Get query usage (billing). Billable DNS query usage between two Unix timestamps.

### Changes data (2)

- `ns1_create_record`: Create DNS record. WRITE: creates ONE new DNS record and CHANGES LIVE DNS for that name as soon as NS1 serves it; a wrong answer can take a site or mail offline. Plain records only (A, AAAA, ALIAS, CAA, CNAME, MX, PTR, SRV, TXT; no NS/SOA, no traffic-steering filters or metadata). Refuses when the record already exists (use ns1\_update\_record). Answers are lists of rdata fields: A \["192.0.2.10"\], MX \[10, "mail.example.com."\], TXT \["v=spf1 -all"\], SRV \[10, 5, 5060, "sip.example.com."\], CAA \[0, "issue", "letsencrypt.org"\].
- `ns1_update_record`: Update DNS record. WRITE: changes ONE existing DNS record and CHANGES LIVE DNS for that name immediately. Giving answers REPLACES all current answers of the record (send the complete new set); giving only ttl changes just the TTL. Plain records only (A, AAAA, ALIAS, CAA, CNAME, MX, PTR, SRV, TXT): when answers are given, a record that uses traffic-steering filters, links or per-answer metadata is refused (edit it in the NS1 portal). Fails if the record does not exist.

### Your UsefulAPI plan (4)

- `ns1_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ns1_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NS1 Connect tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ns1_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NS1 Connect (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ns1_cancel_subscription`: Cancel the paid plan. Cancel every paid NS1 Connect subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ns1\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NS1 Connect in Claude or ChatGPT?

Find DNS records by name across your zones. Check DNS query counts and traffic. See which health checks are failing. Review data sources and feeds used for steering. Compare account resource use with limits. Add or change one DNS record. See [what you can do](https://usefulapi.io/ns1/#uses) for the details.

### Is this an official NS1 Connect product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NS1 Connect. The server calls the NS1 Connect API with your own NS1 Connect access, so it sees only the data that your account can see.

### How do I connect NS1 Connect to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NS1 Connect by UsefulAPI** and the URL `https://ns1.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **NS1 Connect API key secret**. Then turn on **NS1 Connect by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ns1 https://ns1.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ns1/#connect).

### How do I connect NS1 Connect to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NS1 Connect by UsefulAPI** and the URL `https://ns1.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **NS1 Connect API key secret**. Then install **NS1 Connect by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NS1 Connect MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **NS1 Connect API key secret**. See [Before you connect](https://usefulapi.io/ns1/#setup) for where to find it.

### Do I put my NS1 Connect key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NS1 Connect API key secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NS1 Connect credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NS1 Connect API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NS1 Connect.

### Can the AI change my NS1 Connect data?

Yes, if you approve it. 2 of the 18 NS1 Connect tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ns1_usage_status` is free). They do not change the limits of the NS1 Connect API, which still apply. Each subscription covers this NS1 Connect server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ns1_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ns1_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ns1_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NS1 Connect tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ns1_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NS1 Connect MCP server page](https://usefulapi.io/ns1/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
