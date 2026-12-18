# ABRA Flexi MCP server

> Accounting, contacts, stock and draft-checked invoice creation. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ABRA Flexi).

- Server URL: https://abra-flexi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/abra-flexi/

## Connect ABRA Flexi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ABRA Flexi by UsefulAPI, URL https://abra-flexi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ABRA%20Flexi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fabra-flexi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http abra-flexi https://abra-flexi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install abra-flexi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ABRA Flexi by UsefulAPI' https://abra-flexi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add abra-flexi --url https://abra-flexi.usefulapi.io/mcp`, then `codex mcp login abra-flexi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ABRA Flexi by UsefulAPI, URL https://abra-flexi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ABRA Flexi by UsefulAPI, URL https://abra-flexi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://abra-flexi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ABRA Flexi Cloud instance**, **Company id**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The instance is the first part of your cloud address (`https://**yourname**.flexibee.eu`); the company id is the part after `/c/` (for example `https://yourname.flexibee.eu/c/**acme_s_r_o_**`). Create a dedicated user for this connection in ABRA Flexi (as ABRA recommends for every integration); the **Přístup k API** service must be active (Nastavení → Licence a předplatné). Only ABRA Flexi Cloud instances on flexibee.eu are supported. Use a dedicated REST API user restricted to this company and the permissions you need. Requested accounting, customer, stock and bank data passes to your chosen AI client and its LLM provider. Three write tools create or update contacts and create issued invoices; an invoice may be booked or affect stock according to its document type. Use dry_run to validate before saving. This server does not send invoices, execute payments or delete records. Disable this API user or change its password in Flexi to stop vendor access. Billing follows the verified instance/company and survives password rotation. Your vendor API quota and possible overage fees still apply.

## Example requests

- Which of my issued invoices are overdue, and for which customers?
- Show the bank movements of this month and match them to open invoices by variable symbol.
- Which products have 5 or fewer units left in stock?
- Create a new customer entry for Acme s.r.o. in Brno.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per cloud instance and company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per cloud instance and company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per cloud instance and company, 1,000,000 tool calls / month

Each paid plan covers this ABRA Flexi server only.

## Tools (23)

### Read only (16)

- `abraflexi_get_company`: Get the company. Show the ABRA Flexi company the login points to (name, company id, state). Use it to check the connection.
- `abraflexi_list_evidences`: List evidences. List the evidences (tables) of the company with their Czech path and name, for example faktura-vydana = issued invoices, adresar = address book, cenik = price list. Use a path from here as 'evidence' in abraflexi\_list\_records / abraflexi\_get\_record (only business evidences are readable there).
- `abraflexi_list_issued_invoices`: List issued invoices (sales invoices to customers). List issued invoices (sales invoices to customers), newest first by default, filtered by payment status, customer/supplier code, dates or text. Money fields: sumCelkem = total, zbyvaUhradit = still to pay (in the company currency), the \*Men fields are in the document currency. Returns total, next\_start for paging. Pass 'fields' for other properties.
- `abraflexi_get_issued_invoice`: Get an issued invoice. Get one issued invoice with all its fields and its line items. Pass the numeric id (from the list) or an identifier such as code:\<number\>.
- `abraflexi_list_received_invoices`: List received invoices (bills from suppliers). List received invoices (bills from suppliers), newest first by default, filtered by payment status, customer/supplier code, dates or text. Money fields: sumCelkem = total, zbyvaUhradit = still to pay (in the company currency), the \*Men fields are in the document currency. Returns total, next\_start for paging. Pass 'fields' for other properties.
- `abraflexi_get_received_invoice`: Get an received invoice. Get one received invoice with all its fields and its line items. Pass the numeric id (from the list) or an identifier such as code:\<number\>.
- `abraflexi_list_contacts`: List or search contacts. List or search the address book (adresar): customers and suppliers with code (kod), name, company id (ic), VAT id (dic), e-mail, phone and address. The code from here identifies the customer in invoices.
- `abraflexi_get_contact`: Get a contact. Get one address-book entry with all its fields. Pass the numeric id (from abraflexi\_list\_contacts) or code:\<kod\>.
- `abraflexi_list_products`: List or search products. List or search the price list (cenik): products and services with code, name, EAN, prices (without and with VAT), purchase price and whether they are stocked.
- `abraflexi_list_stock_cards`: List stock cards. List stock cards (skladova-karta): the quantity on hand (stavMJ), reserved (rezervMJ) and available (dostupMj) per product and warehouse, with min/max limits and average price.
- `abraflexi_list_stock_movements`: List stock movements. List stock movements (skladovy-pohyb: receipts, issues, transfers), newest first by default, filtered by warehouse or dates.
- `abraflexi_list_bank_movements`: List bank movements. List bank movements (banka: bank statement lines, incoming and outgoing payments), newest first by default, filtered by dates, bank account, variable symbol or text. sumCelkem is the amount; typPohybuK says incoming or outgoing.
- `abraflexi_list_cash_movements`: List cash movements. List cash desk movements (pokladni-pohyb: cash receipts and payouts), newest first by default, filtered by dates, cash desk, variable symbol or text. sumCelkem is the amount; typPohybuK says incoming or outgoing.
- `abraflexi_list_orders`: List orders. List orders: direction 'received' = customer orders (objednavka-prijata, default), 'issued' = purchase orders to suppliers (objednavka-vydana). Newest first by default.
- `abraflexi_list_records`: List records of an evidence. List records of any business evidence (invoice types, bank accounts, warehouses, cost centres, currencies, ledger entries, price-list items, ...) with an optional filter in ABRA Flexi's filter language, for example filter "zbyvaUhradit \> 0 and datSplat \< now()" or "kod = 'ABC'". Operators: = \<\> \< \<= \> \>= like, like similar (ignores diacritics), begins, ends, between, in, and, or, not; dates as 2026-01-31. Without 'fields' the vendor's summary fields are returned.
- `abraflexi_get_record`: Get a record of an evidence. Get one record of any business evidence with all its fields (detail full), by numeric id or identifier such as code:ABC. Field names are the vendor's Czech property names.

