# Openprovider MCP server

> Check domain availability and prices; read domains, DNS zones and invoices in Openprovider. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Openprovider).

- Server URL: https://openprovider.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/openprovider/

## Connect Openprovider to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Openprovider by UsefulAPI, URL https://openprovider.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Openprovider%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fopenprovider.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http openprovider https://openprovider.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install openprovider@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Openprovider by UsefulAPI' https://openprovider.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add openprovider --url https://openprovider.usefulapi.io/mcp`, then `codex mcp login openprovider`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Openprovider by UsefulAPI, URL https://openprovider.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Openprovider by UsefulAPI, URL https://openprovider.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://openprovider.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Openprovider API user name** and **Openprovider API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the Openprovider control panel, open **Account overview → Contact persons**, choose a contact person, then open the **API** tab and turn on **Enable API access**. Use that user here. Turn off two-factor authentication for this user, because the API rejects 2FA logins. Your account needs an active reseller account. The password is encrypted in your connection and is used only to sign in to the Openprovider API. [API reference](https://developer.openprovider.com/).

## Example requests

- Which of my domains expire in the next 60 days?
- Is example-brand.com or example-brand.net still free to register, and what does it cost?
- List the DNS records of my zone for example.com that point to an MX host.
- Show me the invoices and transactions for November.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Openprovider server only.

## Tools (24)

### Read only (20)

- `openprovider_get_reseller`: Get reseller account. Get the reseller account of the signed-in API user: the reseller id, company details and settings.
- `openprovider_list_domains`: List domains. List the domains in the reseller account. Filter by name pattern, extension, status or contact handle.
- `openprovider_get_domain`: Get domain. Get one domain by its numeric id: status, dates, nameservers, contacts and (optionally) registry statuses.
- `openprovider_check_domain_availability`: Check domain availability. Check whether domain names are free to register, with optional prices. Read-only: nothing is ordered. Send up to 15 name and extension pairs in one call.
- `openprovider_suggest_domain_names`: Suggest domain names. Suggest free domain names for a search term. Read-only: nothing is ordered.
- `openprovider_get_domain_price`: Get domain price. Get the price of one domain for an operation (for example create, renew or transfer). Read-only.
- `openprovider_list_tlds`: List TLDs. List the domain extensions (TLDs) that Openprovider sells, optionally with prices.
- `openprovider_get_tld`: Get TLD. Get one domain extension (TLD) by name: its restrictions, description and prices.
- `openprovider_list_dns_zones`: List DNS zones. List the DNS zones in the account, optionally with their records.
- `openprovider_get_dns_zone`: Get DNS zone. Get one DNS zone by its domain name, optionally with its records.
- `openprovider_list_dns_zone_records`: List DNS zone records. List the DNS records of one zone, optionally filtered by record type, name or value.
- `openprovider_list_customers`: List customers. List the customers of the reseller account. Filter by any name, company, email or handle pattern.
- `openprovider_get_customer`: Get customer. Get one customer by handle: name, company, address and contact details.
- `openprovider_list_contacts`: List contacts. List the contact persons of the reseller account (the API users and their contacts).
- `openprovider_get_contact`: Get contact. Get one contact by its numeric id: name, company, address and email.
- `openprovider_list_invoices`: List invoices. List the invoices of the reseller account, optionally between two creation dates.
- `openprovider_list_transactions`: List transactions. List the account transactions (charges, payments and credits), optionally between two creation dates.
- `openprovider_list_ssl_products`: List SSL products. List the SSL certificate products that the account can order, optionally with prices.
- `openprovider_list_ssl_orders`: List SSL orders. List the SSL certificate orders, optionally by common name, or only those expiring within 30 days.
- `openprovider_get_ssl_order`: Get SSL order. Get one SSL certificate order by its numeric id: status, product, dates and approver details.

### Your UsefulAPI plan (4)

- `openprovider_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `openprovider_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Openprovider tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `openprovider_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Openprovider (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `openprovider_cancel_subscription`: Cancel the paid plan. Cancel every paid Openprovider subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run openprovider\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Openprovider in Claude or ChatGPT?

Review the domains of the reseller account. Check name availability and prices. Read the DNS records of a zone. Review invoices and transactions for a month. Track SSL certificate orders. See [what you can do](https://usefulapi.io/openprovider/#uses) for the details.

### Is this an official Openprovider product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Openprovider. The server calls the Openprovider API with your own Openprovider access, so it sees only the data that your account can see.

### How do I connect Openprovider to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Openprovider by UsefulAPI** and the URL `https://openprovider.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Openprovider API user name** and **Openprovider API user password**. Then turn on **Openprovider by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http openprovider https://openprovider.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/openprovider/#connect).

### How do I connect Openprovider to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Openprovider by UsefulAPI** and the URL `https://openprovider.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Openprovider API user name** and **Openprovider API user password**. Then install **Openprovider by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Openprovider MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Openprovider API user name** and **Openprovider API user password**. See [Before you connect](https://usefulapi.io/openprovider/#setup) for where to find them.

### Do I put my Openprovider key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Openprovider API user name** and **Openprovider API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Openprovider credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Openprovider API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Openprovider.

### Can the AI change my Openprovider data?

All 20 Openprovider tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`openprovider_usage_status` is free). They do not change the limits of the Openprovider API, which still apply. Each subscription covers this Openprovider server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `openprovider_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `openprovider_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `openprovider_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Openprovider tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `openprovider_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Openprovider MCP server page](https://usefulapi.io/openprovider/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
