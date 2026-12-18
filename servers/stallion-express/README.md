# Stallion Express MCP server

> Quote rates, buy labels, track parcels and manage orders in Stallion Express. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Stallion Express).

- Server URL: https://stallion-express.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/stallion-express/

## Connect Stallion Express to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Stallion Express by UsefulAPI, URL https://stallion-express.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Stallion%20Express%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstallion-express.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http stallion-express https://stallion-express.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install stallion-express@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Stallion Express by UsefulAPI' https://stallion-express.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add stallion-express --url https://stallion-express.usefulapi.io/mcp`, then `codex mcp login stallion-express`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Stallion Express by UsefulAPI, URL https://stallion-express.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Stallion Express by UsefulAPI, URL https://stallion-express.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://stallion-express.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Stallion Express API token** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Stallion under **Settings → Integrations → API** and tick only the scopes you need (for example shipments:read, rates:read, tracking:read; add shipments:write and labels:create to let the assistant create shipments and buy labels, which charges your credit balance). The token is used only to call the Stallion Express API on your behalf; it is never shown to anyone.

## Example requests

- What would it cost to ship a 2 lb parcel from my account to Vancouver V6B 1A1?
- Which of my shipments are still in transit, and where is tracking number 9400111899223765302514?
- Create a shipment for Jane Doe in Toronto, quote the rates and buy the cheapest tracked label.
- How much credit is left, and what were my last 20 label charges?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Stallion Express server only.

## Tools (32)

### Read only (17)

- `stallion_list_shipments`: List shipments. List shipments (newest first) with status (incomplete, ready, processing, in\_transit, delivered, voided), tracking number, service, addresses, packages, rate paid and label link. Filter by status, creation date, ship code, tracking number or your order id. Needs scope shipments:read.
- `stallion_get_shipment`: Get shipment. One shipment by numeric id or ship code: status, tracking number, addresses, packages, customs items, selected service, rate, tax and total paid, label link (valid 30 minutes). Needs scope shipments:read.
- `stallion_get_shipment_rates`: Get rates for a shipment. Quote the carrier services and prices (subtotal, tax, total, currency, estimated delivery days) for an existing shipment. Services that timed out or do not serve the lane are listed in excluded\_services. Read-only: nothing is bought. Needs scope rates:read.
- `stallion_quote_rates`: Quote rates from shipment details. Quote carrier services and prices for a recipient address and packages without creating a shipment. Read-only: nothing is created or bought. Needs scope rates:read.
- `stallion_estimate_rates`: Estimate rates from a postal code. Estimate prices from only the destination country + postal code and the package weight/size: no street address needed (cart or checkout estimates). Read-only: nothing is created or bought. Needs scope rates:read.
- `stallion_get_label`: Get purchased label. Re-fetch the label of a shipment whose label was already bought: a signed PDF link (valid 30 minutes), tracking number and the rate paid. Nothing is charged. Needs scope labels:create or shipments:read.
- `stallion_get_tracking`: Get tracking. Tracking for a shipment of this account by carrier tracking number or ship code: carrier, service, destination, tracking page link, current status and the events (status, description, location, time). Needs scope tracking:read.
- `stallion_list_orders`: List orders. List imported/pre-shipment orders (awaiting\_shipment, shipped, on\_hold, voided) with customer, items, weight, value and tags. Filter by status, store, tag, creation date or order number. Needs scope orders:read.
- `stallion_get_order`: Get order. One order by id: customer, items, weight, value, status, tags and note. Needs scope orders:read.
- `stallion_list_products`: List products. List the product catalog used for customs: sku, title, value, weight, country of origin, HS code and DDP status. Search by text. Needs scope products:read.
- `stallion_get_product`: Get product. One product by SKU: customs fields, manufacturer details and DDP classification status. Needs scope products:read.
- `stallion_validate_address`: Validate address. Check a recipient address before shipping: valid or not, the normalized address and warnings. Read-only. Needs scope addresses:validate.
- `stallion_list_postage_types`: List postage types. The carrier services (postage types) enabled for this account. Any valid token works.
- `stallion_list_locations`: List drop-off locations. Stallion Express branches and partner drop-off sites with their addresses (shared by all accounts). Any valid token works.
- `stallion_list_boxes`: List box presets. Saved package/box presets (name, dimensions, weight). Needs scope boxes:read.
- `stallion_get_credit_balance`: Get credit balance. The account's credit balance (labels are paid from it): balance, currency, per-currency balances and the billing currency mode. Needs scope credits:read.
- `stallion_list_transactions`: List transactions. Credit and billing transactions (label purchases, top-ups, carrier adjustments) newest first. Filter by date range or text. Needs scope billing:read.

