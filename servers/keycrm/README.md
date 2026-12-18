# keyCRM MCP server

> Read orders, buyers, products and pipeline cards; add or remove order tags in keyCRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by keyCRM).

- Server URL: https://keycrm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/keycrm/

## Connect keyCRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name keyCRM by UsefulAPI, URL https://keycrm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=keyCRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkeycrm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http keycrm https://keycrm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install keycrm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'keyCRM by UsefulAPI' https://keycrm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add keycrm --url https://keycrm.usefulapi.io/mcp`, then `codex mcp login keycrm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name keyCRM by UsefulAPI, URL https://keycrm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name keyCRM by UsefulAPI, URL https://keycrm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://keycrm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **keyCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In keyCRM, open **Settings → General**, then copy the key in the **API key** line or click **Generate API key** (account owner or admin). Your key is used only to call the keyCRM API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which orders are still unfulfilled, and who ordered them?
- Show the products in order 1234 and their current stock levels.
- List the buyers who placed an order in the last 7 days.
- Add the 'VIP' tag to order 1234.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this keyCRM server only.

## Tools (20)

### Read only (13)

- `keycrm_list_orders`: List orders. List orders with filters. For unfulfilled orders, first call keycrm\_list\_order\_statuses, then pass the status id here. Use include=buyer,products.offer,status to get the customer and products in one call. One page per call; keyCRM allows 20 requests per minute per key.
- `keycrm_get_order`: Get an order. Get one order by id, with its products, buyer, status, payments and shipping when included.
- `keycrm_list_order_statuses`: List order statuses. List the active order statuses with their ids and names. Call this first to find the status id for unfulfilled or new orders.
- `keycrm_list_order_sources`: List order sources. List order sources (sales channels) with their ids.
- `keycrm_list_order_tags`: List order tags. List order tags with their ids, for keycrm\_add\_order\_tag and keycrm\_remove\_order\_tag.
- `keycrm_list_buyers`: List buyers. List buyers (customers) with filters by id, phone, email or date. Use include=company,manager,loyalty for related data.
- `keycrm_get_buyer`: Get a buyer. Get one buyer (customer) by id.
- `keycrm_list_products`: List products. List catalog products with filters by id, category or archive status. Use include=custom\_fields for custom fields.
- `keycrm_get_product`: Get a product. Get one catalog product by id.
- `keycrm_list_offers`: List product variants. List product variants (offers) with their ids and SKUs.
- `keycrm_list_stock_levels`: List stock levels. List stock levels per product variant. Set details=true to get the stock per warehouse.
- `keycrm_list_pipeline_cards`: List pipeline cards. List sales pipeline cards (deals) with filters by pipeline, status, source or date.
- `keycrm_list_users`: List users. List team users (managers) with their ids, roles and status. Match a user id to the manager of an order from keycrm\_list\_orders with include=manager.

### Changes data (3)

- `keycrm_create_order`: Create a sales order. Create one order with a buyer and line items. Confirm the source, buyer, items and prices first. Use the original order number as source\_uuid when importing an order.
- `keycrm_add_order_tag`: Add a tag to an order. WRITE: add an existing tag to an order. Changes the order in the customer's keyCRM account. Get tag ids from keycrm\_list\_order\_tags.
- `keycrm_remove_order_tag`: Remove a tag from an order. WRITE: remove a tag from an order in the customer's keyCRM account. The tag itself is kept.

### Your UsefulAPI plan (4)

- `keycrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `keycrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the keyCRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `keycrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for keyCRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `keycrm_cancel_subscription`: Cancel the paid plan. Cancel every paid keyCRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run keycrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with keyCRM in Claude or ChatGPT?

Find unfulfilled orders. Check the products and stock of an order. Look up buyers and their managers. Review pipeline deals. Add or remove an order tag. See [what you can do](https://usefulapi.io/keycrm/#uses) for the details.

### Is this an official keyCRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by keyCRM. The server calls the keyCRM API with your own keyCRM access, so it sees only the data that your account can see.

### How do I connect keyCRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **keyCRM by UsefulAPI** and the URL `https://keycrm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **keyCRM API key**. Then turn on **keyCRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http keycrm https://keycrm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/keycrm/#connect).

### How do I connect keyCRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **keyCRM by UsefulAPI** and the URL `https://keycrm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **keyCRM API key**. Then install **keyCRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted keyCRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **keyCRM API key**. See [Before you connect](https://usefulapi.io/keycrm/#setup) for where to find it.

### Do I put my keyCRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **keyCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my keyCRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the keyCRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in keyCRM.

### Can the AI change my keyCRM data?

Yes, if you approve it. 3 of the 16 keyCRM tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`keycrm_usage_status` is free). They do not change the limits of the keyCRM API, which still apply. Each subscription covers this keyCRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `keycrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `keycrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `keycrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a keyCRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `keycrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [keyCRM MCP server page](https://usefulapi.io/keycrm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