### Changes data (3)

- `abraflexi_create_contact`: Create a contact. WRITE: create a new address-book entry (customer or supplier) in ABRA Flexi. It only adds a record; nothing is sent. Use dry\_run first to see the result without saving. Check abraflexi\_list\_contacts first so you do not create a duplicate.
- `abraflexi_update_contact`: Update a contact. WRITE: change fields of an existing address-book entry (only the fields you pass are changed). The entry must exist (a wrong id is an error, nothing is created). This overwrites the current values. Use dry\_run first to check.
- `abraflexi_create_issued_invoice`: Create an issued invoice. WRITE: create an issued invoice (faktura-vydana) with line items in ABRA Flexi. The invoice is saved as a normal document with the next number of its series, and ABRA Flexi may account it automatically according to the settings of the chosen invoice type; this tool does NOT send it, mark it paid or e-mail it. Use dry\_run first to see the computed totals and validation errors without saving. Find document\_type\_code with abraflexi\_list\_records (evidence typ-faktury-vydane) and customer\_code with abraflexi\_list\_contacts.

### Your UsefulAPI plan (4)

- `abraflexi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `abraflexi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ABRA Flexi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `abraflexi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ABRA Flexi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `abraflexi_cancel_subscription`: Cancel the paid plan. Cancel every paid ABRA Flexi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run abraflexi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ABRA Flexi in Claude or ChatGPT?

Review issued and received invoices. Check stock and pricing. Review bank and cash movements. Prepare an issued invoice. See [what you can do](https://usefulapi.io/abra-flexi/#uses) for the details.

### Is this an official ABRA Flexi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ABRA Flexi. The server calls the ABRA Flexi API with your own ABRA Flexi access, so it sees only the data that your account can see.

### How do I connect ABRA Flexi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ABRA Flexi by UsefulAPI** and the URL `https://abra-flexi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ABRA Flexi Cloud instance**, **Company id**, **API user name** and **API user password**. Then turn on **ABRA Flexi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http abra-flexi https://abra-flexi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/abra-flexi/#connect).

### How do I connect ABRA Flexi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ABRA Flexi by UsefulAPI** and the URL `https://abra-flexi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ABRA Flexi Cloud instance**, **Company id**, **API user name** and **API user password**. Then install **ABRA Flexi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ABRA Flexi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ABRA Flexi Cloud instance**, **Company id**, **API user name** and **API user password**. See [Before you connect](https://usefulapi.io/abra-flexi/#setup) for where to find them.

### Do I put my ABRA Flexi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ABRA Flexi Cloud instance**, **Company id**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ABRA Flexi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ABRA Flexi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ABRA Flexi.

### Can the AI change my ABRA Flexi data?

Yes, if you approve it. 3 of the 19 ABRA Flexi tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`abraflexi_usage_status` is free). They do not change the limits of the ABRA Flexi API, which still apply. Each subscription covers this ABRA Flexi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `abraflexi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `abraflexi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `abraflexi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ABRA Flexi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `abraflexi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ABRA Flexi MCP server page](https://usefulapi.io/abra-flexi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
