# NFe.io MCP server

> Look up CNPJ and CEP data, check NF-e, list, issue or cancel service invoices in NFe.io. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NFe.io).

- Server URL: https://nfe-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nfe-io/

## Connect NFe.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NFe.io by UsefulAPI, URL https://nfe-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NFe.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnfe-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nfe-io https://nfe-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nfe-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NFe.io by UsefulAPI' https://nfe-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nfe-io --url https://nfe-io.usefulapi.io/mcp`, then `codex mcp login nfe-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NFe.io by UsefulAPI, URL https://nfe-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NFe.io by UsefulAPI, URL https://nfe-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nfe-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NFe.io** credentials. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both keys in the NFe.io dashboard under **API keys**. Keys are sent only to NFe.io, in the Authorization header, and never shown to anyone.

## Example requests

- Look up the company with CNPJ 11.222.333/0001-81 and tell me its status and address.
- Which postal code is Avenida Paulista in São Paulo, and what is its city code?
- List the service invoices we issued in October and show any that were cancelled.
- Check the NF-e with this 44-digit access key at SEFAZ and summarize its items and total.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this NFe.io server only.

## Tools (15)

### Read only (9)

- `nfeio_lookup_cnpj`: Look up a CNPJ. Look up a Brazilian company (CNPJ): legal name, trade name, status, main activity and address, from the Receita Federal data. Data key.
- `nfeio_lookup_state_tax`: Look up state tax registration. Look up the state tax registration (Inscrição Estadual) of a CNPJ in one state. Data key.
- `nfeio_lookup_cep`: Look up a postal code (CEP). Look up a Brazilian postal code (CEP): street, district, city, state and IBGE city code. Data key.
- `nfeio_get_product_invoice`: Get an NF-e from SEFAZ by access key. Query a product invoice (NF-e) by its 44-digit access key, directly at SEFAZ: issuer, items, totals and status. Data key.
- `nfeio_list_companies`: List companies. List the active companies (issuers) of this NFe.io account, with their ids and tax numbers. Invoice key.
- `nfeio_get_company`: Get a company. Get one company by its NFe.io id or its CNPJ, with registration, municipal tax number and certificate status. Invoice key.
- `nfeio_list_service_invoices`: List service invoices (NFS-e). List the service invoices (NFS-e) of one company, optionally by issue or creation date range. Invoice key.
- `nfeio_get_service_invoice`: Get a service invoice (NFS-e). Get one service invoice (NFS-e) by its NFe.io id: status, number, verification code, amounts and borrower. Invoice key.
- `nfeio_get_service_invoice_by_external_id`: Get a service invoice by your external id. Get one service invoice (NFS-e) by the externalId you sent when issuing it. Invoice key.

### Changes data (2)

- `nfeio_issue_service_invoice`: Issue a service invoice (NFS-e). WRITE, creates a legal service invoice (NFS-e) in the city's tax system for the company. Use only when the user asked to issue it. The call is asynchronous: NFe.io answers 202 and the invoice status becomes final later (check with nfeio\_get\_service\_invoice or nfeio\_get\_service\_invoice\_by\_external\_id). Invoice key.
- `nfeio_cancel_service_invoice`: Cancel a service invoice (NFS-e). WRITE, DESTRUCTIVE, cancels a service invoice (NFS-e) at the city's tax system. This cannot be undone and may have tax effects. Use only when the user asked to cancel that invoice. Invoice key.

### Your UsefulAPI plan (4)

- `nfeio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nfeio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NFe.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nfeio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NFe.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nfeio_cancel_subscription`: Cancel the paid plan. Cancel every paid NFe.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nfeio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NFe.io in Claude or ChatGPT?

Look up a company by CNPJ. Find the address for a postal code. Check an NF-e at SEFAZ. List companies and service invoices. Issue a service invoice (NFS-e). Cancel a service invoice (NFS-e). See [what you can do](https://usefulapi.io/nfe-io/#uses) for the details.

### Is this an official NFe.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NFe.io. The server calls the NFe.io API with your own NFe.io access, so it sees only the data that your account can see.

### How do I connect NFe.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NFe.io by UsefulAPI** and the URL `https://nfe-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **NFe.io** credentials. Then turn on **NFe.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nfe-io https://nfe-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nfe-io/#connect).

### How do I connect NFe.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NFe.io by UsefulAPI** and the URL `https://nfe-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **NFe.io** credentials. Then install **NFe.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NFe.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **NFe.io** credentials. See [Before you connect](https://usefulapi.io/nfe-io/#setup) for where to find it.

### Do I put my NFe.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NFe.io** credentials. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NFe.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NFe.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NFe.io.

### Can the AI change my NFe.io data?

Yes, if you approve it. 2 of the 11 NFe.io tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nfeio_usage_status` is free). They do not change the limits of the NFe.io API, which still apply. Each subscription covers this NFe.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nfeio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nfeio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nfeio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NFe.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nfeio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NFe.io MCP server page](https://usefulapi.io/nfe-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
