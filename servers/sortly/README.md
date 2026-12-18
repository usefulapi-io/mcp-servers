# Sortly MCP server

> Search inventory items and folders, low-stock alerts, jobs and purchase orders, and update stock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sortly).

- Server URL: https://sortly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sortly/

## Connect Sortly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sortly by UsefulAPI, URL https://sortly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sortly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsortly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sortly https://sortly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sortly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sortly by UsefulAPI' https://sortly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sortly --url https://sortly.usefulapi.io/mcp`, then `codex mcp login sortly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sortly by UsefulAPI, URL https://sortly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sortly by UsefulAPI, URL https://sortly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sortly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sortly API secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate one in Sortly at [app.sortly.com/public-api](https://app.sortly.com/public-api) (Settings → Public API; Enterprise plan only). Your key is used only to call the Sortly API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which items in my inventory are running low on stock right now?
- Show me everything in the Warehouse folder with its current quantity.
- List my open purchase orders and which ones are still waiting to be received.
- Set the quantity of Blue Widgets to 120 after today's stock count.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sortly server only.

## Tools (24)

### Read only (12)

- `sortly_list_items`: List items and folders. List items and folders, newest first. By default the root level; pass folder\_id for a folder's direct contents, plus include\_subfolders for everything nested under it. Paginated via meta.next\_page\_url / total\_pages.
- `sortly_get_item`: Get one item or folder. Fetch a single item or folder by numeric id: quantity, min\_quantity, price, tags, sid, barcodes, and optionally custom field values and photos.
- `sortly_search_items`: Search inventory. Search items and folders by name, optionally limited to items or folders and scoped to specific folders. Read-only despite being a POST. Paginated: send the same arguments with the next page number.
- `sortly_list_recently_updated_items`: List recently updated items. List items and folders changed since a Unix timestamp — the incremental-sync read ('what moved since yesterday?'). Without updated\_since it behaves like sortly\_list\_items.
- `sortly_list_custom_fields`: List custom fields. List the account's custom fields (id, name, type, applies\_to). Call this before writing custom\_attribute\_values to get the right custom\_attribute\_id.
- `sortly_list_units`: List units of measure. List the units of measure available to the account (unit\_name, unit\_type, scale) — the values measured\_quantity and purchase-order lines expect.
- `sortly_list_alerts`: List alerts. List stock (Quantity) and date (DateReminder) alerts, with is\_fired showing which have already triggered — the quick way to find low-stock items.
- `sortly_list_jobs`: List jobs. List jobs (work orders that pull stock out), most recently updated first, filterable by name prefix and status. Paginated via meta.pagination.has\_next.
- `sortly_get_job`: Get one job. Fetch a single job: status, folder\_id (where its pulled items sit), dates, notes, custom field values and the version needed for updates.
- `sortly_list_purchase_orders`: List purchase orders. List purchase orders, most recently updated first, filterable by PO number and status. The list leaves out notes, terms, sub\_total and line\_items — use sortly\_get\_purchase\_order for those. Needs Purchase Orders on the plan (else 402).
- `sortly_get_purchase_order`: Get one purchase order. Fetch a single purchase order with its line\_items (quantity vs received\_quantity), vendor, addresses, charges, totals and version.
- `sortly_get_purchase_order_receive_status`: Get a purchase order's receive status. Report the most recent receive against a purchase order: pending / completed / failed, with the line ids received, pending and failed (and why). Returns 404 until something has been received.

### Changes data (8)

- `sortly_create_item`: Create an item or folder. Create a trackable item (type item) or a folder (type folder), optionally inside a folder via parent\_id, with quantity, price, tags, custom fields, barcodes and a measured quantity. WRITE.
- `sortly_update_item`: Update an item or folder. Change fields on an existing item or folder — e.g. set a new quantity after a stock count, rename it, or relocate a folder via parent\_id. Only the fields you pass change; pass null to clear a nullable field. Sending tags or custom\_attribute\_values replaces them. WRITE. Sortly: PUT /api/v1/items/{item\_id} (returns 204).
- `sortly_move_item`: Move stock to another folder. Move some or all of an item's quantity to another folder (items only — relocate a folder with sortly\_update\_item parent\_id). A partial move splits off a new item with the same sid; a full move relocates the item; a matching item at the destination is merged, and the returned id is the destination's. Undo by moving it back. WRITE.
- `sortly_create_alert`: Create an alert. Create a stock alert on an item (type Quantity, e.g. threshold\_method quantity\_less\_than with threshold\_value 5, or less\_than\_or\_equal\_to\_min\_quantity), or a DateReminder on a datetime custom field (custom\_attribute\_id + before/after/same\_day + threshold\_interval). WRITE.
- `sortly_create_job`: Create a job. Create a job (and its job folder) in not\_started status. Name must be unique in the company. Then use sortly\_pull\_items\_into\_job to record the stock it uses. WRITE.
- `sortly_pull_items_into_job`: Pull items into a job. Move quantities of existing items (from any folders) into a job's folder — how usage on a job is recorded. Up to 100 items per call; items are processed independently, so ALWAYS check data.errors (a partial failure still returns 200). Undo with sortly\_return\_items\_from\_job. Returns 403 on a completed job. WRITE.
- `sortly_return_items_from_job`: Return items from a job. Move items off a job's folder back into inventory (destination\_folder\_id, or All Items if omitted). Up to 100 per call; check data.errors — items are processed one by one. WRITE.
- `sortly_create_purchase_order`: Draft a purchase order. Create a purchase order in draft status (no stock or ordering happens until it is moved on in Sortly). Sortly computes amounts, sub\_total and total from the lines; omit purchase\_order\_number to have one generated. Needs Purchase Orders on the plan (else 402). WRITE.

### Your UsefulAPI plan (4)

- `sortly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sortly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sortly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sortly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sortly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sortly_cancel_subscription`: Cancel the paid plan. Cancel every paid Sortly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sortly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sortly in Claude or ChatGPT?

Find items that are running low on stock. List what is in a folder with its quantities. See which items changed since a date. Check open purchase orders and what was received. Update an item's quantity or name, or move stock. Record the stock a job uses. See [what you can do](https://usefulapi.io/sortly/#uses) for the details.

### Is this an official Sortly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sortly. The server calls the Sortly API with your own Sortly access, so it sees only the data that your account can see.

### How do I connect Sortly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sortly by UsefulAPI** and the URL `https://sortly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sortly API secret key**. Then turn on **Sortly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sortly https://sortly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sortly/#connect).

### How do I connect Sortly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sortly by UsefulAPI** and the URL `https://sortly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sortly API secret key**. Then install **Sortly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sortly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sortly API secret key**. See [Before you connect](https://usefulapi.io/sortly/#setup) for where to find it.

### Do I put my Sortly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sortly API secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sortly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sortly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sortly.

### Can the AI change my Sortly data?

Yes, if you approve it. 8 of the 20 Sortly tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sortly_usage_status` is free). They do not change the limits of the Sortly API, which still apply. Each subscription covers this Sortly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sortly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sortly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sortly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sortly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sortly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sortly MCP server page](https://usefulapi.io/sortly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
