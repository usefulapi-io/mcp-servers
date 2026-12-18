# Ongoing WMS MCP server

> Read stock, articles, orders, purchase and return orders; set order remarks in Ongoing WMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ongoing WMS).

- Server URL: https://ongoing-wms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ongoing-wms/

## Connect Ongoing WMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ongoing WMS by UsefulAPI, URL https://ongoing-wms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ongoing%20WMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fongoing-wms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ongoing-wms https://ongoing-wms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ongoing-wms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ongoing WMS by UsefulAPI' https://ongoing-wms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ongoing-wms --url https://ongoing-wms.usefulapi.io/mcp`, then `codex mcp login ongoing-wms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ongoing WMS by UsefulAPI, URL https://ongoing-wms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ongoing WMS by UsefulAPI, URL https://ongoing-wms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ongoing-wms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ongoing WMS API server**, **Warehouse name**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your administrator creates the API user under **Administration \> API for goods owners**. The warehouse is the name in your Ongoing WMS address (`https://api.ongoingsystems.se/**yourwarehouse**/`). Use a dedicated API user with only the rights the assistant needs. Your password is sent to Ongoing WMS on each call, as the API requires for HTTP Basic. Disable the API user in Ongoing WMS to stop access.

## Example requests

- Which goods owners can this API user see, and which warehouses exist?
- How many units of article 1001 do we hold per warehouse?
- List the open orders created today for goods owner 12.
- Set the remark of order 4711 to 'Customer asked for a Friday delivery'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ongoing WMS server only.

## Tools (20)

### Read only (15)

- `ongoingwms_list_goods_owners`: List goods owners. List the goods owners that the API user can see (id, name, comment). Call it first: list tools need a goodsOwnerId from here.
- `ongoingwms_get_goods_owner`: Get a goods owner. Get one goods owner by id: name, address, references and settings.
- `ongoingwms_list_warehouses`: List warehouses. List the warehouses in this Ongoing WMS system (id, code, name, address).
- `ongoingwms_list_articles`: List articles. List the articles (products) of one goods owner, with optional filters: article numbers, name text, class ids, stock and obsolete flags. Returns article data and stock balances. Use ongoingwms\_get\_article for one article.
- `ongoingwms_get_article`: Get an article. Get one article by its article system id: number, name, dimensions, classes and goods owner.
- `ongoingwms_get_inventory_per_warehouse`: Get stock per warehouse. Get the stock balances of a goods owner's articles, per warehouse. Use it to answer 'how many do we have, and where'.
- `ongoingwms_get_historical_inventory`: Get historical stock. Get the stock balances of a goods owner's articles on one past date (stockDate), optionally for one warehouse.
- `ongoingwms_list_article_items`: List article items. List the article items (single units with batch numbers and locations) of a goods owner, with optional filters: article numbers, locations, statuses, batches.
- `ongoingwms_list_orders`: List orders. List the customer orders of a goods owner, with optional filters: order numbers, goods owner order id, customer number, created or shipped time, status range. Returns order headers and lines. Use ongoingwms\_get\_order for one order.
- `ongoingwms_get_order`: Get an order. Get one customer order by its order id: header, customer, delivery data, order lines and parcels.
- `ongoingwms_list_purchase_orders`: List purchase orders. List the purchase orders (inbound goods) of a goods owner, with optional filters: numbers, article numbers, receive time, status range, expected in date.
- `ongoingwms_get_purchase_order`: Get a purchase order. Get one purchase order by its id: header, supplier, expected dates, order lines and received quantities.
- `ongoingwms_list_return_orders`: List return orders. List the return orders of a goods owner, with optional filters: return order numbers, customer order numbers, return date, status range.
- `ongoingwms_get_return_order`: Get a return order. Get one return order by its id: return info, the customer order and the returned lines.
- `ongoingwms_list_movements`: List stock movements. List the physical stock movements of a goods owner between two times, optionally between warehouses or for some articles.

### Changes data (1)

- `ongoingwms_update_order_remark`: Set an order remark. Set the remark of one order (at most 500 characters). It replaces the old remark. Nothing else on the order changes.

### Your UsefulAPI plan (4)

- `ongoingwms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ongoingwms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ongoing WMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ongoingwms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ongoing WMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ongoingwms_cancel_subscription`: Cancel the paid plan. Cancel every paid Ongoing WMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ongoingwms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ongoing WMS in Claude or ChatGPT?

Check stock per warehouse for an article. Review the customer orders of a goods owner. Follow inbound goods on purchase orders. Trace stock movements and past stock levels. Look up returns for a customer order. Set the remark on an order. See [what you can do](https://usefulapi.io/ongoing-wms/#uses) for the details.

### Is this an official Ongoing WMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ongoing WMS. The server calls the Ongoing WMS API with your own Ongoing WMS access, so it sees only the data that your account can see.

### How do I connect Ongoing WMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ongoing WMS by UsefulAPI** and the URL `https://ongoing-wms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ongoing WMS API server**, **Warehouse name**, **API user name** and **API user password**. Then turn on **Ongoing WMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ongoing-wms https://ongoing-wms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ongoing-wms/#connect).

### How do I connect Ongoing WMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ongoing WMS by UsefulAPI** and the URL `https://ongoing-wms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ongoing WMS API server**, **Warehouse name**, **API user name** and **API user password**. Then install **Ongoing WMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ongoing WMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ongoing WMS API server**, **Warehouse name**, **API user name** and **API user password**. See [Before you connect](https://usefulapi.io/ongoing-wms/#setup) for where to find them.

### Do I put my Ongoing WMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ongoing WMS API server**, **Warehouse name**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ongoing WMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ongoing WMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ongoing WMS.

### Can the AI change my Ongoing WMS data?

Yes, if you approve it. 1 of the 16 Ongoing WMS tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ongoingwms_usage_status` is free). They do not change the limits of the Ongoing WMS API, which still apply. Each subscription covers this Ongoing WMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ongoingwms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ongoingwms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ongoingwms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ongoing WMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ongoingwms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ongoing WMS MCP server page](https://usefulapi.io/ongoing-wms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
