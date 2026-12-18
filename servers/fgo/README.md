# FGO MCP server

> Read invoice status, articles and warehouses; issue invoices and add courier tracking in FGO. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FGO).

- Server URL: https://fgo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fgo/

## Connect FGO to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FGO by UsefulAPI, URL https://fgo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FGO%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffgo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fgo https://fgo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fgo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FGO by UsefulAPI' https://fgo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fgo --url https://fgo.usefulapi.io/mcp`, then `codex mcp login fgo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FGO by UsefulAPI, URL https://fgo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FGO by UsefulAPI, URL https://fgo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fgo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company fiscal code (CUI)** and **API user Private Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in FGO → **Settings → Users**: generate an API user. Production API access needs a PRO or PREMIUM subscription. The key is used only to call the FGO API on your behalf.

## Example requests

- Show me the status of invoice 123 in series BV: is it paid?
- List the warehouses in our FGO account and the stock of article ABC-01.
- Create an invoice in series BV for Ionescu Popescu: 2 hours of consulting at 100 RON plus 21% VAT.
- Add the courier tracking number for invoice 124 in series BV.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FGO server only.

## Tools (11)

### Read only (5)

- `fgo_list_nomenclature`: List FGO reference values. List valid values for FGO fields: tara (countries), judet (counties), tva (VAT rates), banca (banks), tipincasare (payment types), tipfactura (invoice types), tipclient, valuta (currencies). Use localitati with a county code to list localities. Public GET /nomenclator/{type}; no company credentials are sent.
- `fgo_get_article`: Get an article. Get one article (product or service) by its article code. Returns the name, unit price, VAT, account code and stock. Rate limit: 1 request per 5 seconds per API user (FGO also documents 1 per 30 seconds).
- `fgo_list_warehouses`: List warehouses. List the warehouses (gestiuni) set up in the FGO account, with their codes and names. Use a code as warehouse\_code in invoice lines. Rate limit: 1 request per 5 seconds per API user.
- `fgo_get_invoice_status`: Get invoice status. Get the status of one invoice: total value and the amount already paid (collected).
- `fgo_print_invoice`: Get invoice PDF link. Generate the PDF of an existing invoice and return its download link (Link) and payment link (when FGO returns one).

### Changes data (2)

- `fgo_create_invoice`: Create and issue an invoice. Issue a new fiscal invoice in FGO. This consumes the next number of the series and creates a legal document. After an unclear failure, check the invoice in FGO first; use fgo\_get\_invoice\_status when you know its number. Take the series from FGO Settings → Serii Documente. Currency, invoice\_type and VAT rates come from fgo\_list\_nomenclature. Rate limit: 1 request per second per API user.
- `fgo_add_awb`: Add courier tracking number. Attach a courier tracking number (AWB) to an existing invoice. Attaching a number again may replace the stored one.

### Your UsefulAPI plan (4)

- `fgo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fgo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FGO tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fgo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FGO (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fgo_cancel_subscription`: Cancel the paid plan. Cancel every paid FGO subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fgo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FGO in Claude or ChatGPT?

Check whether an invoice is paid. Check an article's stock and VAT. Get the PDF link of an invoice. Issue an invoice with the correct VAT rate. Add a courier tracking number to an invoice. See [what you can do](https://usefulapi.io/fgo/#uses) for the details.

### Is this an official FGO product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FGO. The server calls the FGO API with your own FGO access, so it sees only the data that your account can see.

### How do I connect FGO to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FGO by UsefulAPI** and the URL `https://fgo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Company fiscal code (CUI)** and **API user Private Key**. Then turn on **FGO by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fgo https://fgo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fgo/#connect).

### How do I connect FGO to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FGO by UsefulAPI** and the URL `https://fgo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Company fiscal code (CUI)** and **API user Private Key**. Then install **FGO by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FGO MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Company fiscal code (CUI)** and **API user Private Key**. See [Before you connect](https://usefulapi.io/fgo/#setup) for where to find them.

### Do I put my FGO key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company fiscal code (CUI)** and **API user Private Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FGO credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FGO API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FGO.

### Can the AI change my FGO data?

Yes, if you approve it. 2 of the 7 FGO tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fgo_usage_status` is free). They do not change the limits of the FGO API, which still apply. Each subscription covers this FGO server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fgo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fgo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fgo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FGO tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fgo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FGO MCP server page](https://usefulapi.io/fgo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
