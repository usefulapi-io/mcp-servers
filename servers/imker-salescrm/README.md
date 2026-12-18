# Imker SalesCRM MCP server

> Read products, orders and sales reports; create and change discount codes in Imker SalesCRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Imker SalesCRM).

- Server URL: https://imker-salescrm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/imker-salescrm/

## Connect Imker SalesCRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Imker SalesCRM by UsefulAPI, URL https://imker-salescrm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Imker%20SalesCRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fimker-salescrm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http imker-salescrm https://imker-salescrm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install imker-salescrm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Imker SalesCRM by UsefulAPI' https://imker-salescrm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add imker-salescrm --url https://imker-salescrm.usefulapi.io/mcp`, then `codex mcp login imker-salescrm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Imker SalesCRM by UsefulAPI, URL https://imker-salescrm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Imker SalesCRM by UsefulAPI, URL https://imker-salescrm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://imker-salescrm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shop subdomain** and **Imker SalesCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your shop subdomain is the part before **.salescrm.pl** in your shop address. Create the key in the shop admin under **Integracje → API**. Keys with the write_data scope can create and change discount codes. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which products in my shop are sold out, and which are still active?
- Show me the orders placed this week that are not paid yet.
- Create a 15 percent discount code for my newsletter subscribers, valid until the end of the month.
- What was my total revenue and order count for last month, by week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Imker SalesCRM server only.

## Tools (15)

### Read only (9)

- `imkersalescrm_list_products`: List products. List the products in the shop with price, VAT rate, active state, category and stock fields (in\_stock, reserved, available). Filter by active state, category or name/SKU.
- `imkersalescrm_get_product`: Get product. Get one product by id, with its full description, stock fields and category ids.
- `imkersalescrm_list_orders`: List orders. List orders with paging and filters: status id, internal status (placed, canceled, returned), payment status, date range, customer email, product id or SKU, and updated\_since to fetch only changed orders. Use updated\_since with the time of your last run to poll for changes.
- `imkersalescrm_get_order`: Get order. Get one order with its items, addresses, costs, notes and attributes. The uuid field is an access secret for the order's cart; do not share it.
- `imkersalescrm_list_order_statuses`: List order statuses. List the visible order statuses with their ids. Use an id when you filter orders by status.
- `imkersalescrm_list_delivery_types`: List delivery types. List the delivery types with their ids. Use an id in discount codes that cover delivery.
- `imkersalescrm_list_discount_codes`: List discount codes. List discount codes with type, value, limits, usage count, validity dates and active state. Filter by type, active state or code/name.
- `imkersalescrm_get_discount_code`: Get discount code. Get one discount code by id with all its rules.
- `imkersalescrm_get_sales_report`: Get sales report. Get the number and sum of orders placed in a date range (canceled and returned orders are left out), optionally grouped by day, week or month. The range may span up to 1830 days.

### Changes data (2)

- `imkersalescrm_create_discount_code`: Create discount code. Create a discount code that customers can use at checkout. It goes live at once unless start\_date is in the future. Needs a key with the write\_data scope.
- `imkersalescrm_update_discount_code`: Update discount code. Change a discount code. Send only the fields to change. Needs a key with the write\_data scope.

### Your UsefulAPI plan (4)

- `imkersalescrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `imkersalescrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Imker SalesCRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `imkersalescrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Imker SalesCRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `imkersalescrm_cancel_subscription`: Cancel the paid plan. Cancel every paid Imker SalesCRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run imkersalescrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Imker SalesCRM in Claude or ChatGPT?

Find sold-out and active products. Find unpaid orders from this week. Review order count and sales by period. Create a discount code for a campaign. Change the validity of a discount code. See [what you can do](https://usefulapi.io/imker-salescrm/#uses) for the details.

### Is this an official Imker SalesCRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Imker SalesCRM. The server calls the Imker SalesCRM API with your own Imker SalesCRM access, so it sees only the data that your account can see.

### How do I connect Imker SalesCRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Imker SalesCRM by UsefulAPI** and the URL `https://imker-salescrm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shop subdomain** and **Imker SalesCRM API key**. Then turn on **Imker SalesCRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http imker-salescrm https://imker-salescrm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/imker-salescrm/#connect).

### How do I connect Imker SalesCRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Imker SalesCRM by UsefulAPI** and the URL `https://imker-salescrm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shop subdomain** and **Imker SalesCRM API key**. Then install **Imker SalesCRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Imker SalesCRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shop subdomain** and **Imker SalesCRM API key**. See [Before you connect](https://usefulapi.io/imker-salescrm/#setup) for where to find them.

### Do I put my Imker SalesCRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shop subdomain** and **Imker SalesCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Imker SalesCRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Imker SalesCRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Imker SalesCRM.

### Can the AI change my Imker SalesCRM data?

Yes, if you approve it. 2 of the 11 Imker SalesCRM tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`imkersalescrm_usage_status` is free). They do not change the limits of the Imker SalesCRM API, which still apply. Each subscription covers this Imker SalesCRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `imkersalescrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `imkersalescrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `imkersalescrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Imker SalesCRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `imkersalescrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Imker SalesCRM MCP server page](https://usefulapi.io/imker-salescrm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
