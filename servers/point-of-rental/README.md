# Point of Rental MCP server

> Read contracts, stock and invoices; create and update customers in Point of Rental. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Point of Rental).

- Server URL: https://point-of-rental.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/point-of-rental/

## Connect Point of Rental to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Point of Rental by UsefulAPI, URL https://point-of-rental.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Point%20of%20Rental%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpoint-of-rental.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http point-of-rental https://point-of-rental.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install point-of-rental@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Point of Rental by UsefulAPI' https://point-of-rental.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add point-of-rental --url https://point-of-rental.usefulapi.io/mcp`, then `codex mcp login point-of-rental`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Point of Rental by UsefulAPI, URL https://point-of-rental.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Point of Rental by UsefulAPI, URL https://point-of-rental.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://point-of-rental.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Point of Rental API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Point of Rental issues this key for your organization; ask your Point of Rental contact or support if you do not have one. Your key is used only to call the Point of Rental API on your behalf, and to derive a private account id. It is never shown to anyone. Essentials keys are not accepted: the key check needs an Elite or Syrinx plan.

## Example requests

- Which of our products are free for the next two weeks?
- Show me all contracts that are still open for customer Acme Events.
- What is the outstanding balance on invoices for this customer?
- Which serialized stock units are out for maintenance right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Point of Rental server only.

## Tools (29)

### Read only (21)

- `pointofrental_list_contacts`: List contacts. List contacts (people linked to customers, vendors or your organization), with phones, emails and addresses. Supports search on Name, Emails.Email and Phones.Number. Elite and Syrinx.
- `pointofrental_get_contact`: Get a contact. Get one contact by id, including its phones, emails and additional fields. Elite and Syrinx.
- `pointofrental_list_customers`: List customers. List customers with their status, classification, payment terms and contacts. Supports search on Name, Identifiers.CustomerKey, address fields and Phones.Number. Elite and Syrinx.
- `pointofrental_get_customer`: Get a customer. Get one customer by id: status, credit limit, terms, contacts and receivable balance. Elite and Syrinx.
- `pointofrental_get_customer_outstanding_invoices`: Get customer outstanding invoice totals. Get the outstanding invoice totals for one customer (amounts still owed). Elite, Syrinx and Essentials.
- `pointofrental_list_contracts`: List contracts. List contracts: rental agreements, reservations and quotes, with status and dates. Elite and Syrinx.
- `pointofrental_get_contract`: Get a contract. Get one contract by id: customer, dates, status, line items, totals and workflow state. Elite and Syrinx.
- `pointofrental_list_products`: List products. List rental products (the catalog items you rent out), with categories and model data. Supports search on Name and Identifiers.Key. Elite and Syrinx.
- `pointofrental_get_product`: Get a product. Get one product by id: description, categories, model and images. Elite and Syrinx.
- `pointofrental_get_product_availability`: Get product availability. Get the availability of one product across depots, optionally for a date window (startdate and enddate, ISO 8601). Elite and Syrinx.
- `pointofrental_list_stock`: List stock. List stock records: individual serialized units and bulk stock, with status, serial number and depot. Supports search on Name and Identifiers.Key. Elite and Syrinx.
- `pointofrental_get_stock_item`: Get a stock item. Get one stock record by id: serial number, status, depot, purchase and depreciation data. Elite and Syrinx.
- `pointofrental_get_stock_availability`: Get stock availability. Get the real-time availability of one stock record (a serialized unit or bulk stock), with its expected returns. Elite and Syrinx.
- `pointofrental_list_invoices`: List invoices. List invoices with customer, dates, totals and amount due.
- `pointofrental_get_invoice`: Get an invoice. Get one invoice by id: customer, invoice date, due date, totals and amount due.
- `pointofrental_list_work_orders`: List work orders. List work orders (maintenance and repair jobs on stock), with status, type and due date.
- `pointofrental_get_work_order`: Get a work order. Get one work order by id: stock item, status, complaint, cause, correction, labor and parts.
- `pointofrental_list_line_items`: List line items. List contract line items: the rented products and quantities on contracts.
- `pointofrental_list_locations`: List locations. List your locations (branches and yards) with address and identifiers. Elite and Syrinx.
- `pointofrental_list_depots`: List depots. List depots (the stock and fulfilment sites), with identifiers. Supports search on Name and Identifiers.Key. Elite and Syrinx.
- `pointofrental_list_categories`: List categories. List product and stock categories used to group rental inventory. Elite and Syrinx.

### Changes data (4)

- `pointofrental_create_contact`: Create a contact. WRITE: create a contact with a name and optional email and phone. Creates a live record. Elite only.
- `pointofrental_update_contact`: Update a contact. WRITE: change the listed fields of one contact. Only the fields you pass change. Elite only.
- `pointofrental_create_customer`: Create a customer. WRITE: create a customer with a name and optional email and phone. Creates a live record. Elite only.
- `pointofrental_update_customer`: Update a customer. WRITE: change the listed fields of one customer. Only the fields you pass change. Does not change balances or credit limits unless you pass them. Elite only.

### Your UsefulAPI plan (4)

- `pointofrental_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pointofrental_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Point of Rental tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pointofrental_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Point of Rental (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pointofrental_cancel_subscription`: Cancel the paid plan. Cancel every paid Point of Rental subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pointofrental\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Point of Rental in Claude or ChatGPT?

Check stock availability for a rental product. Review a customer and its outstanding invoices. Track maintenance work orders on stock. Create a customer and a contact. Update customer details. See [what you can do](https://usefulapi.io/point-of-rental/#uses) for the details.

### Is this an official Point of Rental product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Point of Rental. The server calls the Point of Rental API with your own Point of Rental access, so it sees only the data that your account can see.

### How do I connect Point of Rental to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Point of Rental by UsefulAPI** and the URL `https://point-of-rental.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Point of Rental API key**. Then turn on **Point of Rental by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http point-of-rental https://point-of-rental.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/point-of-rental/#connect).

### How do I connect Point of Rental to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Point of Rental by UsefulAPI** and the URL `https://point-of-rental.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Point of Rental API key**. Then install **Point of Rental by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Point of Rental MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Point of Rental API key**. See [Before you connect](https://usefulapi.io/point-of-rental/#setup) for where to find it.

### Do I put my Point of Rental key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Point of Rental API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Point of Rental credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Point of Rental API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Point of Rental.

### Can the AI change my Point of Rental data?

Yes, if you approve it. 4 of the 25 Point of Rental tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pointofrental_usage_status` is free). They do not change the limits of the Point of Rental API, which still apply. Each subscription covers this Point of Rental server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pointofrental_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pointofrental_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pointofrental_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Point of Rental tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pointofrental_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Point of Rental MCP server page](https://usefulapi.io/point-of-rental/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
