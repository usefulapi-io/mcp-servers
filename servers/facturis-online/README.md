# Facturis Online MCP server

> Read invoices, clients, products and stock; create clients and invoices in Facturis Online. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Facturis Online).

- Server URL: https://facturis-online.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/facturis-online/

## Connect Facturis Online to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Facturis Online by UsefulAPI, URL https://facturis-online.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Facturis%20Online%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffacturis-online.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http facturis-online https://facturis-online.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install facturis-online@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Facturis Online by UsefulAPI' https://facturis-online.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add facturis-online --url https://facturis-online.usefulapi.io/mcp`, then `codex mcp login facturis-online`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Facturis Online by UsefulAPI, URL https://facturis-online.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Facturis Online by UsefulAPI, URL https://facturis-online.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://facturis-online.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **APIkey (from Facturis Online)**, **Facturis user name**, **Facturis password** and **Company fiscal code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The APIkey is the authorization key Facturis Online gives your account for the API. Your details are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- List the invoices issued from 01-11-2026 to 10-11-2026 and their totals.
- Create a client named Example SRL with fiscal code RO12345678 and registration number J40/1234/2020.
- Create an invoice for Example SRL: 10 units of consulting at 100 RON each, 19% VAT, issued today.
- How much stock is left of the product with EAN 5941234567890 in the main warehouse?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Facturis Online server only.

## Tools (10)

### Read only (4)

- `facturisonline_list_products`: List products. List products from the Facturis product catalogue (Nomenclatorul de Produse). With no filter it returns all products. To find one product, give both search\_field (for example prod\_cod for the EAN barcode, or prod\_sku) and search\_value. API: POST met=Produse act=Get.
- `facturisonline_get_stock`: Get stock levels. Get the stock card for a warehouse (gestiune) at a location (punct de lucru), as Facturis returns it. Both names must match the names set in the account, for example SEDIUL SOCIAL and gestiune principala. API: POST met=Stoc act=Get.
- `facturisonline_list_clients`: List clients. List the clients (Clienti) of the company: name, fiscal code, registration number, address, phone and id. The API returns all clients in one reply, so large accounts give a long reply. API: POST met=Clienti act=Get.
- `facturisonline_list_invoices`: List invoices. List the invoices issued in a date range, as Facturis returns them. Dates use dd-mm-yyyy. API: POST met=Facturi act=Get with date\_start and date\_stop.

### Changes data (2)

- `facturisonline_create_client`: Create a client. Create a client in the Facturis client list. Facturis rejects a client that already exists with the same name, fiscal code and registration number, so a repeat call does not add a second client. The required fields depend on the account settings; Facturis names a missing field in its error. API: POST met=Clienti act=Ins.
- `facturisonline_create_invoice`: Create an invoice. Create a live invoice in the customer's Facturis account. Facturis numbers it (series and number are automatic) and sets it to status Emisa (issued). Each line's totals are computed here from the net unit price, quantity and VAT rate. The call is sent once and is not retried. API: POST met=Facturi act=Ins.

### Your UsefulAPI plan (4)

- `facturisonline_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `facturisonline_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Facturis Online tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `facturisonline_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Facturis Online (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `facturisonline_cancel_subscription`: Cancel the paid plan. Cancel every paid Facturis Online subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run facturisonline\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Facturis Online in Claude or ChatGPT?

List invoices for a period. Check stock of a product. Add a client before invoicing. Create an invoice for a client. See [what you can do](https://usefulapi.io/facturis-online/#uses) for the details.

### Is this an official Facturis Online product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Facturis Online. The server calls the Facturis Online API with your own Facturis Online access, so it sees only the data that your account can see.

### How do I connect Facturis Online to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Facturis Online by UsefulAPI** and the URL `https://facturis-online.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **APIkey (from Facturis Online)**, **Facturis user name**, **Facturis password** and **Company fiscal code**. Then turn on **Facturis Online by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http facturis-online https://facturis-online.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/facturis-online/#connect).

### How do I connect Facturis Online to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Facturis Online by UsefulAPI** and the URL `https://facturis-online.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **APIkey (from Facturis Online)**, **Facturis user name**, **Facturis password** and **Company fiscal code**. Then install **Facturis Online by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Facturis Online MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **APIkey (from Facturis Online)**, **Facturis user name**, **Facturis password** and **Company fiscal code**. See [Before you connect](https://usefulapi.io/facturis-online/#setup) for where to find them.

### Do I put my Facturis Online key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **APIkey (from Facturis Online)**, **Facturis user name**, **Facturis password** and **Company fiscal code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Facturis Online credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Facturis Online API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Facturis Online.

### Can the AI change my Facturis Online data?

Yes, if you approve it. 2 of the 6 Facturis Online tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`facturisonline_usage_status` is free). They do not change the limits of the Facturis Online API, which still apply. Each subscription covers this Facturis Online server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `facturisonline_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `facturisonline_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `facturisonline_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Facturis Online tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `facturisonline_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Facturis Online MCP server page](https://usefulapi.io/facturis-online/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