### Changes data (11)

- `stallion_create_shipment`: Create draft shipment. WRITE: create ONE draft shipment (status incomplete) from a recipient address and packages. It costs nothing and buys no label: use stallion\_get\_shipment\_rates to pick a service, then stallion\_buy\_label. Needs scope shipments:write.
- `stallion_void_shipment`: Void shipment. WRITE: void a shipment so its label can no longer be used (the carrier/Stallion refund rules apply). Fails with a conflict when the shipment is not voidable (for example already in transit). Cannot be undone. Needs scope shipments:void.
- `stallion_buy_label`: Buy label for a shipment. WRITE, SPENDS MONEY: buy the label for an existing draft shipment with the chosen service. The price is charged to the account's credit balance immediately; a label can only be undone with stallion\_void\_shipment while it is still voidable. Get the service from stallion\_get\_shipment\_rates and confirm the price with the user first. Returns the label link (PDF), tracking number and the rate charged. Needs scope labels:create.
- `stallion_create_label`: Create shipment and buy label. WRITE, SPENDS MONEY: create a shipment and buy its label in one step. The price is charged to the account's credit balance immediately. Omitting service buys the cheapest tracked service. Quote with stallion\_quote\_rates and confirm the price with the user first. Returns the label link (PDF), tracking number and the rate charged. Needs scope labels:create.
- `stallion_schedule_pickup`: Schedule carrier pickup. WRITE: book a carrier pickup for a COURIER shipment (type courier) that already has a purchased label. Availability depends on the carrier, postal code and time of day. Needs scope pickups:write.
- `stallion_cancel_pickup`: Cancel carrier pickup. WRITE: cancel a scheduled carrier pickup. Needs scope pickups:write.
- `stallion_create_order`: Create order. WRITE: add a pre-shipment order (it is not shipped and costs nothing). Orders from connected stores arrive on their own; use this for manual orders. Needs scope orders:write.
- `stallion_update_order`: Update order. WRITE: change fields of an order (partial update: only the fields you pass change; items and tag\_ids, when passed, replace the whole list). Needs scope orders:write.
- `stallion_delete_order`: Delete order. WRITE: permanently delete an order. Stallion only allows it before the order is linked to a non-voided shipment. Cannot be undone. Needs scope orders:write.
- `stallion_create_product`: Create product. WRITE: add a product (customs data) to the catalog. The SKU must be new: an existing SKU returns a conflict (use stallion\_update\_product). Needs scope products:write.
- `stallion_update_product`: Update product. WRITE: update the product with this SKU (title is required; the other fields you pass are changed). Needs scope products:write.

### Your UsefulAPI plan (4)

- `stallion_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `stallion_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Stallion Express tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `stallion_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Stallion Express (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `stallion_cancel_subscription`: Cancel the paid plan. Cancel every paid Stallion Express subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run stallion\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Stallion Express in Claude or ChatGPT?

Compare carrier prices before shipping. Track parcels and check shipment status. Create a shipment and buy its label. Void a shipment bought by mistake. Work through imported orders. Check the credit balance and charges. See [what you can do](https://usefulapi.io/stallion-express/#uses) for the details.

### Is this an official Stallion Express product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Stallion Express. The server calls the Stallion Express API with your own Stallion Express access, so it sees only the data that your account can see.

### How do I connect Stallion Express to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Stallion Express by UsefulAPI** and the URL `https://stallion-express.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Stallion Express API token** and **Environment**. Then turn on **Stallion Express by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http stallion-express https://stallion-express.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/stallion-express/#connect).

### How do I connect Stallion Express to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Stallion Express by UsefulAPI** and the URL `https://stallion-express.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Stallion Express API token** and **Environment**. Then install **Stallion Express by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Stallion Express MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Stallion Express API token** and **Environment**. See [Before you connect](https://usefulapi.io/stallion-express/#setup) for where to find them.

### Do I put my Stallion Express key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Stallion Express API token** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Stallion Express credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Stallion Express API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Stallion Express.

### Can the AI change my Stallion Express data?

Yes, if you approve it. 11 of the 28 Stallion Express tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`stallion_usage_status` is free). They do not change the limits of the Stallion Express API, which still apply. Each subscription covers this Stallion Express server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `stallion_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `stallion_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `stallion_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Stallion Express tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `stallion_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Stallion Express MCP server page](https://usefulapi.io/stallion-express/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
