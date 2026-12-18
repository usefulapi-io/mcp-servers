# Abacus POS MCP server

> Read products, stock, customers, invoices and orders; add reward points in Abacus POS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Abacus POS).

- Server URL: https://abacus-pos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/abacus-pos/

## Connect Abacus POS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Abacus POS by UsefulAPI, URL https://abacus-pos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Abacus%20POS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fabacus-pos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http abacus-pos https://abacus-pos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install abacus-pos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Abacus POS by UsefulAPI' https://abacus-pos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add abacus-pos --url https://abacus-pos.usefulapi.io/mcp`, then `codex mcp login abacus-pos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Abacus POS by UsefulAPI, URL https://abacus-pos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Abacus POS by UsefulAPI, URL https://abacus-pos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://abacus-pos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Abacus POS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the API key generated for your Abacus POS account. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which products are low on stock at our main location?
- Find the customer with the email jane@example.com and show their reward points.
- Show our top-selling products for last week.
- Add 100 reward points to member code 1042 with the note 'birthday offer'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Abacus POS server only.

## Tools (24)

### Read only (18)

- `abacuspos_list_products`: List products. List products in the POS catalogue. Filter by product id or product codes.
- `abacuspos_list_stock_levels`: List stock levels. List stock levels per product and location, with stock quantity, available quantity and safety stock. Filter by location, product ids or product codes.
- `abacuspos_list_locations`: List locations. List the warehouse locations of the store.
- `abacuspos_list_purchase_orders`: List purchase orders. List purchase orders. Filter by product id, price, discounted flag or last update.
- `abacuspos_get_purchase_order`: Get a purchase order. Get one purchase order by its PO number.
- `abacuspos_list_suppliers`: List suppliers. List suppliers.
- `abacuspos_list_tax_rates`: List tax rates. List the tax rates configured in the store.
- `abacuspos_list_customers`: List customers. List customers with member codes, contact details and reward points. Filter by email or mobile (use this to find a customer by mobile number), or by last update.
- `abacuspos_get_customer`: Get a customer. Get one customer by member code, with contact details, membership and reward points.
- `abacuspos_find_customer_by_email`: Find a customer by email. Find one customer by email address. An email with a plus sign is not accepted in this path: use abacuspos\_list\_customers with email instead.
- `abacuspos_list_memberships`: List memberships. List the membership plans of the store.
- `abacuspos_list_invoices`: List invoices. List sales invoices. Filter by product, created date, price, discount, deleted flag or customer link.
- `abacuspos_get_invoice`: Get an invoice. Get one invoice by its invoice number.
- `abacuspos_get_order_status`: Get an order status. Get the status of one online order by its order reference.
- `abacuspos_list_top_selling_products`: List top-selling products. Report the products sold in a time range, ranked by sales.
- `abacuspos_list_cash_registers`: List cash registers. List cash register sessions in a time range, with opening and closing amounts.
- `abacuspos_list_staff`: List staff. List staff members.
- `abacuspos_get_store_info`: Get store info. Get the store's details: company name, address, phone, status, preparation time and operating hours. The login key check uses this call.

### Changes data (2)

- `abacuspos_create_customer`: Create a customer. Create a customer with name and email, and optional contact details, membership and tags. Tags are created if missing.
- `abacuspos_add_customer_points`: Add reward points. Add reward points to a customer's balance, with an optional reference note. Changes the customer's balance.

### Your UsefulAPI plan (4)

- `abacuspos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `abacuspos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Abacus POS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `abacuspos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Abacus POS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `abacuspos_cancel_subscription`: Cancel the paid plan. Cancel every paid Abacus POS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run abacuspos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Abacus POS in Claude or ChatGPT?

Find products that are low on stock at a location. Find a customer by email or mobile and check reward points. Review the top-selling products for a time range. Trace an online order and look up a sales invoice. Create a customer and add reward points. See [what you can do](https://usefulapi.io/abacus-pos/#uses) for the details.

### Is this an official Abacus POS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Abacus POS. The server calls the Abacus POS API with your own Abacus POS access, so it sees only the data that your account can see.

### How do I connect Abacus POS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Abacus POS by UsefulAPI** and the URL `https://abacus-pos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Abacus POS API key**. Then turn on **Abacus POS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http abacus-pos https://abacus-pos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/abacus-pos/#connect).

### How do I connect Abacus POS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Abacus POS by UsefulAPI** and the URL `https://abacus-pos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Abacus POS API key**. Then install **Abacus POS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Abacus POS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Abacus POS API key**. See [Before you connect](https://usefulapi.io/abacus-pos/#setup) for where to find it.

### Do I put my Abacus POS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Abacus POS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Abacus POS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Abacus POS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Abacus POS.

### Can the AI change my Abacus POS data?

Yes, if you approve it. 2 of the 20 Abacus POS tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`abacuspos_usage_status` is free). They do not change the limits of the Abacus POS API, which still apply. Each subscription covers this Abacus POS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `abacuspos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `abacuspos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `abacuspos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Abacus POS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `abacuspos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Abacus POS MCP server page](https://usefulapi.io/abacus-pos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
