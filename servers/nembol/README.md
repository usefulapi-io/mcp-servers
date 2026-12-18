# Nembol MCP server

> Read products, listings and orders; update stock, publish listings, mark orders shipped in Nembol. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nembol).

- Server URL: https://nembol.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nembol/

## Connect Nembol to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nembol by UsefulAPI, URL https://nembol.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nembol%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnembol.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nembol https://nembol.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nembol@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nembol by UsefulAPI' https://nembol.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nembol --url https://nembol.usefulapi.io/mcp`, then `codex mcp login nembol`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nembol by UsefulAPI, URL https://nembol.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nembol by UsefulAPI, URL https://nembol.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nembol.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nembol API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Nembol under **Settings → Developers** (store owner). The API needs the **Enterprise+** plan. A test key (**nbl_test_**) is simulated and never reaches a sales channel, so try writes with it first. Your key is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- Which products are not listed on Etsy yet?
- Show the listings that failed to publish and why.
- Set the stock of SKU MUG-1 to 12 on every channel.
- List the orders awaiting shipment from the last 3 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nembol server only.

## Tools (21)

### Read only (11)

- `nembol_get_store`: Get the store. Return the store this API key belongs to: name, plan, base currency, mode (live or test) and the key's scopes. Good first call to check the connection.
- `nembol_list_channel_accounts`: List channel accounts. List the connected sales channel accounts (Shopify, eBay, Etsy, Amazon, TikTok Shop and more). Take the channel\_account\_id from here; a store can have several accounts on one channel.
- `nembol_list_products`: List and search products. Search products by text, SKU, barcode, status, price or stock range, channel account, listing status or update time. All filters combine. Use updated\_after for incremental sync.
- `nembol_get_product`: Get a product. Return one product with its variants, images, stock, prices and listing summary.
- `nembol_list_listings`: List listings. List listings (a product published on one channel account). Use status=error to find failing listings and error\_contains to target one failure cause.
- `nembol_get_listing`: Get a listing. Return one listing: channel, status, URL on the channel, overrides, issues and the last operation id.
- `nembol_list_orders`: List orders. List orders from all channels, newest first by the time they were placed. Each order carries its lines and fulfillment status. Needs the orders:read scope.
- `nembol_get_order`: Get an order. Return one order with its lines, totals, tracking and buyer data the key may read.
- `nembol_get_operation`: Get an operation. Return a background operation (for example a stock update or a publish): status, one result per SKU and channel, and failures.
- `nembol_list_events`: List events. List the store's event log (orders, product and inventory changes, listing status, channel connections). Events are kept 30 days. Use it to catch up after downtime.
- `nembol_list_actions`: List the action log. List the changes made through the API and in the dashboard, with the before and after values. Kept 90 days. Use it to see what changed and to find an action id for an undo.

### Changes data (6)

- `nembol_create_product`: Create a product. Create a product in the store. It stays a local draft and is not shown on any channel until nembol\_publish\_product\_to\_channel publishes it.
- `nembol_update_product`: Update a product. Change a product's texts, brand, category, tags, identifiers or VAT rate. Changes reach every live channel listing that follows the product text. This tool does not change images.
- `nembol_update_stock_and_prices`: Update stock and prices by SKU. Set the stock quantity and/or the price for up to 100 SKUs in one call. The change is saved in Nembol at once and then sent to every channel the product is live on. Returns an operation to follow with nembol\_get\_operation.
- `nembol_publish_product_to_channel`: Publish a product to a channel. Create a listing: publish a product on one channel account. Publication is queued and runs in the background; follow it with nembol\_get\_listing or nembol\_get\_operation. Publishing the same product to the same account twice returns the existing listing.
- `nembol_delist_listing`: Delist a listing. Remove a listing from its channel. Irreversible: the channel creates a new listing if the product is published again, and reviews and watchers do not return. First call without confirmation\_token: Nembol answers with a summary and a token. Show the summary to the user; only if they agree, call again with the same listing\_id and the token.
- `nembol_mark_order_shipped`: Mark an order shipped. Mark a channel order as shipped and/or attach tracking. Applies to the whole order. This is not undoable, and with tracking the source marketplace is notified (once per order) unless notify\_channel is false.

### Your UsefulAPI plan (4)

- `nembol_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nembol_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nembol tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nembol_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nembol (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nembol_cancel_subscription`: Cancel the paid plan. Cancel every paid Nembol subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nembol\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nembol in Claude or ChatGPT?

Find products that are not listed on a channel. Read orders waiting for shipment. Set stock and prices for many SKUs. Publish a product to one sales channel. Mark an order shipped with tracking. See [what you can do](https://usefulapi.io/nembol/#uses) for the details.

### Is this an official Nembol product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nembol. The server calls the Nembol API with your own Nembol access, so it sees only the data that your account can see.

### How do I connect Nembol to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nembol by UsefulAPI** and the URL `https://nembol.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nembol API key**. Then turn on **Nembol by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nembol https://nembol.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nembol/#connect).

### How do I connect Nembol to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nembol by UsefulAPI** and the URL `https://nembol.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nembol API key**. Then install **Nembol by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nembol MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nembol API key**. See [Before you connect](https://usefulapi.io/nembol/#setup) for where to find it.

### Do I put my Nembol key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nembol API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nembol credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nembol API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nembol.

### Can the AI change my Nembol data?

Yes, if you approve it. 6 of the 17 Nembol tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nembol_usage_status` is free). They do not change the limits of the Nembol API, which still apply. Each subscription covers this Nembol server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nembol_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nembol_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nembol_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nembol tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nembol_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nembol MCP server page](https://usefulapi.io/nembol/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
