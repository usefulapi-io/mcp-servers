# e-Courier MCP server

> Read delivery orders, quotes, customers, drivers, manifests, invoices and payment records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by e-Courier).

- Server URL: https://e-courier.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/e-courier/

## Connect e-Courier to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name e-Courier by UsefulAPI, URL https://e-courier.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=e-Courier%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fe-courier.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http e-courier https://e-courier.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install e-courier@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'e-Courier by UsefulAPI' https://e-courier.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add e-courier --url https://e-courier.usefulapi.io/mcp`, then `codex mcp login e-courier`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name e-Courier by UsefulAPI, URL https://e-courier.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name e-Courier by UsefulAPI, URL https://e-courier.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://e-courier.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **e-Courier database name**, **API username** and **API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The database name is the first part of your e-Courier address (`https://**yourcompany**.e-courier.com`). API access is enabled once per account by e-Courier support (submit a ticket if login fails). Use a dedicated e-Courier user for the API: its permissions decide what this server can do. Your username and password are stored encrypted in this connection and used only to log in to e-Courier on your behalf; they are not sent to the LLM. This initial release has 17 read-only tools, including delivery price quotes; creating or updating courier jobs is unavailable. Requested shipment/customer contacts, addresses, driver, manifest and invoice data reaches your chosen AI client and LLM provider. Only connect data you may process with that AI service. No automatic retries or operation replay; a refused cached session is cleared for the next explicit request. Disable the dedicated API user or change its password to stop new logins; already-issued vendor tokens can remain valid until revoked or expired (20 idle days). Usage/billing identity follows database and username; vendor charges are separate. The optional API URL supports the vendor-assigned standard or post-prefixed hostname for the same database.

## Example requests

- Where is order 5648172 and who is the driver?
- Quote a same-day pickup at 2251 Orange Blossom Trail, Orlando and delivery to 2253 Orange Blossom Trail for customer ALPHA.
- Which orders is driver D001 carrying right now?
- List last month's invoices for customer ALPHA.

## Pricing

- Free: $0 per e-Courier database/user, 50 tool calls / month
- Pro: $15/mo · $150/yr per e-Courier database/user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per e-Courier database/user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per e-Courier database/user, 1,000,000 tool calls / month

Each paid plan covers this e-Courier server only.

## Tools (21)

### Read only (17)

- `ecourier_get_order`: Get order. One delivery order with everything e-Courier holds: status (N new, A assigned, X deleted), customer, stops and their pickup/delivery times and POD names, pieces, jobs and drivers, fees, events and notifications. Give exactly one of order\_number, order\_id, auth (the customer's authorization code) or reference (a piece reference; add customer\_code to narrow it). Signature images are not returned. GetJsonOrder.
- `ecourier_get_order_fees`: Get order fees. The fee lines (what was charged for the delivery: base rate, fuel, waiting time and so on) of one order, by internal order id. GetOrderFees.
- `ecourier_quote_order`: Quote an order. Price and availability for a delivery WITHOUT creating it: e-Courier applies the customer's rates to the stops and pieces and returns the order with the quoted amount. Supply a customer code, pickup/delivery stops and optional pieces. Nothing is saved and nobody is notified. QuoteOrder.
- `ecourier_get_customer_by_code`: Get customer by code. A customer (billing account) by its e-Courier customer code: id, name and address. GetCustomerByCode.
- `ecourier_get_customer`: Get customer by id. The full customer record by internal customer id: contact, address, credit status and limit, balance, billing settings. Card numbers and passwords are never returned. GetCustomerById.
- `ecourier_find_customer_by_phone`: Find customer by phone. Look up a customer by phone number (useful when a caller rings in): id, name and address. GetCustomerInfoFromPhoneNumber.
- `ecourier_list_customer_ship_tos`: List customer ship-to addresses. The saved ship-to (stop) addresses of a customer, by internal customer id, or one ship-to by its id. Give exactly one. GetCustomerShipTo.
- `ecourier_list_drivers`: List active drivers. Every active driver: id, code, name and site. Optionally only one site (multi-site accounts). GetDrivers.
- `ecourier_get_driver`: Get driver. Driver records with their vehicles and file names (never SSN or tax ids). With driver\_id or driver\_code one driver; with neither, every active and inactive driver. GetDriver.
- `ecourier_get_driver_orders`: Get a driver's current orders. What a driver is carrying right now: the open orders on the driver's manifest (customer, pickup and delivery names, delivery zip, ready and due times), found by driver code or by the driver's phone number. Give exactly one. GetDriverInfoFromDriverCode / GetDriverInfoFromDriverPhone.
- `ecourier_list_skills`: List driver skills. The master list of active driver skills (for example HAZMAT) with ids. GetSkills.
- `ecourier_get_driver_skills`: Get a driver's skills. The skills assigned to one driver, by driver id or driver code (give exactly one). GetDriverSkills.
- `ecourier_get_manifest`: Get manifest. One driver manifest (the route a driver runs for a day) with all its job stops: sequence, addresses, status, pieces and weight. GetManifest.
- `ecourier_list_driver_manifests`: List a driver's manifests. The manifests of one driver between two dates, with their job stops. Default status filter is active (A). GetManifestsByDriver.
- `ecourier_list_invoices`: List invoices. Invoices in an invoice date range (invoice\_start\_date and invoice\_end\_date are both required, at most 31 days apart: e-Courier rejects anything else). Optionally narrow by customer code and by a last-changed range. GetInvoice.
- `ecourier_get_invoice_fees`: Get invoice fees. The fee lines of one invoice, by invoice id (the id from ecourier\_list\_invoices). GetInvoiceFees.
- `ecourier_list_payments`: List payments. Customer payments received in a payment date range (payment\_start\_date and payment\_end\_date are both required, at most 10 days apart: e-Courier rejects anything else). Optionally narrow by customer code, check number or payment id. GetPayment.

### Your UsefulAPI plan (4)

- `ecourier_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ecourier_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the e-Courier tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ecourier_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for e-Courier (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ecourier_cancel_subscription`: Cancel the paid plan. Cancel every paid e-Courier subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ecourier\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with e-Courier in Claude or ChatGPT?

Check a delivery order. Quote a delivery. Review a driver’s current work. Find customer shipping addresses. Review invoice details. See [what you can do](https://usefulapi.io/e-courier/#uses) for the details.

### Is this an official e-Courier product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by e-Courier. The server calls the e-Courier API with your own e-Courier access, so it sees only the data that your account can see.

### How do I connect e-Courier to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **e-Courier by UsefulAPI** and the URL `https://e-courier.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **e-Courier database name**, **API username** and **API password**. Then turn on **e-Courier by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http e-courier https://e-courier.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/e-courier/#connect).

### How do I connect e-Courier to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **e-Courier by UsefulAPI** and the URL `https://e-courier.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **e-Courier database name**, **API username** and **API password**. Then install **e-Courier by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted e-Courier MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **e-Courier database name**, **API username** and **API password**. See [Before you connect](https://usefulapi.io/e-courier/#setup) for where to find them.

### Do I put my e-Courier key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **e-Courier database name**, **API username** and **API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my e-Courier credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the e-Courier API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in e-Courier.

### Can the AI change my e-Courier data?

All 17 e-Courier tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ecourier_usage_status` is free). They do not change the limits of the e-Courier API, which still apply. Each subscription covers this e-Courier server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ecourier_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ecourier_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ecourier_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a e-Courier tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ecourier_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [e-Courier MCP server page](https://usefulapi.io/e-courier/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
