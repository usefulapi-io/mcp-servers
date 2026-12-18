# Spreadconnect MCP server

> Read orders, shipments, stock and articles; create, confirm and cancel orders in Spreadconnect. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Spreadconnect).

- Server URL: https://spod.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spod/

## Connect Spreadconnect to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Spreadconnect by UsefulAPI, URL https://spod.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Spreadconnect%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspod.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spod https://spod.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spod@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Spreadconnect by UsefulAPI' https://spod.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spod --url https://spod.usefulapi.io/mcp`, then `codex mcp login spod`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Spreadconnect by UsefulAPI, URL https://spod.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Spreadconnect by UsefulAPI, URL https://spod.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spod.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spreadconnect API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Log in at **login.spreadconnect.app**, open **Connect Integration**, create a **Spreadconnect API** integration and copy its API key from the Dashboard or the Integration Settings page. The key is tied to that one integration. It is used only to call the Spreadconnect API on your behalf and is never shown to anyone.

## Example requests

- What is the status of Spreadconnect order 123456 and has it shipped?
- Which of my Spreadconnect articles have sizes that are out of stock?
- Show the tracking numbers for order 123456.
- Create an unconfirmed order for 2 units of sku ABC-123 to a customer in Berlin.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Spreadconnect server only.

## Tools (23)

### Read only (12)

- `spod_get_account`: Get account. The Spreadconnect integration this API key belongs to: merchant id, point-of-sale id, name and type. A cheap way to confirm the connection.
- `spod_list_articles`: List articles. List the articles (your own designed products) of this point of sale: id, title, description and variants with sku, size, colour and prices. The sku is what spod\_create\_order needs.
- `spod_get_article`: Get article. One article with all details: variants (sku, size, colour, prices), images and configuration.
- `spod_get_order`: Get order. One order by Spreadconnect order id: state (NEW, CONFIRMED, PROCESSED, CANCELLED), items with their production state, prices and the shipping address. There is no list-orders endpoint, so the id must be known (from spod\_create\_order or the Spreadconnect app).
- `spod_get_order_shipments`: Get order shipments. The shipments of an order: carrier, tracking number and link, and which order items each contains.
- `spod_get_order_shipping_types`: Get order shipping types. The shipping types available for an order, with id, carrier, name and price. Pick one id for spod\_set\_order\_shipping\_type.
- `spod_list_product_types`: List product types. The Spreadconnect catalog of blank products you can put designs on (t-shirts, hoodies, mugs...): id, name, brand, sizes, colours (appearances), print type, views and print areas. The ids are used to create articles. The reply is large.
- `spod_get_product_type`: Get product type. One catalog product type with all details: sizes, colours, print areas, views, print type and descriptions.
- `spod_list_product_categories`: List product categories. The catalog category tree plus the available features, brands and genders.
- `spod_list_stock`: List stock. Available stock for the variants of this point of sale as a map of sku to stock amount, paged.
- `spod_get_stock_by_sku`: Get stock for a sku. Available stock of one variant by its sku.
- `spod_get_stock_by_product_type`: Get stock for a product type. Available stock of every size and colour of one catalog product type.

### Changes data (7)

- `spod_create_order`: Create order (unconfirmed). WRITE: create a new order in Spreadconnect from article skus (spod\_list\_articles) and a delivery address. The order is created UNCONFIRMED (state NEW): nothing is produced or charged until it is confirmed with spod\_confirm\_order, which needs a shipping type first (spod\_get\_order\_shipping\_types, spod\_set\_order\_shipping\_type). The customer's email and phone are sent to Spreadconnect and the carrier. Prices are what the customer paid (for the invoice/customs), not what you pay Spreadconnect. Calling it twice creates two orders.
- `spod_set_order_shipping_type`: Set order shipping type. WRITE: choose the shipping type of an order that is not confirmed yet (ids from spod\_get\_order\_shipping\_types). Required before spod\_confirm\_order. Setting it again replaces the choice.
- `spod_confirm_order`: Confirm order (sends it to production). WRITE, SPENDS MONEY: confirm an order so Spreadconnect prints and ships it and bills your account for production and shipping. A shipping type must be set first (spod\_set\_order\_shipping\_type). After production starts it cannot be undone; before that spod\_cancel\_order may still work. Only call it when the user clearly asked to place the order.
- `spod_cancel_order`: Cancel order. WRITE, DESTRUCTIVE: cancel an order. Spreadconnect refuses it once items are in production or sent. A cancelled order cannot be reopened.
- `spod_upload_design`: Upload design from URL. WRITE: have Spreadconnect download an image from a public URL and store it as a reusable design; returns a designId for spod\_create\_article. Uploading the same URL again stores another copy.
- `spod_create_article`: Create article. WRITE: create an article (a sellable product) from a catalog product type, chosen colours and sizes, and one or more designs placed on views. Get the ids from spod\_get\_product\_type and use designId from spod\_upload\_design or a public PNG url. Spreadconnect makes the article available in the connected shop integration. Calling it twice creates two articles. Returns the new article id.
- `spod_delete_article`: Delete article. WRITE, DESTRUCTIVE: permanently delete an article from this point of sale. It cannot be restored; existing orders are not affected.

### Your UsefulAPI plan (4)

- `spod_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spod_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Spreadconnect tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spod_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Spreadconnect (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spod_cancel_subscription`: Cancel the paid plan. Cancel every paid Spreadconnect subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spod\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Spreadconnect in Claude or ChatGPT?

Check the status and tracking of an order. Find sizes that are out of stock. Place an order and confirm it for production. Cancel an order before production starts. Create a product from a design and a blank catalog item. See [what you can do](https://usefulapi.io/spod/#uses) for the details.

### Is this an official Spreadconnect product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Spreadconnect. The server calls the Spreadconnect API with your own Spreadconnect access, so it sees only the data that your account can see.

### How do I connect Spreadconnect to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Spreadconnect by UsefulAPI** and the URL `https://spod.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Spreadconnect API key**. Then turn on **Spreadconnect by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spod https://spod.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spod/#connect).

### How do I connect Spreadconnect to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Spreadconnect by UsefulAPI** and the URL `https://spod.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Spreadconnect API key**. Then install **Spreadconnect by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Spreadconnect MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Spreadconnect API key**. See [Before you connect](https://usefulapi.io/spod/#setup) for where to find it.

### Do I put my Spreadconnect key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spreadconnect API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Spreadconnect credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Spreadconnect API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Spreadconnect.

### Can the AI change my Spreadconnect data?

Yes, if you approve it. 7 of the 19 Spreadconnect tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spod_usage_status` is free). They do not change the limits of the Spreadconnect API, which still apply. Each subscription covers this Spreadconnect server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spod_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spod_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spod_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Spreadconnect tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spod_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Spreadconnect MCP server page](https://usefulapi.io/spod/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
