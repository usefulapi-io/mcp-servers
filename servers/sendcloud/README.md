# Sendcloud MCP server

> Read shipments, parcels, orders, returns and service points in Sendcloud. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sendcloud).

- Server URL: https://sendcloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sendcloud/

## Connect Sendcloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sendcloud by UsefulAPI, URL https://sendcloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sendcloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsendcloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sendcloud https://sendcloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sendcloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sendcloud by UsefulAPI' https://sendcloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sendcloud --url https://sendcloud.usefulapi.io/mcp`, then `codex mcp login sendcloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sendcloud by UsefulAPI, URL https://sendcloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sendcloud by UsefulAPI, URL https://sendcloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sendcloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sendcloud Public key** and **Sendcloud Private key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Sendcloud → **Settings → Integrations** (create an API integration). Your keys are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which of today's shipments are still waiting to be sent?
- Track parcel 3SBCTEST123 and tell me its latest status.
- List the returns from last week that are still in transit.
- Find the nearest PostNL service points in Eindhoven.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sendcloud server only.

## Tools (19)

### Read only (15)

- `sendcloud_get_organization`: Get organization. Retrieve information about the Sendcloud organization that the API keys belong to. Good first call to confirm the connection.
- `sendcloud_list_shipments`: List shipments. List shipments, filtered by status, tracking number, external reference, order number, integration or update/announce time. Paginated: pass next\_cursor back as cursor.
- `sendcloud_get_shipment`: Get shipment. Retrieve one shipment by its id, with its parcels and status.
- `sendcloud_track_parcel`: Track parcel. Retrieve tracking information for one parcel by its tracking number.
- `sendcloud_list_parcel_statuses`: List parcel statuses. List the parcel status values Sendcloud uses. Use them as filters for sendcloud\_list\_shipments. Returns use their own lowercase values (see sendcloud\_list\_returns).
- `sendcloud_list_orders`: List orders. List incoming orders, filtered by integration, order number, order id, status, or creation and update time. Paginated: pass next\_cursor back as cursor.
- `sendcloud_get_order`: Get order. Retrieve one order by its id, with its address and items.
- `sendcloud_list_returns`: List returns. List returns created between two datetimes, optionally by parent parcel status. from\_date and to\_date are required. Paginated: pass next\_cursor back as cursor.
- `sendcloud_get_return`: Get return. Retrieve one return by its id.
- `sendcloud_list_sender_addresses`: List sender addresses. List the sender addresses configured in the account. Paginated: pass next\_cursor back as cursor.
- `sendcloud_list_brands`: List brands. List the brands configured in the account, with their properties. Paginated: pass next\_cursor back as cursor.
- `sendcloud_list_pickups`: List pickups. List scheduled carrier pickups for the account.
- `sendcloud_list_invoices`: List invoices. List the Sendcloud invoices for the account (billing for shipping and platform fees). Paginated: pass next\_cursor back as cursor.
- `sendcloud_list_service_points`: List service points. List carrier service points (pickup and drop-off points) in a country, optionally near an address and filtered by carrier.
- `sendcloud_list_events`: List events. List change events (create, update, delete) for shipments in the account, after a start time. Paginated: pass next\_cursor back as cursor.

### Your UsefulAPI plan (4)

- `sendcloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendcloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sendcloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendcloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sendcloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendcloud_cancel_subscription`: Cancel the paid plan. Cancel every paid Sendcloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendcloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sendcloud in Claude or ChatGPT?

Check which shipments are still waiting to go out. Track a parcel by its tracking number. Review returns that are still in transit. Look up incoming orders and their items. Find pickup and drop-off points near a customer. See [what you can do](https://usefulapi.io/sendcloud/#uses) for the details.

### Is this an official Sendcloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sendcloud. The server calls the Sendcloud API with your own Sendcloud access, so it sees only the data that your account can see.

### How do I connect Sendcloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sendcloud by UsefulAPI** and the URL `https://sendcloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sendcloud Public key** and **Sendcloud Private key**. Then turn on **Sendcloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sendcloud https://sendcloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sendcloud/#connect).

### How do I connect Sendcloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sendcloud by UsefulAPI** and the URL `https://sendcloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sendcloud Public key** and **Sendcloud Private key**. Then install **Sendcloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sendcloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sendcloud Public key** and **Sendcloud Private key**. See [Before you connect](https://usefulapi.io/sendcloud/#setup) for where to find them.

### Do I put my Sendcloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sendcloud Public key** and **Sendcloud Private key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sendcloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sendcloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sendcloud.

### Can the AI change my Sendcloud data?

All 15 Sendcloud tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendcloud_usage_status` is free). They do not change the limits of the Sendcloud API, which still apply. Each subscription covers this Sendcloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendcloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendcloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendcloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sendcloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendcloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sendcloud MCP server page](https://usefulapi.io/sendcloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
