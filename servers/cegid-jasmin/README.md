# Cegid Jasmin MCP server

> Read companies, customers, sales and supplier invoices, orders and receipts in Cegid Jasmin. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cegid Jasmin).

- Server URL: https://cegid-jasmin.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cegid-jasmin/

## Connect Cegid Jasmin to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cegid Jasmin by UsefulAPI, URL https://cegid-jasmin.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cegid%20Jasmin%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcegid-jasmin.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cegid-jasmin https://cegid-jasmin.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cegid-jasmin@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cegid Jasmin by UsefulAPI' https://cegid-jasmin.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cegid-jasmin --url https://cegid-jasmin.usefulapi.io/mcp`, then `codex mcp login cegid-jasmin`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cegid Jasmin by UsefulAPI, URL https://cegid-jasmin.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cegid Jasmin by UsefulAPI, URL https://cegid-jasmin.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cegid-jasmin.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Jasmin account key** and **Jasmin subscription key**, then sign in with your Cegid Jasmin account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Enter the account key and the subscription key of your Jasmin subscription, for example 224888 and 224888-0001. This server only reads: companies, customers, items, sales and purchase documents and receipts. It never creates or changes a document. First subscribe the UsefulAPI MCP app to your Jasmin subscription: https://apps.primaverabss.com/Jasmin/apps/USEFULAPI-MCP/preview (Jasmin App Store). You can remove access there at any time.

## Example requests

- Which sales invoices did we issue to customer ACME this year?
- List my most recent supplier invoices with their due dates.
- Show the lines of sales order number 12 in series 2026.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cegid Jasmin server only.

## Tools (29)

### Read only (25)

- `jasmin_list_companies`: List companies. The companies (legal entities) of the Jasmin subscription: key, name, tax id, country and base currency.
- `jasmin_get_company`: Get a company. One company by its key: name, tax id, address, base currency.
- `jasmin_list_customers`: List customers. Customer records: party key, customer group, payment term, payment method, currency and flags. Names and tax ids are on the party: use jasmin\_list\_parties or jasmin\_get\_customer.
- `jasmin_get_customer`: Get a customer. One customer by its party key, with the party data (name, tax id, address, contact).
- `jasmin_list_sales_items`: List sales items. Items and services that can be sold: item key, unit, tax schema, type and price lists. Descriptions are on the item: use jasmin\_get\_sales\_item.
- `jasmin_get_sales_item`: Get a sales item. One sales item by its item key, with the item data.
- `jasmin_list_parties`: List parties. All business parties (customers, suppliers and others) of the subscription with name and tax id.
- `jasmin_get_party`: Get a party. One business party (customer or supplier) by its party key.
- `jasmin_list_payment_terms`: List payment terms. The payment terms (for example 30 days) defined in the subscription.
- `jasmin_list_sales_invoices`: List sales invoices. Sales invoices (billing): document type, series, number, date, customer, amounts and status. Filter and order with OData, for example filter "buyerCustomerParty eq 'ACME'" and orderby "documentDate desc".
- `jasmin_get_sales_invoice`: Get a sales invoice. One sales invoice by its id, with document lines and taxes.
- `jasmin_get_sales_invoice_by_number`: Get a sales invoice by number. One sales invoice by its document number: company, document type, series and series number.
- `jasmin_list_credit_debit_notes`: List credit and debit notes. Sales credit and debit notes (memos), with the same filter and order options as invoices.
- `jasmin_get_credit_debit_note`: Get a credit or debit note. One sales credit or debit note by its id.
- `jasmin_list_sales_orders`: List sales orders. Sales orders: document number, date, customer, amounts and status.
- `jasmin_get_sales_order`: Get a sales order. One sales order by its id, with document lines.
- `jasmin_get_sales_order_by_number`: Get a sales order by number. One sales order by its document number: company, document type, series and series number.
- `jasmin_list_sales_quotations`: List sales quotations. Sales quotations: document number, date, customer, amounts and status.
- `jasmin_get_sales_quotation`: Get a sales quotation. One sales quotation by its id, with document lines.
- `jasmin_list_purchase_orders`: List purchase orders. Purchase orders: document number, date, supplier, amounts and status.
- `jasmin_get_purchase_order`: Get a purchase order. One purchase order by its id, with document lines.
- `jasmin_list_supplier_invoices`: List supplier invoices. Supplier invoices received (invoice receipt): supplier, date, due date, amounts and status.
- `jasmin_get_supplier_invoice`: Get a supplier invoice. One supplier invoice by its id, with document lines and taxes.
- `jasmin_list_receipts`: List receipts. Customer receipts (payments received): number, date, customer, amount and payment method.
- `jasmin_get_receipt`: Get a receipt. One customer receipt by its id, with the invoices it settles.

### Your UsefulAPI plan (4)

- `jasmin_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jasmin_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cegid Jasmin tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jasmin_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cegid Jasmin (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jasmin_cancel_subscription`: Cancel the paid plan. Cancel every paid Cegid Jasmin subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jasmin\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cegid Jasmin in Claude or ChatGPT?

Review the sales invoices of a customer. Check the due dates of supplier invoices. Look up a sales order by its number. Match customer payments to invoices. Review credit and debit notes. See [what you can do](https://usefulapi.io/cegid-jasmin/#uses) for the details.

### Is this an official Cegid Jasmin product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cegid Jasmin. The server calls the Cegid Jasmin API with your own Cegid Jasmin access, so it sees only the data that your account can see.

### How do I connect Cegid Jasmin to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cegid Jasmin by UsefulAPI** and the URL `https://cegid-jasmin.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Jasmin account key** and **Jasmin subscription key**, then sign in to **Cegid Jasmin** and approve the access. Then turn on **Cegid Jasmin by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cegid-jasmin https://cegid-jasmin.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cegid-jasmin/#connect).

### How do I connect Cegid Jasmin to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cegid Jasmin by UsefulAPI** and the URL `https://cegid-jasmin.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Jasmin account key** and **Jasmin subscription key**, then sign in to **Cegid Jasmin** and approve the access. Then install **Cegid Jasmin by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cegid Jasmin MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Cegid Jasmin account. You sign in to Cegid Jasmin and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Jasmin account key** and **Jasmin subscription key**, then sign in with your Cegid Jasmin account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cegid Jasmin credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cegid Jasmin API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Cegid Jasmin at any time.

### Can the AI change my Cegid Jasmin data?

All 25 Cegid Jasmin tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jasmin_usage_status` is free). They do not change the limits of the Cegid Jasmin API, which still apply. Each subscription covers this Cegid Jasmin server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jasmin_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jasmin_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jasmin_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cegid Jasmin tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jasmin_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cegid Jasmin MCP server page](https://usefulapi.io/cegid-jasmin/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
