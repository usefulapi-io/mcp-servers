# Heartland Retail MCP server

> Read items, stock, customers and sales orders; create and update customers in Heartland Retail. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Heartland Retail).

- Server URL: https://heartland-retail.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/heartland-retail/

## Connect Heartland Retail to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Heartland Retail by UsefulAPI, URL https://heartland-retail.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Heartland%20Retail%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fheartland-retail.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http heartland-retail https://heartland-retail.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install heartland-retail@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Heartland Retail by UsefulAPI' https://heartland-retail.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add heartland-retail --url https://heartland-retail.usefulapi.io/mcp`, then `codex mcp login heartland-retail`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Heartland Retail by UsefulAPI, URL https://heartland-retail.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Heartland Retail by UsefulAPI, URL https://heartland-retail.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://heartland-retail.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store subdomain** and **Heartland Retail API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before **.retail.heartland.us** in your store address. To create the token, click your name in the top right of Heartland Retail, then **my account** → **API** → **Generate new token**. The token is used only to call your store's API.

## Example requests

- Which items are low on stock at the main location?
- Find the customer with the email address on this order and show their last five orders.
- List the sales orders that are still pending.
- Update the email address of customer 100472.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Heartland Retail server only.

## Tools (20)

### Read only (14)

- `heartlandretail_whoami`: Show the connected user. Show the Heartland Retail user behind the API token, and confirm the token works. Use it first when a call returns 401 or 403.
- `heartlandretail_list_items`: List items. Search the store's items (products) by text or JSON filter, with cost, price and vendor ids.
- `heartlandretail_get_item`: Get item. Get one item by id: cost, price, financial class and primary vendor.
- `heartlandretail_list_inventory_values`: List inventory values. Show stock quantities and values, optionally grouped (for example by item\_id or location\_id) and filtered to one item.
- `heartlandretail_list_locations`: List locations. List the store's locations (stores, warehouses) with their ids.
- `heartlandretail_list_customers`: List customers. Search customers by name, email or a JSON filter.
- `heartlandretail_get_customer`: Get customer. Get one customer by id: name, email, default address ids, custom fields and loyalty points.
- `heartlandretail_list_sales_orders`: List sales orders. Search sales orders by text or JSON filter (for example a status). Shows customer, status, shipping and totals.
- `heartlandretail_get_sales_order`: Get sales order. Get one sales order by id.
- `heartlandretail_list_sales_order_lines`: List sales order lines. List the lines (items, quantities, prices) of one sales order.
- `heartlandretail_list_sales_invoices`: List sales invoices. Search sales invoices by text or JSON filter.
- `heartlandretail_list_sales_tickets`: List POS tickets. Search point-of-sale tickets (till sales) by text or JSON filter.
- `heartlandretail_list_vendors`: List vendors. Search purchasing vendors (suppliers) by text or JSON filter.
- `heartlandretail_get_gift_card`: Get gift card. Get one gift card by its card number: value and status.

### Changes data (2)

- `heartlandretail_create_customer`: Create customer. Create a customer. Give a first name or a last name (or both). Returns the new customer id.
- `heartlandretail_update_customer`: Update customer. Change the name or email of one customer. Only the fields you give change.

### Your UsefulAPI plan (4)

- `heartlandretail_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `heartlandretail_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Heartland Retail tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `heartlandretail_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Heartland Retail (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `heartlandretail_cancel_subscription`: Cancel the paid plan. Cancel every paid Heartland Retail subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run heartlandretail\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Heartland Retail in Claude or ChatGPT?

Check stock quantities by location. Find a customer by email and review their orders. Review pending sales orders and their lines. Check a gift card or a POS sale. Create a customer or change a customer's email. See [what you can do](https://usefulapi.io/heartland-retail/#uses) for the details.

### Is this an official Heartland Retail product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Heartland Retail. The server calls the Heartland Retail API with your own Heartland Retail access, so it sees only the data that your account can see.

### How do I connect Heartland Retail to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Heartland Retail by UsefulAPI** and the URL `https://heartland-retail.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store subdomain** and **Heartland Retail API token**. Then turn on **Heartland Retail by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http heartland-retail https://heartland-retail.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/heartland-retail/#connect).

### How do I connect Heartland Retail to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Heartland Retail by UsefulAPI** and the URL `https://heartland-retail.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store subdomain** and **Heartland Retail API token**. Then install **Heartland Retail by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Heartland Retail MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store subdomain** and **Heartland Retail API token**. See [Before you connect](https://usefulapi.io/heartland-retail/#setup) for where to find them.

### Do I put my Heartland Retail key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store subdomain** and **Heartland Retail API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Heartland Retail credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Heartland Retail API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Heartland Retail.

### Can the AI change my Heartland Retail data?

Yes, if you approve it. 2 of the 16 Heartland Retail tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`heartlandretail_usage_status` is free). They do not change the limits of the Heartland Retail API, which still apply. Each subscription covers this Heartland Retail server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `heartlandretail_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `heartlandretail_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `heartlandretail_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Heartland Retail tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `heartlandretail_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Heartland Retail MCP server page](https://usefulapi.io/heartland-retail/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
