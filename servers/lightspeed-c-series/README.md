# Lightspeed eCom C-Series MCP server

> Read orders, products, variants, customers, shipments and invoices in Lightspeed eCom C-Series. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lightspeed eCom C-Series).

- Server URL: https://lightspeed-c-series.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lightspeed-c-series/

## Connect Lightspeed eCom C-Series to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lightspeed eCom C-Series by UsefulAPI, URL https://lightspeed-c-series.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lightspeed%20eCom%20C-Series%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flightspeed-c-series.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lightspeed-c-series https://lightspeed-c-series.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lightspeed-c-series@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lightspeed eCom C-Series by UsefulAPI' https://lightspeed-c-series.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lightspeed-c-series --url https://lightspeed-c-series.usefulapi.io/mcp`, then `codex mcp login lightspeed-c-series`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lightspeed eCom C-Series by UsefulAPI, URL https://lightspeed-c-series.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lightspeed eCom C-Series by UsefulAPI, URL https://lightspeed-c-series.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lightspeed-c-series.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API cluster**, **Shop language**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the C-Series back office open **Settings → Store Settings → Developers → New API key**. Name and enable the key, select the read permissions you need, then copy the API key and secret. API access requires an eligible Lightspeed plan (Advanced or Professional). Choose your shop's API cluster and an enabled two-letter language. This is for C-Series webshops; Retail R-Series, X-Series and eCom E-Series use different connectors. Your credentials are used only to call Lightspeed on your behalf; they are never shown in replies.

## Example requests

- Show the latest orders in my C-Series shop and their product lines.
- List products and inspect variant stock and prices.
- Find a customer from the customer list and read their details.
- Show shipments and invoices for my shop.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Lightspeed eCom C-Series server only.

## Tools (26)

### Read only (22)

- `lightspeedcseries_get_shop`: Get shop. Shop details for the connected eCom C-Series store.
- `lightspeedcseries_get_account`: Get account. Account details for the connected API key.
- `lightspeedcseries_get_permissions`: Get API permissions. The read/write permissions granted to this API key.
- `lightspeedcseries_get_rate_limit`: Get API rate limit. The current account API rate-limit information.
- `lightspeedcseries_list_products`: List products. Read a page of products from the connected C-Series shop. Returns the vendor's products envelope.
- `lightspeedcseries_get_product`: Get product. Read one product by its numeric id.
- `lightspeedcseries_list_variants`: List variants. Read a page of variants from the connected C-Series shop. Returns the vendor's variants envelope.
- `lightspeedcseries_get_variant`: Get product variant. Read one product variant by its numeric id.
- `lightspeedcseries_list_orders`: List orders. Read a page of orders from the connected C-Series shop. Returns the vendor's orders envelope.
- `lightspeedcseries_get_order`: Get order. Read one order by its numeric id.
- `lightspeedcseries_list_customers`: List customers. Read a page of customers from the connected C-Series shop. Returns the vendor's customers envelope.
- `lightspeedcseries_get_customer`: Get customer. Read one customer by its numeric id.
- `lightspeedcseries_list_shipments`: List shipments. Read a page of shipments from the connected C-Series shop. Returns the vendor's shipments envelope.
- `lightspeedcseries_get_shipment`: Get shipment. Read one shipment by its numeric id.
- `lightspeedcseries_list_invoices`: List invoices. Read a page of invoices from the connected C-Series shop. Returns the vendor's invoices envelope.
- `lightspeedcseries_get_invoice`: Get invoice. Read one invoice by its numeric id.
- `lightspeedcseries_list_categories`: List categories. Read a page of categories from the connected C-Series shop. Returns the vendor's categories envelope.
- `lightspeedcseries_get_category`: Get category. Read one category by its numeric id.
- `lightspeedcseries_list_brands`: List brands. Read a page of brands from the connected C-Series shop. Returns the vendor's brands envelope.
- `lightspeedcseries_get_brand`: Get brand. Read one brand by its numeric id.
- `lightspeedcseries_list_order_products`: List order products. Read the product lines of an order.
- `lightspeedcseries_list_languages`: List shop languages. Read the languages enabled on this C-Series shop.

### Your UsefulAPI plan (4)

- `lightspeedcseries_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lightspeedcseries_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lightspeed eCom C-Series tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lightspeedcseries_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lightspeed eCom C-Series (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lightspeedcseries_cancel_subscription`: Cancel the paid plan. Cancel every paid Lightspeed eCom C-Series subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lightspeedcseries\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lightspeed eCom C-Series in Claude or ChatGPT?

Show the latest orders and their lines. Check variant stock and prices. Find a customer. Review shipments and invoices. Check API permissions and rate limit. See [what you can do](https://usefulapi.io/lightspeed-c-series/#uses) for the details.

### Is this an official Lightspeed eCom C-Series product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lightspeed eCom C-Series. The server calls the Lightspeed eCom C-Series API with your own Lightspeed eCom C-Series access, so it sees only the data that your account can see.

### How do I connect Lightspeed eCom C-Series to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lightspeed eCom C-Series by UsefulAPI** and the URL `https://lightspeed-c-series.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API cluster**, **Shop language**, **API key** and **API secret**. Then turn on **Lightspeed eCom C-Series by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lightspeed-c-series https://lightspeed-c-series.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lightspeed-c-series/#connect).

### How do I connect Lightspeed eCom C-Series to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lightspeed eCom C-Series by UsefulAPI** and the URL `https://lightspeed-c-series.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API cluster**, **Shop language**, **API key** and **API secret**. Then install **Lightspeed eCom C-Series by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lightspeed eCom C-Series MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API cluster**, **Shop language**, **API key** and **API secret**. See [Before you connect](https://usefulapi.io/lightspeed-c-series/#setup) for where to find them.

### Do I put my Lightspeed eCom C-Series key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API cluster**, **Shop language**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lightspeed eCom C-Series credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lightspeed eCom C-Series API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lightspeed eCom C-Series.

### Can the AI change my Lightspeed eCom C-Series data?

All 22 Lightspeed eCom C-Series tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lightspeedcseries_usage_status` is free). They do not change the limits of the Lightspeed eCom C-Series API, which still apply. Each subscription covers this Lightspeed eCom C-Series server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lightspeedcseries_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lightspeedcseries_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lightspeedcseries_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lightspeed eCom C-Series tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lightspeedcseries_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lightspeed eCom C-Series MCP server page](https://usefulapi.io/lightspeed-c-series/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
