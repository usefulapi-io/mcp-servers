# Skroutz MCP server

> Read orders and FBS orders; create FBS orders; validate and update inventory in Skroutz. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Skroutz).

- Server URL: https://skroutz.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/skroutz/

## Connect Skroutz to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Skroutz by UsefulAPI, URL https://skroutz.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Skroutz%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fskroutz.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http skroutz https://skroutz.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install skroutz@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Skroutz by UsefulAPI' https://skroutz.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add skroutz --url https://skroutz.usefulapi.io/mcp`, then `codex mcp login skroutz`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Skroutz by UsefulAPI, URL https://skroutz.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Skroutz by UsefulAPI, URL https://skroutz.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://skroutz.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Skroutz Orders and FBS API token**, **Skroutz Products API token** and **Confirm both tokens belong to the same Skroutz shop**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the ecommerce token in Merchant Panel → Merchants → Services → Skroutz Marketplace. Create the inventory token in Merchants → Products → Feed Updates. Skroutz uses separate tokens for these scopes; the merchant plan must include API access. Keep the ecommerce token stable: Skroutz does not document a stable merchant ID through these endpoints, so replacing that token creates a new UsefulAPI billing identity. Rotating the Products token alone does not change it.

## Example requests

- Show me the FBS purchase orders that are still overdue.
- Look up Skroutz order 191128-1234567 and show its available actions.
- List the products currently available for Fulfilled by Skroutz.
- Validate this inventory batch before changing the shop's prices and quantities.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Skroutz server only.

## Tools (17)

### Read only (8)

- `skroutz_get_order`: Get a Skroutz order. Retrieve one Smart Cart order by its Skroutz order code. The Orders API does not provide a list-orders endpoint; use the code from the merchant panel or an incoming order webhook. Set include\_action\_options immediately before a reschedule/relocate workflow to fetch fresh time-sensitive choices.
- `skroutz_list_fbs_products`: List FBS products. List the shop's products available for Fulfilled by Skroutz, with pagination metadata.
- `skroutz_list_fbs_purchase_orders`: List FBS purchase orders. List the shop's Fulfilled by Skroutz purchase orders. Returns the current page and Skroutz pagination metadata.
- `skroutz_get_fbs_purchase_order_lines`: Get FBS purchase order lines. Retrieve the line items for a Fulfilled by Skroutz purchase order by its code.
- `skroutz_list_fbs_suppliers`: List FBS suppliers. List the shop's Fulfilled by Skroutz suppliers with pagination metadata.
- `skroutz_validate_inventory_batch`: Validate Skroutz inventory batch. Validate product inventory updates without applying them. This connector accepts up to 25 products and five variations per product; use this dry-run endpoint before a bulk update.
- `skroutz_get_inventory_batch_status`: Get Skroutz inventory batch status. Get a page of product and variation outcomes for a Skroutz inventory batch. Results are returned in bounded pages so large batches are not truncated.
- `skroutz_fbs_purchase_order_report`: FBS purchase order completion report. Summarize FBS purchase orders created within an inclusive date range, grouped by creation month: total orders, received orders, pending orders, and overdue pending orders. Reads every page up to 25 pages of 100; complete=false means the cap was reached. Free plan sees the five most important month rows; paid plans receive the full report. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (5)

- `skroutz_create_fbs_purchase_order`: Create FBS purchase order. Create one Fulfilled by Skroutz purchase order for a supplier and its product line items. This creates a real order in the merchant account; review the supplier, date and quantities before calling.
- `skroutz_create_fbs_supplier`: Create FBS supplier. Create one supplier record for Fulfilled by Skroutz. Confirm the supplier details before calling.
- `skroutz_update_fbs_supplier`: Update FBS supplier. Update selected fields on one Fulfilled by Skroutz supplier. Omitted fields remain unchanged.
- `skroutz_update_product`: Update one Skroutz product. Set price, quantity, enabled state and optionally availability of ONE product and up to five of its variations. Price is integer cents. Quantity, enabled and price are all required and replace the current values, so ask the user for every value and confirm them before calling. The server validates the update with Skroutz first and sends nothing if validation fails. Null or omitted availability keeps the current one; Skroutz skips an availability text it does not recognize and ignores the availability of size variations. Skroutz applies the change in the background: poll skroutz\_get\_inventory\_batch\_status with the returned id. For several products use skroutz\_update\_inventory\_batch. Skroutz API: POST /merchants/products/batch/validations, then POST /merchants/products/batch.
- `skroutz_update_inventory_batch`: Update Skroutz inventory batch. Apply price, quantity, availability, or enabled-state changes to up to 25 products and five variations per product (for one product use skroutz\_update\_product). Hosted calls require a Pro+ plan; Pro+ confirms each batch, and Max can run it unattended with Autonomous access. Local stdio calls send directly to Skroutz. Validate first and confirm every value; reuse request\_id only when retrying the same intended batch after an uncertain result. Price is integer cents. Skroutz only applies nonblank availability values it recognizes; null preserves current availability, and size-variant availability is not applied. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).

### Your UsefulAPI plan (4)

- `skroutz_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `skroutz_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Skroutz tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `skroutz_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Skroutz (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `skroutz_cancel_subscription`: Cancel the paid plan. Cancel every paid Skroutz subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run skroutz\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Skroutz in Claude or ChatGPT?

Look up an order and its available actions. Review FBS purchase orders and their lines. Report purchase order completion by month. Create a purchase order for a supplier. Validate and apply an inventory batch. See [what you can do](https://usefulapi.io/skroutz/#uses) for the details.

### Is this an official Skroutz product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Skroutz. The server calls the Skroutz API with your own Skroutz access, so it sees only the data that your account can see.

### How do I connect Skroutz to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Skroutz by UsefulAPI** and the URL `https://skroutz.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Skroutz Orders and FBS API token**, **Skroutz Products API token** and **Confirm both tokens belong to the same Skroutz shop**. Then turn on **Skroutz by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http skroutz https://skroutz.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/skroutz/#connect).

### How do I connect Skroutz to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Skroutz by UsefulAPI** and the URL `https://skroutz.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Skroutz Orders and FBS API token**, **Skroutz Products API token** and **Confirm both tokens belong to the same Skroutz shop**. Then install **Skroutz by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Skroutz MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Skroutz Orders and FBS API token**, **Skroutz Products API token** and **Confirm both tokens belong to the same Skroutz shop**. See [Before you connect](https://usefulapi.io/skroutz/#setup) for where to find them.

### Do I put my Skroutz key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Skroutz Orders and FBS API token**, **Skroutz Products API token** and **Confirm both tokens belong to the same Skroutz shop**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Skroutz credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Skroutz API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Skroutz.

### Can the AI change my Skroutz data?

Yes, if you approve it. 5 of the 13 Skroutz tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`skroutz_usage_status` is free). They do not change the limits of the Skroutz API, which still apply. Each subscription covers this Skroutz server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `skroutz_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `skroutz_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `skroutz_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Skroutz tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `skroutz_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Skroutz MCP server page](https://usefulapi.io/skroutz/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
