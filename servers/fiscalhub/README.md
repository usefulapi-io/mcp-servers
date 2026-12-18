# FiscalHub MCP server

> Read NF-e XML and NCM tax data, simulate totals, issue and cancel NF-e and NFC-e in FiscalHub. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FiscalHub).

- Server URL: https://fiscalhub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fiscalhub/

## Connect FiscalHub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FiscalHub by UsefulAPI, URL https://fiscalhub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FiscalHub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffiscalhub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fiscalhub https://fiscalhub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fiscalhub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FiscalHub by UsefulAPI' https://fiscalhub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fiscalhub --url https://fiscalhub.usefulapi.io/mcp`, then `codex mcp login fiscalhub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FiscalHub by UsefulAPI, URL https://fiscalhub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FiscalHub by UsefulAPI, URL https://fiscalhub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fiscalhub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FiscalHub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the FiscalHub portal under **API Keys**. A **fh_live_** key issues real documents for production companies. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What NCM code applies to a portable laptop, and what taxes apply?
- Simulate the totals of a sale of 2 items to Rio de Janeiro before I issue the NF-e.
- Get the authorized XML for this NF-e access key.
- List the invoices received against our CNPJ since the last sync.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FiscalHub server only.

## Tools (13)

### Read only (5)

- `fiscalhub_get_nfe_xml`: Get an NF-e XML. Get the authorized NF-e XML (nfe-proc: NF-e plus protocol) for an access key, fetched from the SEFAZ. Use it to recover an XML that was not stored locally.
- `fiscalhub_list_received_nfe`: List received NF-e (DFe). List NF-es and events issued against a company's CNPJ, fetched from the SEFAZ (Distribuicao DFe), in NSU order. Pass the returned ultNsu next time to get only new documents. Each document has its schema (resNFe, nfeProc or procEventoNFe).
- `fiscalhub_get_ncm`: Get an NCM code. Get the tax data of one exact NCM product code: description, IPI rate, CEST and unit of measure.
- `fiscalhub_search_ncm`: Search NCM codes. Search NCM product codes by a partial code or a description term. Use it to find the NCM for a product before issuing a document.
- `fiscalhub_simulate_nfe_totals`: Simulate NF-e totals. Simulate the tax totals of an NF-e (ICMS, IPI, PIS, COFINS, DIFAL, IBS, CBS and the invoice total) before issuing it. Nothing is issued or stored.

### Changes data (4)

- `fiscalhub_emit_nfe`: Issue an NF-e. DESTRUCTIVE: issues an NF-e (model 55) and sends it to the SEFAZ for authorization. A production company issues a legal document that the customer must cancel if it is wrong. Whether it is homologation or production depends on the company's setting in FiscalHub.
- `fiscalhub_cancel_nfe`: Cancel an NF-e. DESTRUCTIVE: cancels an authorized NF-e by its access key, with a required justification. The tax authority records the cancellation and it cannot be undone.
- `fiscalhub_emit_nfce`: Issue an NFC-e. DESTRUCTIVE: issues a consumer NFC-e (model 65) and sends it to the SEFAZ for authorization. It has the same fields as an NF-e; the API applies model 65. The company's environment (homologation or production) is set in FiscalHub.
- `fiscalhub_cancel_nfce`: Cancel an NFC-e. DESTRUCTIVE: cancels an authorized NFC-e by its access key, with a required justification. The tax authority records the cancellation and it cannot be undone.

### Your UsefulAPI plan (4)

- `fiscalhub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fiscalhub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FiscalHub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fiscalhub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FiscalHub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fiscalhub_cancel_subscription`: Cancel the paid plan. Cancel every paid FiscalHub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fiscalhub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FiscalHub in Claude or ChatGPT?

Look up the tax data for a product code. Simulate the totals of a sale before issuing. Recover an authorized NF-e XML. Check documents received against a CNPJ. Issue or cancel an NF-e or NFC-e. See [what you can do](https://usefulapi.io/fiscalhub/#uses) for the details.

### Is this an official FiscalHub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FiscalHub. The server calls the FiscalHub API with your own FiscalHub access, so it sees only the data that your account can see.

### How do I connect FiscalHub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FiscalHub by UsefulAPI** and the URL `https://fiscalhub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **FiscalHub API key**. Then turn on **FiscalHub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fiscalhub https://fiscalhub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fiscalhub/#connect).

### How do I connect FiscalHub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FiscalHub by UsefulAPI** and the URL `https://fiscalhub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **FiscalHub API key**. Then install **FiscalHub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FiscalHub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **FiscalHub API key**. See [Before you connect](https://usefulapi.io/fiscalhub/#setup) for where to find it.

### Do I put my FiscalHub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FiscalHub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FiscalHub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FiscalHub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FiscalHub.

### Can the AI change my FiscalHub data?

Yes, if you approve it. 4 of the 9 FiscalHub tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fiscalhub_usage_status` is free). They do not change the limits of the FiscalHub API, which still apply. Each subscription covers this FiscalHub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fiscalhub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fiscalhub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fiscalhub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FiscalHub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fiscalhub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FiscalHub MCP server page](https://usefulapi.io/fiscalhub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
