# Erply MCP server

> Read products, stock, sales and customers; save products, customers, orders and offers in Erply. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Erply).

- Server URL: https://erply.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/erply/

## Connect Erply to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Erply by UsefulAPI, URL https://erply.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Erply%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ferply.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http erply https://erply.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install erply@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Erply by UsefulAPI' https://erply.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add erply --url https://erply.usefulapi.io/mcp`, then `codex mcp login erply`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Erply by UsefulAPI, URL https://erply.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Erply by UsefulAPI, URL https://erply.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://erply.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Erply customer code**, **Erply user name** and **Erply password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The customer code is the number in your Erply address (`https://**12345**.erply.com`). Erply's API guide recommends giving an external application its own user: ask the account owner to create one for this integration, with API access enabled (and access to customer data if you want customers). This server acts with that user's rights, so a read-only user gives read-only tools. The user name and password are used only to log in to the Erply API on your behalf (Erply sessions last one hour, so every call logs in again); they are never shown to anyone.

## Example requests

- Which products are low on stock in my main store?
- Show yesterday's sales documents and the total per payment type.
- Which customer invoices are unpaid and past due?
- Create an offer for customer Acme Ltd for 10 units of product 1234.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Erply server only.

## Tools (21)

### Read only (14)

- `erply_get_company_info`: Get company info. The company that runs this Erply account: name, registry code, VAT number, phone, e-mail, web address and default address. getCompanyInfo.
- `erply_list_warehouses`: List warehouses (stores). List warehouses / stores / locations with code, address, phone and e-mail. Use the ids as warehouse\_id in stock and sales document tools. getWarehouses.
- `erply_list_employees`: List employees. List employees (staff) with name, e-mail, phone, user group and the user name they log in with. Passwords and PINs are never returned. getEmployees.
- `erply_list_points_of_sale`: List points of sale (registers). List registers / points of sale, with the warehouse each belongs to. getPointsOfSale.
- `erply_list_vat_rates`: List VAT rates. List the VAT / sales tax rates defined in the account. Use the ids as vat\_rate\_id when saving products or sales document rows. getVatRates.
- `erply_list_payment_types`: List payment types. List the payment types (cash, card, transfer, custom ones) with id and code name. getPaymentTypes.
- `erply_list_customers`: List customers. Search and list customers (companies and persons): name, e-mail, phone, customer group, VAT number, credit terms and more. This returns personal data; in the EU the GDPR makes the operator responsible for logging what is done with it. getCustomers.
- `erply_list_customer_groups`: List customer groups. List customer groups (hierarchical: parent\_id points to the parent group) with their price list. getCustomerGroups.
- `erply_list_products`: List products. Search and list products: code, EAN, name, group, price, VAT rate, status and more. include\_stock adds the quantity on hand per warehouse. getProducts.
- `erply_list_product_groups`: List product groups. List product groups (hierarchical: parentID points to the parent group). Use the ids to filter products and to save new ones. getProductGroups.
- `erply_get_product_stock`: Get product stock. Quantity on hand per product (amountInStock), for one warehouse or in total. include\_reserved adds the amount reserved by open orders (available = on hand minus reserved). Use it to find low stock or check an item. getProductStock.
- `erply_list_sales_documents`: List sales documents. List sales documents (invoices, cash receipts, orders, offers, credit invoices) with number, date, customer, totals, payment status and warehouse. include\_rows adds the line items. Filter by customer, date range, payment status or type. getSalesDocuments.
- `erply_list_payments`: List payments. List payments received (cash, card, transfer, store credit) with amount, date, type, customer and the document they belong to. getPayments.
- `erply_list_purchase_documents`: List purchase documents. List purchase documents (purchase orders, purchase invoices, returns) with supplier, date, totals, status and warehouse. include\_rows adds the line items. getPurchaseDocuments.

### Changes data (3)

- `erply_save_customer`: Create or update customer. WRITE: create a customer, or update one when customer\_id is given (only the fields you pass change). To create a company give company\_name; to create a person give first\_name and last\_name. Nothing is sent to the customer. saveCustomer.
- `erply_save_product`: Create or update product. WRITE: create a product, or update one when product\_id is given (only the fields you pass change). Creating needs name and group\_id. Changing price, status or webshop visibility changes what is sold, so confirm with the user first. saveProduct.
- `erply_create_sales_order`: Create sales order or offer. WRITE: create a customer ORDER or an OFFER (quote) with line items. It does not change stock, take payment or send anything to the customer. By default it is saved as an unconfirmed draft (confirm: false) so a person can review it in Erply; confirm: true confirms it (a confirmed document gets a number and can no longer be freely edited). Invoices and receipts are not created here. saveSalesDocument.

### Your UsefulAPI plan (4)

- `erply_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `erply_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Erply tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `erply_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Erply (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `erply_cancel_subscription`: Cancel the paid plan. Cancel every paid Erply subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run erply\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Erply in Claude or ChatGPT?

Find products that are low on stock. Review a day of sales and payments. Find unpaid invoices in a date range. Create an offer for a customer. Add a new customer or product. See [what you can do](https://usefulapi.io/erply/#uses) for the details.

### Is this an official Erply product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Erply. The server calls the Erply API with your own Erply access, so it sees only the data that your account can see.

### How do I connect Erply to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Erply by UsefulAPI** and the URL `https://erply.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Erply customer code**, **Erply user name** and **Erply password**. Then turn on **Erply by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http erply https://erply.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/erply/#connect).

### How do I connect Erply to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Erply by UsefulAPI** and the URL `https://erply.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Erply customer code**, **Erply user name** and **Erply password**. Then install **Erply by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Erply MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Erply customer code**, **Erply user name** and **Erply password**. See [Before you connect](https://usefulapi.io/erply/#setup) for where to find them.

### Do I put my Erply key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Erply customer code**, **Erply user name** and **Erply password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Erply credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Erply API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Erply.

### Can the AI change my Erply data?

Yes, if you approve it. 3 of the 17 Erply tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`erply_usage_status` is free). They do not change the limits of the Erply API, which still apply. Each subscription covers this Erply server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `erply_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `erply_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `erply_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Erply tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `erply_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Erply MCP server page](https://usefulapi.io/erply/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
