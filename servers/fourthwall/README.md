# Fourthwall MCP server

> Read orders, products, members and donations; set products sold out or hidden in Fourthwall. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fourthwall).

- Server URL: https://fourthwall.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fourthwall/

## Connect Fourthwall to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fourthwall by UsefulAPI, URL https://fourthwall.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fourthwall%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffourthwall.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fourthwall https://fourthwall.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fourthwall@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fourthwall by UsefulAPI' https://fourthwall.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fourthwall --url https://fourthwall.usefulapi.io/mcp`, then `codex mcp login fourthwall`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fourthwall by UsefulAPI, URL https://fourthwall.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fourthwall by UsefulAPI, URL https://fourthwall.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fourthwall.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Open API user name** and **Open API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the user in your shop admin under **For developers → Open API → Create API User** (a SUPER ADMIN can do this). Your user name and password are sent to Fourthwall on each call, as HTTP Basic authentication requires. Delete the Open API user in Fourthwall to stop access.

## Example requests

- How many orders did we get this week, and which products sold most?
- Which products are sold out right now?
- Hide the product 'Spring hoodie' from the storefront until it is restocked.
- List the members who joined our top membership tier in the last 30 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fourthwall server only.

## Tools (29)

### Read only (22)

- `fourthwall_get_shop`: Get shop. Get the connected shop: id, name, domain, public domain and status (LIVE, COMING\_SOON or PASSWORD\_PROTECTED). Good first call.
- `fourthwall_get_shop_contact_info`: Get shop contact info. Get the shop's contact details as set in the shop settings.
- `fourthwall_list_products`: List products. List products (offers) in the shop, with state (PUBLIC, HIDDEN, ARCHIVED...), availability and images. Optional text search.
- `fourthwall_get_product`: Get product. Get one product (offer) by id: name, description, type, state, variants, images and digital files.
- `fourthwall_get_product_inventory`: Get product inventory. Get the stock of each variant of one product (offer).
- `fourthwall_list_collections`: List collections. List the shop's collections (product groups) with their slugs and states.
- `fourthwall_get_collection`: Get collection. Get one collection by its id or its slug.
- `fourthwall_list_collection_products`: List collection products. List the products in one collection, optionally only those with one status (PUBLIC, AVAILABLE, SOLD\_OUT, HIDDEN, ARCHIVED).
- `fourthwall_list_orders`: List orders. List orders, newest first in pages. Filter by buyer email, by created or updated time window, or by status (one or more). Contains customer names and addresses.
- `fourthwall_get_order`: Get order. Get one order by id: buyer, billing and shipping address, amounts, status and ordered offers.
- `fourthwall_get_order_by_friendly_id`: Get order by friendly id. Get one order by its customer-facing friendly id (the number on the buyer's receipt).
- `fourthwall_list_promotions`: List promotions. List discount promotions, optionally only those with the given codes.
- `fourthwall_get_promotion`: Get promotion. Get one promotion by id: discount, limits, requirements and validity.
- `fourthwall_list_membership_tiers`: List membership tiers. List the shop's membership tiers and their prices.
- `fourthwall_list_members`: List members. List the shop's paying members, in pages. Contains member names and emails.
- `fourthwall_get_member`: Get member. Get one member by id: tier, subscription and dates.
- `fourthwall_list_donations`: List donations. List donations received by the shop, in pages.
- `fourthwall_get_donation`: Get donation. Get one donation by id: amounts, message and donor fields as the shop received them.
- `fourthwall_list_mailing_list_entries`: List mailing list entries. List the shop's mailing list subscribers, in pages. Contains email addresses.
- `fourthwall_list_webhooks`: List webhooks. List the webhook subscriptions of the shop: target URL and event types.
- `fourthwall_list_webhook_events`: List webhook events. List recent webhook events (for example ORDER\_PLACED, DONATION), with their delivery state. Useful to check what the shop sent.
- `fourthwall_get_streaming_status`: Get streaming status. Get whether the shop is currently marked as live streaming.

### Changes data (3)

- `fourthwall_set_product_availability`: Set product availability. Mark one product (offer) sold out (available=false) or available again (available=true). Shoppers see the change at once.
- `fourthwall_set_product_state`: Set product visibility. Show one product on the storefront (PUBLIC) or unlist it (HIDDEN). Archiving is not offered here.
- `fourthwall_set_collection_availability`: Set collection availability. Mark one collection available (true) or unavailable (false) on the storefront.

### Your UsefulAPI plan (4)

- `fourthwall_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fourthwall_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fourthwall tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fourthwall_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fourthwall (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fourthwall_cancel_subscription`: Cancel the paid plan. Cancel every paid Fourthwall subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fourthwall\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fourthwall in Claude or ChatGPT?

Review recent orders. Check stock of a product. Review members and donations. Mark a product sold out or hidden. Browse collections and their products. See [what you can do](https://usefulapi.io/fourthwall/#uses) for the details.

### Is this an official Fourthwall product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fourthwall. The server calls the Fourthwall API with your own Fourthwall access, so it sees only the data that your account can see.

### How do I connect Fourthwall to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fourthwall by UsefulAPI** and the URL `https://fourthwall.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Open API user name** and **Open API password**. Then turn on **Fourthwall by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fourthwall https://fourthwall.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fourthwall/#connect).

### How do I connect Fourthwall to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fourthwall by UsefulAPI** and the URL `https://fourthwall.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Open API user name** and **Open API password**. Then install **Fourthwall by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fourthwall MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Open API user name** and **Open API password**. See [Before you connect](https://usefulapi.io/fourthwall/#setup) for where to find them.

### Do I put my Fourthwall key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Open API user name** and **Open API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fourthwall credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fourthwall API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fourthwall.

### Can the AI change my Fourthwall data?

Yes, if you approve it. 3 of the 25 Fourthwall tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fourthwall_usage_status` is free). They do not change the limits of the Fourthwall API, which still apply. Each subscription covers this Fourthwall server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fourthwall_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fourthwall_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fourthwall_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fourthwall tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fourthwall_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fourthwall MCP server page](https://usefulapi.io/fourthwall/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
