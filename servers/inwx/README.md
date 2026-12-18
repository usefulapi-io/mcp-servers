# INWX MCP server

> Check domain availability, list domains and DNS zones, change DNS records in INWX. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by INWX).

- Server URL: https://inwx.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/inwx/

## Connect INWX to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name INWX by UsefulAPI, URL https://inwx.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=INWX%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finwx.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http inwx https://inwx.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install inwx@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'INWX by UsefulAPI' https://inwx.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add inwx --url https://inwx.usefulapi.io/mcp`, then `codex mcp login inwx`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name INWX by UsefulAPI, URL https://inwx.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name INWX by UsefulAPI, URL https://inwx.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://inwx.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **INWX username** and **INWX password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A dedicated **API subaccount** with only the domain roles you need is safer than your main login. Enter the **TOTP secret** (the setup key of your authenticator app) only if two-factor login is on for that login. The password and secret are stored encrypted, used only to call INWX on your behalf, and never shown to anyone.

## Example requests

- Which of my domains expire in the next 60 days?
- Is example-brand.com still free to register, and what does it cost?
- Show the DNS records of mysite.de and their ids.
- Change the TTL of the www record on mysite.de to 300 seconds.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this INWX server only.

## Tools (15)

### Read only (8)

- `inwx_account_info`: Get account details. Get the details of the INWX login used by this server: account id, customer number, roles and default settings. INWX method: account.info.
- `inwx_domain_check`: Check domain availability. Check whether domain names can be registered now, with the registration price and premium flag. Read only: nothing is ordered. INWX method: domain.check.
- `inwx_domain_list`: List domains. List the domains of this INWX account with status, expiry date, renewal mode and lock state. Filter by name text or status. INWX method: domain.list.
- `inwx_domain_info`: Get domain details. Get one domain: dates (creation, expiry), status, renewal and transfer modes, and the registrant, admin and tech contact handle ids. The transfer auth code is never returned. INWX method: domain.info.
- `inwx_nameserver_list`: List DNS zones. List the DNS zones hosted at INWX with their zone type, mail and web entries. Filter by domain text. INWX method: nameserver.list.
- `inwx_nameserver_info`: Get DNS zone details. Get one DNS zone with its records (record id, name, type, content, TTL, priority). Use the record ids with inwx\_nameserver\_update\_record. INWX method: nameserver.info.
- `inwx_contact_list`: List contact handles. List the contact handles (owner, admin and tech contacts) of this account. Filter by search text. INWX method: contact.list.
- `inwx_contact_info`: Get a contact handle. Get one contact handle by id: name, organisation, address and e-mail. INWX method: contact.info.

### Changes data (3)

- `inwx_nameserver_update`: Update DNS zone settings. Change the settings of a DNS zone: zone type, master IP, nameserver list, and the web and mail entries. This changes live DNS. INWX method: nameserver.update.
- `inwx_nameserver_create_record`: Add a DNS record. Add one DNS record to a zone. This changes live DNS. INWX method: nameserver.createRecord.
- `inwx_nameserver_update_record`: Change a DNS record. Change one existing DNS record (take its id from inwx\_nameserver\_info). Only the fields you pass change. This changes live DNS. INWX method: nameserver.updateRecord.

### Your UsefulAPI plan (4)

- `inwx_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `inwx_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the INWX tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `inwx_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for INWX (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `inwx_cancel_subscription`: Cancel the paid plan. Cancel every paid INWX subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run inwx\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with INWX in Claude or ChatGPT?

Check which domains expire soon. Check whether a domain name can be registered. Review the DNS records of a zone. Change the TTL or content of a DNS record. Add a new DNS record to a zone. Find the contacts behind a domain. See [what you can do](https://usefulapi.io/inwx/#uses) for the details.

### Is this an official INWX product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by INWX. The server calls the INWX API with your own INWX access, so it sees only the data that your account can see.

### How do I connect INWX to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **INWX by UsefulAPI** and the URL `https://inwx.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **INWX username** and **INWX password**. Then turn on **INWX by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http inwx https://inwx.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/inwx/#connect).

### How do I connect INWX to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **INWX by UsefulAPI** and the URL `https://inwx.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **INWX username** and **INWX password**. Then install **INWX by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted INWX MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **INWX username** and **INWX password**. See [Before you connect](https://usefulapi.io/inwx/#setup) for where to find them.

### Do I put my INWX key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **INWX username** and **INWX password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my INWX credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the INWX API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in INWX.

### Can the AI change my INWX data?

Yes, if you approve it. 3 of the 11 INWX tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`inwx_usage_status` is free). They do not change the limits of the INWX API, which still apply. Each subscription covers this INWX server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `inwx_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `inwx_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `inwx_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a INWX tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `inwx_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [INWX MCP server page](https://usefulapi.io/inwx/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
