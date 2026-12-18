# Printify MCP server

> Read shops, catalog blueprints, print providers, products and orders; create and publish products. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Printify).

- Server URL: https://printify.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/printify/

## Connect Printify to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Printify by UsefulAPI, URL https://printify.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Printify%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprintify.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http printify https://printify.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install printify@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Printify by UsefulAPI' https://printify.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add printify --url https://printify.usefulapi.io/mcp`, then `codex mcp login printify`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Printify by UsefulAPI, URL https://printify.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Printify by UsefulAPI, URL https://printify.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://printify.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Printify API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Printify → **My profile → Connections → API tokens** with access to the shops and operations you intend to use. Before creating orders, set the specific API store to **Manual order approval**; otherwise Printify may send them to production automatically. For signed shipment webhooks, optionally enter the same signing secret already configured in your receiver. The secret is stored securely with this connection and is never returned by tools. Copies remain drafts until separately published.

## Example requests

- Which orders in my shop are still in production?
- Show tracking numbers for shipped orders in my shop.
- Which products do I have in my shop, and which are not published yet?
- Show the t-shirts in my shop and the size and color options for each.
- Preview copying all products from one of my Printify shops to another, preserving artwork and prices.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Printify server only.

## Tools (34)

### Read only (18)

- `printify_write_operation_status`: Check write operation. Read the persistent state and known resource IDs for an operation on this connection in a shop authorized by the current token. Does not create, submit, update or delete anything. Reconcile an uncertain attempt before doing further writes or rotating the token; operation history is scoped to the original connection identity.
- `printify_copy_status`: Check product copy progress. Read a durable product-copy job's progress, target mappings, failures and uncertain writes. Verifies that the current token can access both shops. Does not create or retry products.
- `printify_list_shops`: List shops. List all shops connected to the Printify account. This is the entry point — each shop's `id` is required by the product, order and webhook tools.
- `printify_list_products`: List products. List products in a shop (paginated). Each product is a summary: id, title, tags, visibility, lock state, blueprint and print provider, dates, external link, variant counts with the price range of enabled variants (cents) and the default image. For description, variant ids and prices, images and print areas call printify\_get\_product, or pass full: true (one full product can be 50k+ characters, so keep limit small).
- `printify_get_product`: Get product. Get a single product's full details (variants, images, print areas, publish status).
- `printify_list_orders`: List orders. List orders in a shop (paginated), optionally filtered by status or SKU.
- `printify_get_order`: Get order. Get a single order's full details, including `shipments` (carrier + tracking numbers).
- `printify_calculate_shipping`: Calculate shipping. Get a shipping price quote for a set of line items to a destination address. Non-destructive — it only prices, it does NOT place an order. `line_items` is an array where each item is one of {product\_id, variant\_id, quantity}, {print\_provider\_id, blueprint\_id, variant\_id, quantity}, or {sku, quantity}. `address_to` is the destination (first\_name, last\_name, email, phone, country, region, address1, address2, city, zip, company).
- `printify_list_catalog_blueprints`: List catalog blueprints. List blueprints (product types, e.g. 'Unisex T-Shirt') in the Printify catalog, one page at a time. Returns {blueprints, total, returned, next\_offset}; next\_offset is null on the last page, otherwise pass it as offset to get the next page. Default 25 per page, max 100. Printify REST: GET /v1/catalog/blueprints.json (the full list is fetched once, then sliced).
- `printify_get_blueprint`: Get blueprint. Get a single catalog blueprint's details.
- `printify_get_print_providers`: Get blueprint print providers. List the print providers that can produce a given blueprint.
- `printify_get_variants`: Get variants. List the variants (sizes, colors) a print provider offers for a blueprint, one page at a time. Returns the vendor object with `variants` limited to this page, plus total, returned and next\_offset (null on the last page; pass it as offset for the next page). Default 25 variants per page, max 100. Printify REST: GET /v1/catalog/blueprints/{blueprint\_id}/print\_providers/{print\_provider\_id}/variants.json (the full list is fetched once, then sliced).
- `printify_list_print_providers`: List print providers. List all print providers in the Printify catalog.
- `printify_list_webhooks`: List webhooks. List the webhooks configured for a shop.
- `printify_list_support_requests`: List order support requests. Read the support requests (reprint, refund, address change, issues) raised against an order. Pass support\_request\_id to read one. Read-only: opens no request.
- `printify_get_personalization_options`: Get personalization options. List the buyer personalization fields of a product: field\_id, label, type (textbox or image) and text character\_limit. Read-only.
- `printify_get_personalization_preview`: Get personalization preview. Read a personalization preview task: status (pending, processing, completed, failed, corrupt) and, once completed, its mockups with image src URLs. Read-only. Tasks expire 7 days after creation.
- `printify_list_uploads`: List uploads. List images uploaded to the account's media library (paginated).

### Changes data (12)

