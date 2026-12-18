# Freshly Inventory MCP server

> Read batches and assignments; create, update and assign batches in Freshly Inventory. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Freshly Inventory).

- Server URL: https://freshly-inventory.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freshly-inventory/

## Connect Freshly Inventory to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Freshly Inventory by UsefulAPI, URL https://freshly-inventory.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Freshly%20Inventory%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreshly-inventory.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freshly-inventory https://freshly-inventory.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freshly-inventory@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Freshly Inventory by UsefulAPI' https://freshly-inventory.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freshly-inventory --url https://freshly-inventory.usefulapi.io/mcp`, then `codex mcp login freshly-inventory`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Freshly Inventory by UsefulAPI, URL https://freshly-inventory.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Freshly Inventory by UsefulAPI, URL https://freshly-inventory.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freshly-inventory.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freshly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Freshly → **Preferences → API keys** (Freshly shows it only once). API access is in beta: ask Freshly to turn it on for your store. It needs a paid Freshly plan. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which inventory batches of this product expire in the next 30 days?
- Show the batches assigned to order 5443815864496, line item 13374776201392.
- Create a batch of 55 units of this variant at our main location, with expiry 2027-03-01.
- Assign 2 units of batch 4050 to this order line item.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Freshly Inventory server only.

## Tools (12)

### Read only (4)

- `freshly_get_shop`: Get Freshly shop. Return the Shopify store this API key belongs to (store name and shopify\_domain). Good first call to confirm the key works.
- `freshly_list_inventory_batches`: List inventory batches. List inventory batches (lot tracking) with quantity, received and expiry dates and metadata. Filter by Shopify location or variant, or search by batch name, number, barcode or invoice.
- `freshly_get_inventory_batch`: Get inventory batch. Return one inventory batch by its Freshly id.
- `freshly_list_batch_assignments`: List batch assignments for an order line. List the inventory batches assigned to one Shopify order line item (batch, quantity, assignment id).

### Changes data (4)

- `freshly_create_inventory_batch`: Create inventory batch. Create a new inventory batch of one product variant at one Shopify location. Set enable\_shopify\_sync true only when the Shopify stock level must change too.
- `freshly_update_inventory_batch`: Update inventory batch. Change fields of one inventory batch (quantity, location, variant, dates or text). Only the fields you pass change. Set enable\_shopify\_sync true only when the Shopify stock level must change too.
- `freshly_assign_batch_to_line_item`: Assign batch to order line. Assign a quantity of one inventory batch to one Shopify order line item, so Freshly tracks which lot shipped.
- `freshly_remove_batch_assignment`: Remove batch assignment from order line. Remove one batch assignment from an order line item (the assignment id comes from freshly\_list\_batch\_assignments).

### Your UsefulAPI plan (4)

- `freshly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freshly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Freshly Inventory tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freshly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Freshly Inventory (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freshly_cancel_subscription`: Cancel the paid plan. Cancel every paid Freshly Inventory subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freshly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Freshly Inventory in Claude or ChatGPT?

Find batches that expire soon. Trace the batches on an order line. Record a new batch from a delivery. Assign batch quantity to an order line. See [what you can do](https://usefulapi.io/freshly-inventory/#uses) for the details.

### Is this an official Freshly Inventory product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Freshly Inventory. The server calls the Freshly Inventory API with your own Freshly Inventory access, so it sees only the data that your account can see.

### How do I connect Freshly Inventory to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Freshly Inventory by UsefulAPI** and the URL `https://freshly-inventory.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Freshly API key**. Then turn on **Freshly Inventory by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freshly-inventory https://freshly-inventory.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freshly-inventory/#connect).

### How do I connect Freshly Inventory to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Freshly Inventory by UsefulAPI** and the URL `https://freshly-inventory.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Freshly API key**. Then install **Freshly Inventory by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Freshly Inventory MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Freshly API key**. See [Before you connect](https://usefulapi.io/freshly-inventory/#setup) for where to find it.

### Do I put my Freshly Inventory key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freshly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Freshly Inventory credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Freshly Inventory API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Freshly Inventory.

### Can the AI change my Freshly Inventory data?

Yes, if you approve it. 4 of the 8 Freshly Inventory tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freshly_usage_status` is free). They do not change the limits of the Freshly Inventory API, which still apply. Each subscription covers this Freshly Inventory server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freshly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freshly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freshly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Freshly Inventory tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freshly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Freshly Inventory MCP server page](https://usefulapi.io/freshly-inventory/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
