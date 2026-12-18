# FlowAccount MCP server

> Read invoices, receipts, expenses and contacts; create and update contacts in FlowAccount. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FlowAccount).

- Server URL: https://flowaccount.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/flowaccount/

## Connect FlowAccount to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FlowAccount by UsefulAPI, URL https://flowaccount.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FlowAccount%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fflowaccount.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http flowaccount https://flowaccount.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install flowaccount@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FlowAccount by UsefulAPI' https://flowaccount.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add flowaccount --url https://flowaccount.usefulapi.io/mcp`, then `codex mcp login flowaccount`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FlowAccount by UsefulAPI, URL https://flowaccount.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FlowAccount by UsefulAPI, URL https://flowaccount.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://flowaccount.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

FlowAccount issues the client ID and client secret when your company gets OpenAPI access ([request OpenAPI access](https://form.flowaccount.com/request-openapi)). They are used only to call the FlowAccount API on your behalf and are never shown to anyone.

## Example requests

- Which invoices are still unpaid, and who owes us the most?
- List this month's receipts and their totals.
- Find the contact for Acme Co and show their tax id.
- Create a new supplier contact called Blue Harbor Supplies.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FlowAccount server only.

## Tools (27)

### Read only (21)

- `flowaccount_get_company_info`: Get company information. Read the business profile of the connected FlowAccount company: name, tax id, address and VAT status. Good first call to confirm which company this connection reads.
- `flowaccount_list_quotations`: List quotations. List quotation (QT) documents with paging and date filters. Use an id from a result with flowaccount\_get\_quotation.
- `flowaccount_list_billing_notes`: List billing notes. List billing note (BL) documents with paging and date filters.
- `flowaccount_list_tax_invoices`: List tax invoices. List tax invoice (INV) documents with paging and date filters. Use an id from a result with flowaccount\_get\_tax\_invoice.
- `flowaccount_list_receipts`: List receipts. List receipt (RE) documents with paging and date filters. Use an id from a result with flowaccount\_get\_receipt.
- `flowaccount_list_cash_invoices`: List cash invoices. List cash invoice (CA) documents with paging and date filters.
- `flowaccount_list_purchase_orders`: List purchase orders. List purchase order (PO) documents with paging and date filters.
- `flowaccount_list_receiving_inventory`: List receiving inventory. List receiving inventory (RI) documents with paging and date filters.
- `flowaccount_list_expenses`: List expenses. List expense documents with paging and date filters. Use an id from a result with flowaccount\_get\_expense.
- `flowaccount_list_withholding_taxes`: List withholding taxes. List withholding tax documents with paging and date filters.
- `flowaccount_get_quotation`: Get a quotation. Get one quotation document, with its items and totals, by id.
- `flowaccount_get_tax_invoice`: Get a tax invoice. Get one tax invoice document, with its items and totals, by id.
- `flowaccount_get_receipt`: Get a receipt. Get one receipt document, with its items and totals, by id.
- `flowaccount_get_expense`: Get an expense. Get one expense document, with its items and totals, by id.
- `flowaccount_list_expense_categories`: List expense categories. List the expense categories of the company: business categories or accounting categories (choose one). Use them when you create or review expense documents.
- `flowaccount_list_contacts`: List contacts. List customers, suppliers and other contacts with paging and search. Use the id with flowaccount\_get\_contact.
- `flowaccount_get_contact`: Get a contact. Get one contact (customer or supplier) by id, with its tax id, address and bank details.
- `flowaccount_list_products`: List products. List products and services with paging and search.
- `flowaccount_list_product_masters`: List product masters. List the product catalogue entries (service, non-inventory and inventory items) with paging and search.
- `flowaccount_list_chart_of_accounts`: List chart of accounts. List the accounts of the company's chart of accounts. Use them to read ledger structure.
- `flowaccount_list_bank_accounts`: List bank accounts. List the bank accounts registered in the company. Read only.

### Changes data (2)

- `flowaccount_create_contact`: Create a contact. Create a new contact (customer or supplier) in the connected company. Each call makes a new contact, so do not repeat it.
- `flowaccount_update_contact`: Update a contact. Replace the details of one contact by id. The API takes the full contact: send the required fields and every field to keep.

### Your UsefulAPI plan (4)

- `flowaccount_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `flowaccount_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FlowAccount tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `flowaccount_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FlowAccount (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `flowaccount_cancel_subscription`: Cancel the paid plan. Cancel every paid FlowAccount subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run flowaccount\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FlowAccount in Claude or ChatGPT?

Review tax invoices for a period. Review receipts and expenses. Look up a customer or supplier. Read the company profile and chart of accounts. Add a customer or supplier contact. See [what you can do](https://usefulapi.io/flowaccount/#uses) for the details.

### Is this an official FlowAccount product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FlowAccount. The server calls the FlowAccount API with your own FlowAccount access, so it sees only the data that your account can see.

### How do I connect FlowAccount to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FlowAccount by UsefulAPI** and the URL `https://flowaccount.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **FlowAccount by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http flowaccount https://flowaccount.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/flowaccount/#connect).

### How do I connect FlowAccount to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FlowAccount by UsefulAPI** and the URL `https://flowaccount.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **FlowAccount by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FlowAccount MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/flowaccount/#setup) for where to find them.

### Do I put my FlowAccount key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FlowAccount credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FlowAccount API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FlowAccount.

### Can the AI change my FlowAccount data?

Yes, if you approve it. 2 of the 23 FlowAccount tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`flowaccount_usage_status` is free). They do not change the limits of the FlowAccount API, which still apply. Each subscription covers this FlowAccount server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `flowaccount_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `flowaccount_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `flowaccount_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FlowAccount tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `flowaccount_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FlowAccount MCP server page](https://usefulapi.io/flowaccount/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
