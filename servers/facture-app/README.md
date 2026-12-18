# Facture App MCP server

> Stamp, cancel and list CFDI invoices, and manage clients and products in Facture App. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Facture App).

- Server URL: https://facture-app.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/facture-app/

## Connect Facture App to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Facture App by UsefulAPI, URL https://facture-app.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Facture%20App%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffacture-app.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http facture-app https://facture-app.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install facture-app@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Facture App by UsefulAPI' https://facture-app.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add facture-app --url https://facture-app.usefulapi.io/mcp`, then `codex mcp login facture-app`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Facture App by UsefulAPI, URL https://facture-app.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Facture App by UsefulAPI, URL https://facture-app.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://facture-app.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Facture App app's client ID and secret, then sign in with your Facture App account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the application in Facture under **Administración \> Configuración \> Aplicaciones**. Enter the redirect URI **https://facture-app.usefulapi.io/callback**, then enter the application's client ID and client secret on the login page. The secret is stored encrypted and is used only to sign you in and refresh your Facture access. Stamping needs credits or a plan that includes the API in your Facture account.

This server reads your issuers, branches, clients, products, invoices and their status. It can create clients and products, stamp invoices and cancel them when you ask it to. Stamping and cancelling are real tax actions with the SAT and use your Facture credits. Passwords, CSD and FIEL files are never requested or stored: you keep them in Facture. You can revoke access any time in Facture.

## Example requests

- List the clients in my Facture account.
- Create a product called consulting, 1500 pesos plus IVA.
- Show the invoices issued this period and which ones are cancelled.
- Stamp the invoice I prepared for this client from branch 17694.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Facture App server only.

## Tools (14)

### Read only (6)

- `facture_list_issuers`: List issuers. List the issuers (emisores: the taxpayers that can stamp invoices) on this Facture account, with their RFC. Use an RFC to filter branches.
- `facture_list_branches`: List branches. List the branches (sucursales) that can stamp invoices. Each branch id is the branch\_id that facture\_stamp\_invoice needs. Pass issuer\_rfc to show only one issuer's branches.
- `facture_list_clients`: List clients. List the clients (receptores) in the account catalog: name, RFC, tax regime and address.
- `facture_list_products`: List products and services. List the products and services (conceptos) in the account catalog, with their unit prices and SAT keys.
- `facture_list_invoices`: List invoices. List the invoices (comprobantes) issued from this account: folio, series, total, receiver and cancelled flag.
- `facture_get_invoice`: Get an invoice. Get one stamped invoice by its fiscal UUID: date, type, folio, currency, cancelled flag and totals.

### Changes data (4)

- `facture_create_client`: Create a client. Create a client (receptor) in the account catalog. The SAT requires the RFC, tax regime, CFDI use and a fiscal address. Creates a record only; it stamps nothing.
- `facture_create_product`: Create a product or service. Create a product or service (concepto) in the account catalog with a unit price in MXN and one IVA rate. Creates a record only; it stamps nothing.
- `facture_stamp_invoice`: Stamp an invoice. Stamp (timbrar) one CFDI invoice from a Facture JSON document, through the given branch. This issues a real tax invoice with the SAT and uses Facture credits: call it only after the user confirms every field. The stamped XML is left out of the reply; get it from Facture.
- `facture_cancel_invoice`: Cancel an invoice. Cancel (cancelar) one stamped invoice with the SAT. Reason 01 means an error with a replacement invoice: it needs replacement\_uuid. Reasons 02 to 04 need no replacement. Cancelling can need the receiver's approval; the reply says so.

### Your UsefulAPI plan (4)

- `facture_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `facture_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Facture App tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `facture_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Facture App (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `facture_cancel_subscription`: Cancel the paid plan. Cancel every paid Facture App subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run facture\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Facture App in Claude or ChatGPT?

Check the issuers and branches before you stamp. Review the invoices issued this period. Look up clients and products in the catalog. Add a client or a product to the catalog. Stamp an invoice after the user confirms every field. Cancel a stamped invoice with the SAT. See [what you can do](https://usefulapi.io/facture-app/#uses) for the details.

### Is this an official Facture App product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Facture App. The server calls the Facture App API with your own Facture App access, so it sees only the data that your account can see.

### How do I connect Facture App to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Facture App by UsefulAPI** and the URL `https://facture-app.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Facture App** app's client ID and secret, then sign in and approve the access. Then turn on **Facture App by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http facture-app https://facture-app.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/facture-app/#connect).

### How do I connect Facture App to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Facture App by UsefulAPI** and the URL `https://facture-app.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Facture App** app's client ID and secret, then sign in and approve the access. Then install **Facture App by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Facture App MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Facture App API app (see [Before you connect](https://usefulapi.io/facture-app/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Facture App account with API access and your own Facture App API app (its client ID and secret). See [Before you connect](https://usefulapi.io/facture-app/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Facture App app's client ID and secret, then sign in with your Facture App account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Facture App credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Facture App API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Facture App at any time.

### Can the AI change my Facture App data?

Yes, if you approve it. 4 of the 10 Facture App tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`facture_usage_status` is free). They do not change the limits of the Facture App API, which still apply. Each subscription covers this Facture App server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `facture_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `facture_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `facture_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Facture App tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `facture_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Facture App MCP server page](https://usefulapi.io/facture-app/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
