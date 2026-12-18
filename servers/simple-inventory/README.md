# Simple Inventory MCP server

> Read items, stock, folders and events; change stock, items and event webhooks in Simple Inventory. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Simple Inventory).

- Server URL: https://simple-inventory.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/simple-inventory/

## Connect Simple Inventory to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Simple Inventory by UsefulAPI, URL https://simple-inventory.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Simple%20Inventory%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsimple-inventory.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http simple-inventory https://simple-inventory.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install simple-inventory@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Simple Inventory by UsefulAPI' https://simple-inventory.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add simple-inventory --url https://simple-inventory.usefulapi.io/mcp`, then `codex mcp login simple-inventory`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Simple Inventory by UsefulAPI, URL https://simple-inventory.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Simple Inventory by UsefulAPI, URL https://simple-inventory.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://simple-inventory.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Simple Inventory API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Simple Inventory → **Settings → Integrations → API Keys** (Owners and Admins only). The key is shown once. Choose read, write, or both. It is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which items are low on stock, and how many do we have left?
- Take 3 blue mugs out of stock for order 1042.
- Show the folders in our warehouse and how many items each holds.
- Subscribe our order system to out-of-stock events.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Simple Inventory server only.

## Tools (15)

### Read only (5)

- `simpleinventory_get_account`: Get the connected account. Show the organization and API key this server uses, with the key's scopes (read, write). Good first call to check the connection.
- `simpleinventory_list_folders`: List folders. List the organization's folders with their IDs and full paths. Use a folder ID as folderId when you create or move an item.
- `simpleinventory_list_items`: List items. List active (not archived) items with quantity, prices, SKU and folder. Search by name or SKU with search, or find one SKU with sku. To read every item, pass after=0 and then each response's pagination.nextAfter until hasMore is false.
- `simpleinventory_get_item`: Get an item. Get one item by ID or SKU, including archived items (archived: true). A variant group also returns its variations.
- `simpleinventory_list_recent_events`: List recent events. List the newest events of one type (stock changes, low or out-of-stock alerts, item created, updated or archived), newest first. Useful to test a webhook handler with real data.

### Changes data (6)

- `simpleinventory_create_item`: Create an item. Create a standalone item, as adding it in the app would. It counts toward the plan's item limit and needs an organization that is not past due.
- `simpleinventory_update_item`: Update an item's details. Change an item's details (not its stock). Send only the fields to change. null clears a field, except name. Archived items cannot be changed.
- `simpleinventory_change_stock`: Change an item's stock. Set, add to, or remove from one item's stock. operation "set" (default) makes stock exactly quantity; "increment" adds; "decrement" removes and stops at 0. Pass idempotencyKey so a retry cannot apply twice.
- `simpleinventory_bulk_update_stock`: Change stock on many items. Change stock on 2-100 items in one request (for one item use simpleinventory\_change\_stock). Give each change an id or a sku. Each change applies on its own, so one failure does not stop the rest. A 200 reply can still list failed changes in errors: check success and errors. Simple Inventory API: POST /items/bulk-update. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).
- `simpleinventory_subscribe_webhook`: Subscribe a URL to an event. Send one event type to a URL you own, as a signed HTTP POST (HMAC-SHA256). The reply returns the signing secret only in the app (Settings → Integrations → Webhooks). Subscribing twice returns the existing subscription. Limit 50 API subscriptions per organization.
- `simpleinventory_unsubscribe_webhook`: Remove an API subscription. Remove a subscription made with simpleinventory\_subscribe\_webhook, with its delivery log. Webhooks added in the app are not removed here.

### Your UsefulAPI plan (4)

- `simpleinventory_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `simpleinventory_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Simple Inventory tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `simpleinventory_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Simple Inventory (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `simpleinventory_cancel_subscription`: Cancel the paid plan. Cancel every paid Simple Inventory subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run simpleinventory\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Simple Inventory in Claude or ChatGPT?

Find items that are low on stock. Browse folders and the items in them. Look up one item by ID or SKU. Take units out of stock for an order. Update stock for many items at once. Send inventory events to an order system. See [what you can do](https://usefulapi.io/simple-inventory/#uses) for the details.

### Is this an official Simple Inventory product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Simple Inventory. The server calls the Simple Inventory API with your own Simple Inventory access, so it sees only the data that your account can see.

### How do I connect Simple Inventory to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Simple Inventory by UsefulAPI** and the URL `https://simple-inventory.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Simple Inventory API key**. Then turn on **Simple Inventory by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http simple-inventory https://simple-inventory.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/simple-inventory/#connect).

### How do I connect Simple Inventory to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Simple Inventory by UsefulAPI** and the URL `https://simple-inventory.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Simple Inventory API key**. Then install **Simple Inventory by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Simple Inventory MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Simple Inventory API key**. See [Before you connect](https://usefulapi.io/simple-inventory/#setup) for where to find it.

### Do I put my Simple Inventory key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Simple Inventory API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Simple Inventory credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Simple Inventory API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Simple Inventory.

### Can the AI change my Simple Inventory data?

Yes, if you approve it. 6 of the 11 Simple Inventory tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`simpleinventory_usage_status` is free). They do not change the limits of the Simple Inventory API, which still apply. Each subscription covers this Simple Inventory server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `simpleinventory_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `simpleinventory_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `simpleinventory_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Simple Inventory tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `simpleinventory_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Simple Inventory MCP server page](https://usefulapi.io/simple-inventory/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
