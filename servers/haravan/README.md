# Haravan MCP server

> Read orders, products, customers, stock and collections; adjust stock in Haravan. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Haravan).

- Server URL: https://haravan.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/haravan/

## Connect Haravan to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Haravan by UsefulAPI, URL https://haravan.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Haravan%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fharavan.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http haravan https://haravan.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install haravan@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Haravan by UsefulAPI' https://haravan.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add haravan --url https://haravan.usefulapi.io/mcp`, then `codex mcp login haravan`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Haravan by UsefulAPI, URL https://haravan.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Haravan by UsefulAPI, URL https://haravan.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://haravan.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Haravan private app access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In your Haravan admin, create a **private app** (Settings → Apps → private apps; only the store owner can) and grant it the read permissions you want (orders, products, customers, inventory, locations, shop), plus inventory write only if you want stock changes. Then copy its **access token**. The token is used only to call the Haravan API on your behalf; it is never shown to anyone.

## Example requests

- How many orders came in this week and which are still unshipped?
- Which products have the lowest stock at my main warehouse?
- Find the customer with phone number 0901234567 and show their orders.
- Which collections is product 1045244627 in?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Haravan server only.

## Tools (23)

### Read only (18)

- `haravan_get_shop`: Get shop. Get the Haravan store's profile: name, domain, myharavan domain, currency, plan, timezone, contact details.
- `haravan_list_orders`: List orders. List orders (newest first by default; 50 per page max). Filter by status, payment or fulfillment state and by created/updated/processed date.
- `haravan_get_order`: Get order. Get one order with its line items, customer, addresses, payments, shipping and fulfillments.
- `haravan_count_orders`: Count orders. Count orders, optionally by status (cheap way to answer 'how many').
- `haravan_list_products`: List products. List products with their variants, options and images. Filter by vendor, type, collection, handle, SKU, barcode or dates.
- `haravan_get_product`: Get product. Get one product with all variants, options and images.
- `haravan_count_products`: Count products. Count all products.
- `haravan_list_customers`: List customers. List customers (contact details, order counts, total spent, tags, addresses). Contains personal data.
- `haravan_search_customers`: Search customers. Search customers by text (name, email, phone); default sort is most recent order first. Contains personal data.
- `haravan_get_customer`: Get customer. Get one customer with addresses, tags, order count and total spent. Contains personal data.
- `haravan_count_customers`: Count customers. Count customers.
- `haravan_list_locations`: List locations. List the store's inventory locations (warehouses/stores). Use the ids with the inventory tools.
- `haravan_get_location`: Get location. Get one inventory location.
- `haravan_list_inventory_balances`: List inventory balances. Stock balances (on hand, available, committed, incoming) per variant per location. Needs location ids (haravan\_list\_locations) and variant ids (from haravan\_get\_product).
- `haravan_list_inventory_adjustments`: List inventory adjustments. List stock adjustment documents (adjust/set history), optionally for one location.
- `haravan_list_custom_collections`: List custom collections. List custom collections (manually curated product groups).
- `haravan_list_smart_collections`: List smart collections. List smart collections (rule-based product groups).
- `haravan_list_collects`: List collects. List collects: the links between products and custom collections. Filter by collection\_id or product\_id.

### Changes data (1)

- `haravan_adjust_inventory`: Adjust or set inventory. WRITE: change stock at one location. type 'adjust' ADDS the (non-zero, may be negative) quantity to the current stock; type 'set' REPLACES the stock with the quantity. Creates an inventory adjustment document that cannot be undone except by another adjustment. Confirm the location, variants and quantities with the user first.

### Your UsefulAPI plan (4)

- `haravan_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `haravan_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Haravan tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `haravan_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Haravan (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `haravan_cancel_subscription`: Cancel the paid plan. Cancel every paid Haravan subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run haravan\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Haravan in Claude or ChatGPT?

Find the orders that still need shipping. Review stock levels at one location. Look up a shopper and their orders. Review how the catalog is grouped. Correct the stock count at one location. See [what you can do](https://usefulapi.io/haravan/#uses) for the details.

### Is this an official Haravan product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Haravan. The server calls the Haravan API with your own Haravan access, so it sees only the data that your account can see.

### How do I connect Haravan to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Haravan by UsefulAPI** and the URL `https://haravan.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Haravan private app access token**. Then turn on **Haravan by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http haravan https://haravan.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/haravan/#connect).

### How do I connect Haravan to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Haravan by UsefulAPI** and the URL `https://haravan.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Haravan private app access token**. Then install **Haravan by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Haravan MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Haravan private app access token**. See [Before you connect](https://usefulapi.io/haravan/#setup) for where to find it.

### Do I put my Haravan key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Haravan private app access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Haravan credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Haravan API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Haravan.

### Can the AI change my Haravan data?

Yes, if you approve it. 1 of the 19 Haravan tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`haravan_usage_status` is free). They do not change the limits of the Haravan API, which still apply. Each subscription covers this Haravan server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `haravan_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `haravan_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `haravan_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Haravan tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `haravan_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Haravan MCP server page](https://usefulapi.io/haravan/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
