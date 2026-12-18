# Basis Theory MCP server

> Read token metadata, applications, audit logs, proxies and usage in the PCI vault. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Basis Theory).

- Server URL: https://basis-theory.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/basis-theory/

## Connect Basis Theory to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Basis Theory by UsefulAPI, URL https://basis-theory.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Basis%20Theory%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbasis-theory.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http basis-theory https://basis-theory.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install basis-theory@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Basis Theory by UsefulAPI' https://basis-theory.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add basis-theory --url https://basis-theory.usefulapi.io/mcp`, then `codex mcp login basis-theory`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Basis Theory by UsefulAPI, URL https://basis-theory.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Basis Theory by UsefulAPI, URL https://basis-theory.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://basis-theory.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Basis Theory API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a READ-ONLY management key in the Basis Theory portal → **Applications**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who changed things in our vault in the last 7 days?
- How many tokens do we store, and how many calls did we make this month?
- Who has access to our account and what are their roles?
- Find the tokens that belong to customer ID cus\_123.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Basis Theory server only.

## Tools (21)

### Read only (17)

- `basis_theory_list_tokens`: List tokens. List vault tokens as METADATA — id, type, container, fingerprint, metadata and timestamps. Does not return the underlying card number or PII.
- `basis_theory_search_tokens`: Search tokens. Search tokens with Basis Theory's query syntax over metadata, e.g. metadata.customer\_id:"cus\_1". Returns metadata only. Read-only despite being a POST — the query goes in the body.
- `basis_theory_get_token`: Get one token. Fetch a single token by id. Returns metadata, container, fingerprint and timestamps. WARNING: if the configured API key carries a reveal permission, the response also contains the token's plaintext data — issue this server a read-only management key instead.
- `basis_theory_list_applications`: List applications. List the applications (API-key holders) in the tenant, with their types and permissions.
- `basis_theory_get_application`: Get one application. Fetch a single application with its type and permission list.
- `basis_theory_whoami`: Identify the configured key. Return the application the configured BT-API-KEY belongs to — the fastest way to check which permissions this server actually has.
- `basis_theory_list_logs`: List audit logs. List audit-log entries — who did what to which entity and when. The tool for answering 'who touched this token?'.
- `basis_theory_list_log_entity_types`: List log entity types. List the entity types the audit log records — the valid values for entity\_type.
- `basis_theory_list_proxies`: List proxies. List the proxies that forward requests to third parties, detokenizing in flight.
- `basis_theory_get_proxy`: Get one proxy. Fetch a single proxy with its destination URL and transform configuration.
- `basis_theory_list_reactors`: List reactors. List reactors — the serverless functions that run against detokenized data inside the vault.
- `basis_theory_get_reactor`: Get one reactor. Fetch a single reactor with its configuration.
- `basis_theory_list_permissions`: List permissions. List the permissions that can be granted to an application, optionally for one application type.
- `basis_theory_list_roles`: List roles. List the roles available for tenant members.
- `basis_theory_get_tenant`: Get the tenant. Fetch the current tenant — name, id and settings.
- `basis_theory_get_tenant_usage`: Get the tenant usage report. Fetch the tenant's usage report — token counts by type and container, and monthly API call volume.
- `basis_theory_list_tenant_members`: List tenant members. List the people with access to the tenant, and their roles.

### Your UsefulAPI plan (4)

- `basis_theory_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `basis_theory_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Basis Theory tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `basis_theory_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Basis Theory (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `basis_theory_cancel_subscription`: Cancel the paid plan. Cancel every paid Basis Theory subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run basis\_theory\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Basis Theory in Claude or ChatGPT?

Find out who changed things in the vault. Find the tokens that belong to a customer. Check token counts and API usage. Review who has access to the account. Check the proxies and reactors you run. See [what you can do](https://usefulapi.io/basis-theory/#uses) for the details.

### Is this an official Basis Theory product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Basis Theory. The server calls the Basis Theory API with your own Basis Theory access, so it sees only the data that your account can see.

### How do I connect Basis Theory to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Basis Theory by UsefulAPI** and the URL `https://basis-theory.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Basis Theory API key**. Then turn on **Basis Theory by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http basis-theory https://basis-theory.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/basis-theory/#connect).

### How do I connect Basis Theory to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Basis Theory by UsefulAPI** and the URL `https://basis-theory.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Basis Theory API key**. Then install **Basis Theory by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Basis Theory MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Basis Theory API key**. See [Before you connect](https://usefulapi.io/basis-theory/#setup) for where to find it.

### Do I put my Basis Theory key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Basis Theory API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Basis Theory credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Basis Theory API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Basis Theory.

### Can the AI change my Basis Theory data?

All 17 Basis Theory tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`basis_theory_usage_status` is free). They do not change the limits of the Basis Theory API, which still apply. Each subscription covers this Basis Theory server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `basis_theory_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `basis_theory_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `basis_theory_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Basis Theory tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `basis_theory_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Basis Theory MCP server page](https://usefulapi.io/basis-theory/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
