# Tshirtgang MCP server

> Read blank products, production times and orders; create products and orders in Tshirtgang. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tshirtgang).

- Server URL: https://tshirtgang.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tshirtgang/

## Connect Tshirtgang to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tshirtgang by UsefulAPI, URL https://tshirtgang.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tshirtgang%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftshirtgang.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tshirtgang https://tshirtgang.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tshirtgang@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tshirtgang by UsefulAPI' https://tshirtgang.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tshirtgang --url https://tshirtgang.usefulapi.io/mcp`, then `codex mcp login tshirtgang`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tshirtgang by UsefulAPI, URL https://tshirtgang.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tshirtgang by UsefulAPI, URL https://tshirtgang.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tshirtgang.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tshirtgang API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Tshirtgang → **seller control panel → API** (/cp/api). The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which blank styles and colours can I print, and what do they cost?
- Create a product from this design URL in black, classic tee.
- Show me my orders that are still unpaid or processing.
- How many business days does a hoodie take to produce?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tshirtgang server only.

## Tools (10)

### Read only (4)

- `tshirtgang_get_available_products`: Get available blank products. List the blank catalogue: style, colour, size, price and stock for each printable combination. Narrow by style, colour or size; unfiltered calls can return thousands of rows. Tshirtgang API: GetAvailableProducts.
- `tshirtgang_list_products`: List my products. List the products in this seller's catalogue, with product\_id, title, style, colour, category and preview image. Use product\_id in tshirtgang\_create\_order. Tshirtgang API: GetSellerProducts.
- `tshirtgang_get_product_latency`: Get production time. Estimate production time in business days (before shipping) for each style, or for one style. Use it to show 'ships in X days'. Tshirtgang API: GetProductLatency.
- `tshirtgang_get_order_history`: Get order history. Read this seller's orders with status, recipient, item, price and tracking. Filter by order\_number for one order, or by order\_status. Pages hold up to 100 orders. Address fields are returned only to the key that placed the order. Tshirtgang API: GetSellerHistory.

### Changes data (2)

- `tshirtgang_create_product`: Create a product. Create a catalogue product from a public HTTPS PNG design. The product is made for every size priced for that style and colour. The image is fetched at call time; a bad URL rejects the call and creates nothing. Each call creates a new product. Tshirtgang API: CreateProduct.
- `tshirtgang_create_order`: Create an order. Submit a print-on-demand order that is paid from the seller account and shipped to a real recipient. Use product\_id from tshirtgang\_list\_products. Confirm the recipient, items and quantities with the user first. Repeating a market\_id1 returns the original order instead of a new one. Tshirtgang API: CreateOrder.

### Your UsefulAPI plan (4)

- `tshirtgang_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tshirtgang_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tshirtgang tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tshirtgang_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tshirtgang (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tshirtgang_cancel_subscription`: Cancel the paid plan. Cancel every paid Tshirtgang subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tshirtgang\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tshirtgang in Claude or ChatGPT?

Check blanks, colours and sizes. Estimate production time. Review orders. Create a product from a design. Place an order for a recipient. See [what you can do](https://usefulapi.io/tshirtgang/#uses) for the details.

### Is this an official Tshirtgang product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tshirtgang. The server calls the Tshirtgang API with your own Tshirtgang access, so it sees only the data that your account can see.

### How do I connect Tshirtgang to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tshirtgang by UsefulAPI** and the URL `https://tshirtgang.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tshirtgang API key**. Then turn on **Tshirtgang by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tshirtgang https://tshirtgang.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tshirtgang/#connect).

### How do I connect Tshirtgang to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tshirtgang by UsefulAPI** and the URL `https://tshirtgang.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tshirtgang API key**. Then install **Tshirtgang by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tshirtgang MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tshirtgang API key**. See [Before you connect](https://usefulapi.io/tshirtgang/#setup) for where to find it.

### Do I put my Tshirtgang key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tshirtgang API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tshirtgang credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tshirtgang API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tshirtgang.

### Can the AI change my Tshirtgang data?

Yes, if you approve it. 2 of the 6 Tshirtgang tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tshirtgang_usage_status` is free). They do not change the limits of the Tshirtgang API, which still apply. Each subscription covers this Tshirtgang server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tshirtgang_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tshirtgang_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tshirtgang_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tshirtgang tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tshirtgang_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tshirtgang MCP server page](https://usefulapi.io/tshirtgang/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