- `printify_create_order`: Preview or create an unsubmitted order. WRITE: preview an order of existing enabled product variants in an API/custom-integration store. Set this exact store to Manual approval in Printify BEFORE confirmation, then pass manual\_approval\_confirmed:true, confirm:true and the approved preview\_hash. The API cannot verify Manual approval; auto-approval can otherwise cause production/charges. Persistent operation\_id prevents automatic duplicate creation. Does not submit production or send shipping notifications.
- `printify_send_to_production`: Preview or submit an order to production. WRITE: separately preview and approve production of an existing order, including its destination and fulfillment costs. Can charge your linked Printify payment method. Requires production\_charge\_approved:true, confirm:true and preview\_hash; use the same operation\_id for retries. Uncertain submissions are never replayed.
- `printify_create_webhook`: Preview or create a signed order webhook. WRITE: preview an order/shipment topic and HTTPS receiver; confirm with preview\_hash to register it. Uses the signing secret configured securely on the connection, never a tool argument or result. Shares event data with that receiver. Verify X-Pfy-Signature at your receiver; API acceptance is not proof of signature delivery. Duplicate/uncertain attempts are not blindly replayed.
- `printify_delete_webhook`: Preview or delete a webhook. WRITE: preview a shop's selected webhook, check expected\_host against its destination, then confirm with preview\_hash to delete only that webhook. Uses Printify's required host query safeguard and persistent operation deduplication.
- `printify_update_product_prices`: Preview or update variant retail prices. WRITE: preview integer-cent retail price changes on selected variants. Confirm with preview\_hash to update Printify, preserving all other variants, flags, SKUs and defaults; verify readback. Does not publish to an external sales channel. Reuse operation\_id rather than blindly repeating an uncertain update.
- `printify_upload_image`: Preview or upload an image. WRITE: add artwork to the account's Printify media library, from a public HTTPS url (Printify downloads it) or plain base64 contents up to about 2.9 MB. Preview first, then confirm with preview\_hash; reuse operation\_id on a retry. Returns the image id for printify\_create\_product.
- `printify_create_product`: Preview or create a draft product. WRITE: create a draft product from a catalog blueprint and print provider, with the variants to sell (retail price in cents) and the artwork placements. Positions come from printify\_get\_variants placeholders; an embroidery position (for example on caps) selects embroidery. The preview checks every variant, position and image against the catalog and media library. Confirm with preview\_hash; reuse operation\_id on a retry. Never publishes or orders: use printify\_publish\_product separately.
- `printify_create_personalization`: Preview or create personalization configuration. WRITE: preview, then confirm with preview\_hash, a buyer personalization configuration for one product variant. Items use field\_ids from printify\_get\_personalization\_options (textbox text, or https image\_url). Stores it at Printify; creates no order and never sends buyer approval, so the merchant reviews any order that uses it. Read warnings in the reply: an item that could not be applied is listed by field\_id. Reuse operation\_id on a retry.
- `printify_request_personalization_preview`: Preview or request personalization mockups. WRITE: preview, then confirm with preview\_hash, a queued mockup render of the personalized product for selected variants. Changes no order, price or product. Poll printify\_get\_personalization\_preview with the returned task\_id. Identical input returns the same task.
- `printify_copy_products`: Copy products between shops. Preview or copy selected products or a complete catalog between two Printify shops in the same account. Preserves title, description, blueprint/provider, variant IDs/prices/enabled flags, artwork IDs and print-area transforms. Preserves canvas side printing and image pattern rotation. This initial workflow does not copy tags, SKUs, channel IDs, publication state or generated mockups. Products with text/personalization layers are explicitly refused because their creation fields are read-only. Preview by default. confirm:true starts/resumes a durable bounded job; save job\_id and keep calling with that job\_id and confirm:true until complete. Duplicate prevention remembers copies made by this connector, including across restarts/jobs; pre-existing copies made elsewhere are not detected. An uncertain create is never automatically retried: inspect the target and use printify\_resolve\_copy. Do not change the source catalog during an all-products run. Requires shops.read/products.read/products.write. Confirmed copying requires the hosted connector's durable coordinator. Pro+ tool: needs an active Pro+ or Max plan for this server.
- `printify_resolve_copy`: Resolve an uncertain product copy. Resolve one failed or uncertain source product in a durable copy job. Provide an existing target\_product\_id to verify the exact supported fields against the checkpoint and record it as copied. Or set verified\_not\_created:true only after checking the target shop manually; this allows one future retry through printify\_copy\_products. Requires confirm:true, never creates/publishes/deletes anything itself. An ambiguous write must never be blindly retried. Pro+ tool: needs an active Pro+ or Max plan for this server.
- `printify_publish_product`: Publish product. Publish a product to the shop's connected sales channel (e.g. Shopify, Etsy). STATE-CHANGING: this locks the product and pushes the selected fields to the external store. The body is an object of booleans controlling which fields are published; all default to true.

### Your UsefulAPI plan (4)

- `printify_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `printify_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Printify tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `printify_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Printify (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `printify_cancel_subscription`: Cancel the paid plan. Cancel every paid Printify subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run printify\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Printify in Claude or ChatGPT?

Check order status and tracking numbers. Review your products and their publish status. Compare print providers and options for a product type. Get a shipping quote for items to an address. Publish a product to your sales channel. See [what you can do](https://usefulapi.io/printify/#uses) for the details.

### Is this an official Printify product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Printify. The server calls the Printify API with your own Printify access, so it sees only the data that your account can see.

### How do I connect Printify to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Printify by UsefulAPI** and the URL `https://printify.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Printify API token**. Then turn on **Printify by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http printify https://printify.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/printify/#connect).

### How do I connect Printify to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Printify by UsefulAPI** and the URL `https://printify.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Printify API token**. Then install **Printify by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Printify MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Printify API token**. See [Before you connect](https://usefulapi.io/printify/#setup) for where to find it.

### Do I put my Printify key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Printify API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Printify credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Printify API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Printify.

### Can the AI change my Printify data?

Yes, if you approve it. 12 of the 30 Printify tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`printify_usage_status` is free). They do not change the limits of the Printify API, which still apply. Each subscription covers this Printify server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `printify_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `printify_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `printify_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Printify tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `printify_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Printify MCP server page](https://usefulapi.io/printify/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
