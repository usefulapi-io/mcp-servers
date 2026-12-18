# Gooten MCP server

> Browse the Gooten catalog, stock, shipping and price quotes; search orders and cancel items. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gooten).

- Server URL: https://gooten.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gooten/

## Connect Gooten to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gooten by UsefulAPI, URL https://gooten.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gooten%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgooten.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gooten https://gooten.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gooten@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gooten by UsefulAPI' https://gooten.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gooten --url https://gooten.usefulapi.io/mcp`, then `codex mcp login gooten`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gooten by UsefulAPI, URL https://gooten.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gooten by UsefulAPI, URL https://gooten.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gooten.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RecipeID** and **Partner Billing Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Gooten Admin under **Settings → API** (the billing key is behind the Show button). The billing key can place and bill orders for your account, so treat it like a password. Your keys are used only to call the Gooten API on your behalf; they are never shown to anyone.

## Example requests

- Which Gooten products are in the Drinkware category and what do they cost to ship to Canada?
- Show my Gooten orders from last week that have not shipped yet.
- What is the tracking number for Gooten order 13-f91acc87-bd23-40d?
- Is the Bella 3001 tee out of stock for shipping to New York?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Gooten server only.

## Tools (21)

### Read only (15)

- `gooten_list_products`: List catalog products. Browse the Gooten print-on-demand product catalog (public data): product id, name, categories, cheapest price and shipping, stock and deprecation flags. Filter by name text or category; use product\_id with gooten\_list\_product\_variants. Prices are in USD for the cheapest variant.
- `gooten_list_product_variants`: List product variants (SKUs). The orderable variants (SKUs) of a catalog product for a destination country, with option values (size, color, ...) and Gooten's price for your account. SKUs differ by region (inch vs cm sizes).
- `gooten_get_product_templates`: Get product templates. Print templates for a SKU: how many images are needed, required pixel sizes/DPI, print spaces and layer coordinates, and preview assets.
- `gooten_check_stock`: Check stock for SKUs. Which of the given SKUs are out of stock for a destination (country, state, postal code). Returns only the out-of-stock SKUs; an empty list means all are available. Unknown SKUs are an error. POST /variantstatus (a read: nothing is changed).
- `gooten_get_shipping_estimate`: Get shipping estimate for a product. Shipping price range and delivery time for a product to a country: whether expedited is possible and estimated shipping days, plus min/max price and producing country when Gooten returns them.
- `gooten_get_shipping_options`: Get shipping options for a cart. Available shipping methods (Standard, Expedited, Overnight) with price and delivery days for a cart of SKUs to a destination. POST /shippingprices (a quote: nothing is ordered).
- `gooten_get_price_estimate`: Get price estimate for an order. Estimate the cost of an order before placing it: per-item partner price, customer price and tax, plus shipping total, for SKUs shipped to an address. POST /price (a quote: nothing is ordered or charged).
- `gooten_validate_address`: Validate a shipping address. Check a shipping address: validity, a score and Gooten's suggested corrected address.
- `gooten_list_currencies`: List supported currencies. Currencies Gooten can quote prices in (name, code, display format).
- `gooten_list_shipping_countries`: List shipping countries. Countries Gooten ships to (code, name, whether supported, measurement system, default currency). By default only supported countries.
- `gooten_list_print_ready_products`: List print-ready products. Your print-ready products (PRPs: SKUs with artwork already attached) with their variant counts. Paging starts at 1.
- `gooten_list_print_ready_variants`: List print-ready variants. Orderable SKUs of your print-ready products, optionally for one PRP product name (from gooten\_list\_print\_ready\_products).
- `gooten_search_orders`: Search orders. Search your Gooten orders by free text (name, address, phone...), last name, email, postal code, creation date range or your own user id. Returns order id, items with status and tracking, totals and addresses. Needs the Partner Billing Key.
- `gooten_get_order`: Get order. One order by its Safe Order ID: items with status, tracking numbers and carriers, images, options, totals, shipping and billing addresses, discount and metadata.
- `gooten_get_order_billing`: Get order billing. Billing breakdown of an order: product cost per item, shipping, surcharge, tax, fees, discount and total. Takes the numeric Gooten order id (GootenId from gooten\_get\_order), not the Safe Order ID. Needs the Partner Billing Key.

### Changes data (2)

- `gooten_set_order_status`: Set order status. WRITE: change an order's status. Allowed targets: Cancelled (cancels the whole order), Hold (pause before production) and New (re-submit an order that was fixed, e.g. after an image or address issue; it then goes on to production and billing). Only orders in AccountingIssue, AddressIssue, HoldByCIImageIssue, ImageIssue, NeedsManualApproval, New, ReadyForAccounting, ReadyForImageDl or Pending can change; a held order cannot be released through the API (Gooten support must release it); otherwise Gooten refuses.
- `gooten_cancel_order_items`: Cancel order items. WRITE: cancel specific items of an order (cannot be undone). Only items of orders in a pre-production status can be cancelled. Pass the numeric Gooten order id and the order item ids (OrderItemId from gooten\_get\_order).

### Your UsefulAPI plan (4)

- `gooten_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gooten_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gooten tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gooten_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gooten (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gooten_cancel_subscription`: Cancel the paid plan. Cancel every paid Gooten subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gooten\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gooten in Claude or ChatGPT?

Browse products and variants for a country. Check stock and shipping cost for a destination. Estimate the cost of an order and check the address. Find orders and their tracking numbers. Hold, cancel or resubmit an order, or cancel items. See [what you can do](https://usefulapi.io/gooten/#uses) for the details.

### Is this an official Gooten product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gooten. The server calls the Gooten API with your own Gooten access, so it sees only the data that your account can see.

### How do I connect Gooten to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gooten by UsefulAPI** and the URL `https://gooten.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **RecipeID** and **Partner Billing Key**. Then turn on **Gooten by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gooten https://gooten.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gooten/#connect).

### How do I connect Gooten to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gooten by UsefulAPI** and the URL `https://gooten.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **RecipeID** and **Partner Billing Key**. Then install **Gooten by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gooten MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **RecipeID** and **Partner Billing Key**. See [Before you connect](https://usefulapi.io/gooten/#setup) for where to find them.

### Do I put my Gooten key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RecipeID** and **Partner Billing Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gooten credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gooten API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gooten.

### Can the AI change my Gooten data?

Yes, if you approve it. 2 of the 17 Gooten tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gooten_usage_status` is free). They do not change the limits of the Gooten API, which still apply. Each subscription covers this Gooten server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gooten_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gooten_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gooten_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gooten tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gooten_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gooten MCP server page](https://usefulapi.io/gooten/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
