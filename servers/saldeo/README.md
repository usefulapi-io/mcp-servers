# Saldeo MCP server

> Read SaldeoSMART companies, contractors, documents, invoices, bank statements and employees. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Saldeo).

- Server URL: https://saldeo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/saldeo/

## Connect Saldeo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Saldeo by UsefulAPI, URL https://saldeo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Saldeo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsaldeo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http saldeo https://saldeo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install saldeo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Saldeo by UsefulAPI' https://saldeo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add saldeo --url https://saldeo.usefulapi.io/mcp`, then `codex mcp login saldeo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Saldeo by UsefulAPI, URL https://saldeo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Saldeo by UsefulAPI, URL https://saldeo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://saldeo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SaldeoSMART username** and **Saldeo API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Saldeo API access is for **office accounts** (all accounting-office packages, and company packages Specjalista / Ekspert). Sign in to SaldeoSMART, open **Konfiguracja → Konto → API** and generate or copy the token. The username is the login of that same user. The token only signs requests and is never shown to anyone; for a client, create a separate user for them in the office account ([Saldeo help](https://pomoc.saldeosmart.pl/hc/pl/articles/30603709166237)).

## Example requests

- List the companies in our SaldeoSMART office account.
- Show the documents of company X that were sent for export.
- Which cost invoices are in the October 2026 folder of this company?
- Find the document with number FV/101/2026 and show its contractor and amounts.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Saldeo user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Saldeo user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Saldeo user, 1,000,000 tool calls / month

Each paid plan covers this Saldeo server only.

## Tools (14)

### Read only (10)

- `saldeo_list_companies`: List companies. List the companies (clients) the Saldeo user can see: COMPANY\_PROGRAM\_ID (needed by every other tool), COMPANY\_ID, names, VAT number, address, bank accounts. Start here.
- `saldeo_list_contractors`: List contractors. List the contractors (suppliers and customers) of one company: names, VAT number (NIP), address, bank accounts, e-mails, payment days.
- `saldeo_search_documents`: Search documents. Find documents of one company by field (at least one of document\_id, number, nip, guid; several are combined with AND). Returns the matching documents. Saldeo: POST /api/xml/3.1/document/search (policy BY\_FIELDS).
- `saldeo_list_document_ids`: List document ids. List the ids of all documents of one company in one month folder, grouped by type (contracts, cost/sale/internal/material invoices, orders, writings, other). Feed the ids to saldeo\_get\_documents\_by\_ids.
- `saldeo_get_documents_by_ids`: Get documents by id. Get full documents of one company by id, per type (use the groups from saldeo\_list\_document\_ids; at most 200 ids per call).
- `saldeo_list_invoices`: List invoices. List the sales invoices of one company that were marked for export in Saldeo (policy SALDEO): number, dates, contractor, line items, amounts.
- `saldeo_list_invoice_ids`: List invoice ids. List the ids of the invoices (invoices, corrective invoices, pre-invoices, corrective pre-invoices) of one company in one month folder. Feed them to saldeo\_get\_invoices\_by\_ids.
- `saldeo_get_invoices_by_ids`: Get invoices by id. Get full invoices of one company by id (ids from saldeo\_list\_invoice\_ids; at most 200 per call).
- `saldeo_list_bank_statements`: List bank statements. List the bank statements of one company that were marked for export in Saldeo (policy SALDEO), with their entries, contractors and links.
- `saldeo_list_employees`: List employees. List the employees of one company (personnel module): names, acronym and HR master data. Contains personal data.

### Your UsefulAPI plan (4)

- `saldeo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `saldeo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Saldeo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `saldeo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Saldeo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `saldeo_cancel_subscription`: Cancel the paid plan. Cancel every paid Saldeo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run saldeo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Saldeo in Claude or ChatGPT?

Find a company and its contractors. Review documents from a monthly folder. Find a document by number or VAT number. Review sales invoices marked for export. Inspect bank statement entries. See [what you can do](https://usefulapi.io/saldeo/#uses) for the details.

### Is this an official Saldeo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Saldeo. The server calls the Saldeo API with your own Saldeo access, so it sees only the data that your account can see.

### How do I connect Saldeo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Saldeo by UsefulAPI** and the URL `https://saldeo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SaldeoSMART username** and **Saldeo API token**. Then turn on **Saldeo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http saldeo https://saldeo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/saldeo/#connect).

### How do I connect Saldeo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Saldeo by UsefulAPI** and the URL `https://saldeo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SaldeoSMART username** and **Saldeo API token**. Then install **Saldeo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Saldeo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SaldeoSMART username** and **Saldeo API token**. See [Before you connect](https://usefulapi.io/saldeo/#setup) for where to find them.

### Do I put my Saldeo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SaldeoSMART username** and **Saldeo API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Saldeo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Saldeo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Saldeo.

### Can the AI change my Saldeo data?

All 10 Saldeo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`saldeo_usage_status` is free). They do not change the limits of the Saldeo API, which still apply. Each subscription covers this Saldeo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `saldeo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `saldeo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `saldeo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Saldeo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `saldeo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Saldeo MCP server page](https://usefulapi.io/saldeo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
