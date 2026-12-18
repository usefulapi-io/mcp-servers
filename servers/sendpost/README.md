# SendPost MCP server

> Inspect SendPost delivery statistics, sending IPs, message metadata, domains, and suppressions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SendPost).

- Server URL: https://sendpost.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sendpost/

## Connect SendPost to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SendPost by UsefulAPI, URL https://sendpost.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SendPost%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsendpost.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sendpost https://sendpost.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sendpost@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SendPost by UsefulAPI' https://sendpost.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sendpost --url https://sendpost.usefulapi.io/mcp`, then `codex mcp login sendpost`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SendPost by UsefulAPI, URL https://sendpost.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SendPost by UsefulAPI, URL https://sendpost.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sendpost.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key type** and **SendPost API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your API keys in your **SendPost dashboard**. Choose **Account** for sub-account statistics, message metadata, IPs and IP pools; choose **Sub-account** for domain and suppression audits. Paste the matching key, not SMTP credentials. Only tools for that key type can run. SendPost service access is purchased separately; existing customers can use their own keys. Connecting performs one small read to validate the key and does not send email or alter your account.

## Example requests

- Compare delivery and hard-bounce counts for the past week across my SendPost sub-accounts.
- List my sending IPs and identify which ones are still warming up.
- Check the DNS verification status of my sending domains.
- Show suppressed recipients and their reasons for last week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SendPost server only.

## Tools (19)

### Read only (15)

- `sendpost_list_subaccounts`: List SendPost sub-accounts. READ (account key): List sub-accounts and safe account metadata. API keys and SMTP credentials are never returned.
- `sendpost_get_subaccount`: Get SendPost sub-account. READ (account key): Get a sub-account's safe metadata, labels and blocked state. Credentials are excluded.
- `sendpost_list_ips`: List SendPost sending IPs. READ (account key): List sending IPs, warmup and state metadata. Does not allocate or change IPs.
- `sendpost_get_ip`: Get SendPost sending IP. READ (account key): Inspect an existing sending IP's public address, reverse DNS and warmup state.
- `sendpost_list_ip_pools`: List SendPost IP pools. READ (account key): List IP pool names, routing strategy, overflow settings and safe public IP metadata.
- `sendpost_get_ip_pool`: Get SendPost IP pool. READ (account key): Inspect one IP pool's routing strategy, overflow settings and public IP metadata. Provider credentials and routing internals are excluded.
- `sendpost_list_account_stats`: List SendPost account daily statistics. READ (account key): Daily delivery, bounce, open, click, unsubscribe and spam counts across sub-accounts. Use up to 366 days per call.
- `sendpost_get_account_stats`: Get SendPost account aggregate statistics. READ (account key): Aggregate delivery and engagement counts across sub-accounts over a date range, up to 366 days.
- `sendpost_get_account_group_stats`: Get SendPost account group statistics. READ (account key): Aggregate delivery and engagement counts for an existing group/tag across sub-accounts, up to 366 days.
- `sendpost_list_subaccount_stats`: List SendPost sub-account statistics. READ (account key): Read a sub-account's delivery and engagement statistic records for a date range, up to 366 days.
- `sendpost_get_subaccount_stats`: Get SendPost sub-account aggregate statistics. READ (account key): Aggregate delivery and engagement counts for one sub-account over a date range, up to 366 days.
- `sendpost_get_message_metadata`: Get SendPost message metadata. READ (account key): Inspect a submitted message's ID, sender, recipient, subject, groups and routing metadata. Excludes bodies, attachments, custom headers and recipient custom fields. Large messages may exceed the 1 MiB read limit.
- `sendpost_list_domains`: List SendPost sending domains. READ (sub-account key): Audit sending domains, DNS record configuration and verification failures. Does not create or verify domains.
- `sendpost_get_domain`: Get SendPost sending domain. READ (sub-account key): Inspect a sending domain's DNS records and verification status.
- `sendpost_list_suppressions`: List SendPost suppressed recipients. READ (sub-account key): Inspect suppressions and documented reasons within a date range, with pagination. Does not add or remove suppressions.

### Your UsefulAPI plan (4)

- `sendpost_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendpost_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SendPost tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendpost_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SendPost (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendpost_cancel_subscription`: Cancel the paid plan. Cancel every paid SendPost subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendpost\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SendPost in Claude or ChatGPT?

Compare delivery statistics. Inspect sending IPs and pools. Audit sending-domain configuration. Review suppressed recipients. Inspect message metadata. See [what you can do](https://usefulapi.io/sendpost/#uses) for the details.

### Is this an official SendPost product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SendPost. The server calls the SendPost API with your own SendPost access, so it sees only the data that your account can see.

### How do I connect SendPost to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SendPost by UsefulAPI** and the URL `https://sendpost.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key type** and **SendPost API key**. Then turn on **SendPost by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sendpost https://sendpost.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sendpost/#connect).

### How do I connect SendPost to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SendPost by UsefulAPI** and the URL `https://sendpost.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key type** and **SendPost API key**. Then install **SendPost by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SendPost MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key type** and **SendPost API key**. See [Before you connect](https://usefulapi.io/sendpost/#setup) for where to find them.

### Do I put my SendPost key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key type** and **SendPost API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SendPost credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SendPost API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SendPost.

### Can the AI change my SendPost data?

All 15 SendPost tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendpost_usage_status` is free). They do not change the limits of the SendPost API, which still apply. Each subscription covers this SendPost server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendpost_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendpost_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendpost_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SendPost tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendpost_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SendPost MCP server page](https://usefulapi.io/sendpost/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
