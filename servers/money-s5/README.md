# Money S3 MCP server

> Read invoices, receivables, stock and bank documents; add address-book entries in Money S3. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Money S3).

- Server URL: https://money-s5.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/money-s5/

## Connect Money S3 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Money S3 by UsefulAPI, URL https://money-s5.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Money%20S3%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmoney-s5.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http money-s5 https://money-s5.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install money-s5@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Money S3 by UsefulAPI' https://money-s5.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add money-s5 --url https://money-s5.usefulapi.io/mcp`, then `codex mcp login money-s5`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Money S3 by UsefulAPI, URL https://money-s5.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Money S3 by UsefulAPI, URL https://money-s5.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://money-s5.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Money S3 API domain**, **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Money S3 → **Tools → S3Api → API keys** (the API module must be bought). Create one key for this connection. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customers owe us money, and how long have their invoices been overdue?
- List the invoices we issued in November and their remaining amounts.
- Show the stock level of the item with PLU 1001 in our warehouse.
- Add the new customer Acme s.r.o. with its company ID to the address book.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Money S3 server only.

## Tools (18)

### Read only (13)

- `moneys5_list_agendas`: List agendas. List the agendas (company files) that the API key can see, with their GUIDs. Use a GUID as the agenda for the other tools. No agenda is needed for this call.
- `moneys5_list_issued_invoices`: List issued invoices. List issued invoices (vydané faktury) of the agenda. Filter by issue date range or document number. Read only.
- `moneys5_get_issued_invoice`: Get issued invoice. Get one issued invoice by its document number: header and line items. Give year when the number repeats across accounting years. Long invoices come in parts: use next\_item\_skip. Read only.
- `moneys5_list_received_invoices`: List received invoices. List received invoices (přijaté faktury, supplier invoices) of the agenda. Filter by issue date range. Read only.
- `moneys5_list_receivables`: List receivables. List receivables (pohledávky: what customers owe the agenda). Set open\_only to see only amounts still unpaid. Read only.
- `moneys5_list_liabilities`: List liabilities. List liabilities (závazky: what the agenda owes suppliers). Set open\_only to see only amounts still unpaid. Read only.
- `moneys5_list_companies`: List companies. List the address book (adresář): customers and suppliers, with identification numbers and contact fields. Read only.
- `moneys5_list_articles`: List stock cards. List article stock cards (skladové karty): codes, names, units and VAT rates. Read only.
- `moneys5_list_warehouse_stocks`: List warehouse stock levels. List stock levels per warehouse item: quantity in stock, reserved, ordered and purchase price. Filter by PLU code. Read only.
- `moneys5_list_bank_statements`: List bank documents. List bank documents (bankovní doklady: bank payments in and out) by issue date range. Read only.
- `moneys5_list_cash_vouchers`: List cash vouchers. List cash vouchers (pokladní doklady: cash in and out) by issue date range. Read only.
- `moneys5_get_import_status`: Get import status. Check a queued write (the GUID returned by a create tool): state, message and whether Money S3 accepted it. Read only.
- `moneys5_receivables_aging_report`: Receivables aging report. Aging report of what customers still owe: open issued invoices per partner, in home-currency cents, using the CURRENT open balances. Credit notes, cancelled and deleted invoices are left out. Buckets: not yet due, 1-30, 31-60, 61-90, over 90 days past the due date, and no\_due\_date. Partners are matched by identification number (IČO). Reads up to 2000 open invoices; complete is false when more exist. Rows are sorted by the money owed, most first. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (1)

- `moneys5_create_company`: Create company. Create one address-book entry (customer or supplier). The write is queued in Money S3 (import queue); check it with moneys5\_get\_import\_status using the returned GUID. Creates a new entry each call.

### Your UsefulAPI plan (4)

- `moneys5_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `moneys5_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Money S3 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `moneys5_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Money S3 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `moneys5_cancel_subscription`: Cancel the paid plan. Cancel every paid Money S3 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run moneys5\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Money S3 in Claude or ChatGPT?

Chase overdue customer payments. Review issued invoices and their items. Check supplier invoices and what you owe. Check stock levels by PLU code. Review bank and cash payments. Add a new customer to the address book. See [what you can do](https://usefulapi.io/money-s5/#uses) for the details.

### Is this an official Money S3 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Money S3. The server calls the Money S3 API with your own Money S3 access, so it sees only the data that your account can see.

### How do I connect Money S3 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Money S3 by UsefulAPI** and the URL `https://money-s5.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Money S3 API domain**, **Client ID** and **Client Secret**. Then turn on **Money S3 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http money-s5 https://money-s5.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/money-s5/#connect).

### How do I connect Money S3 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Money S3 by UsefulAPI** and the URL `https://money-s5.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Money S3 API domain**, **Client ID** and **Client Secret**. Then install **Money S3 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Money S3 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Money S3 API domain**, **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/money-s5/#setup) for where to find them.

### Do I put my Money S3 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Money S3 API domain**, **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Money S3 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Money S3 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Money S3.

### Can the AI change my Money S3 data?

Yes, if you approve it. 1 of the 14 Money S3 tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`moneys5_usage_status` is free). They do not change the limits of the Money S3 API, which still apply. Each subscription covers this Money S3 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `moneys5_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `moneys5_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `moneys5_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Money S3 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `moneys5_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Money S3 MCP server page](https://usefulapi.io/money-s5/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
