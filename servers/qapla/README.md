# Qapla' MCP server

> Read shipments, orders, tracking changes and couriers; push shipments in Qapla'. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Qapla').

- Server URL: https://qapla.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/qapla/

## Connect Qapla' to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Qapla' by UsefulAPI, URL https://qapla.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Qapla'%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fqapla.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http qapla https://qapla.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install qapla@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Qapla'\'' by UsefulAPI' https://qapla.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add qapla --url https://qapla.usefulapi.io/mcp`, then `codex mcp login qapla`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Qapla' by UsefulAPI, URL https://qapla.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Qapla' by UsefulAPI, URL https://qapla.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://qapla.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qapla' private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Qapla' Control Panel → **Settings → Channels → your channel → Configure → Private API Key**. Your key is used only to call the Qapla' API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which shipments did we send yesterday, and which of them are still not delivered?
- Show me the tracking history of order 10482.
- Which couriers can we use for shipments to France?
- Import these three tracking numbers as BRT shipments shipped today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Qapla' server only.

## Tools (18)

### Read only (13)

- `qapla_get_channel`: Get the channel. Get the sales channel behind the API key: its name, platform, URL and company. The key itself is never returned. Qapla' API: GET /1.2/getChannel/.
- `qapla_check_channel`: Check channel connections. Check the connections between the channel and its platform and marketplaces. Qapla' API: GET /1.2/checkChannel/.
- `qapla_get_credits`: Get remaining credits. Get the remaining credits on the premium account. Qapla' API: GET /1.2/getCredits/.
- `qapla_get_shipment`: Get a shipment. Get one shipment and its tracking status by tracking number, order reference or Qapla' id. Give at least one of them. Qapla' API: GET /1.3/getShipment/.
- `qapla_list_shipments`: List shipments. List the shipments imported into the channel for one day. Pick the date field and the day. Qapla' API: GET /1.2/getShipments/.
- `qapla_list_company_shipments`: List company shipments. List the shipments of all channels of the company that owns the API key, for one day. Qapla' API: GET /1.3/getCompanyShipments/.
- `qapla_tracking_changes`: List tracking changes. List the shipments whose tracking status changed between two times. Qapla' API: GET /1.2/trackingByTimeFrame/.
- `qapla_list_status_codes`: List shipment status codes. List the Qapla' shipment status codes with their names in one language, or one status by id. Qapla' API: GET /1.2/getQaplaStatus/.
- `qapla_get_order`: Get an order. Get one order by its order reference or its alternative order id. Give one of them. Qapla' API: GET /1.3/getOrder/.
- `qapla_list_orders`: List orders. List the orders imported into the channel for one day, or for a time window on updatedAt. Qapla' API: GET /1.2/getOrders/.
- `qapla_check_label`: Check a label. Check the state of a shipping label by tracking number, order reference or label id. Qapla' API: GET /1.2/checkLabel/.
- `qapla_get_couriers`: List couriers. List the couriers Qapla' supports, for all countries or for some. Qapla' API: GET /1.2/getCouriers/.
- `qapla_detect_courier`: Detect a courier. Guess the courier from a tracking number format. The answer lists candidates, most likely first. It does not check that the tracking number exists. Qapla' API: GET /1.2/detectCourier/.

### Changes data (1)

- `qapla_push_shipments`: Push shipments. Import or update up to 100 shipments in the channel by tracking number and courier. A shipment with the same tracking number and courier is updated, not copied. Each shipment uses one API token of the 150 per 60 s limit. Qapla' API: POST /1.3/pushShipment/.

### Your UsefulAPI plan (4)

- `qapla_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `qapla_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Qapla' tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `qapla_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Qapla' (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `qapla_cancel_subscription`: Cancel the paid plan. Cancel every paid Qapla' subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run qapla\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Qapla' in Claude or ChatGPT?

Check the status of one shipment. List the shipments of one day and their changes. Pick the courier for a tracking number. Check channel connections and remaining credits. Import or update shipments by tracking number. See [what you can do](https://usefulapi.io/qapla/#uses) for the details.

### Is this an official Qapla' product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Qapla'. The server calls the Qapla' API with your own Qapla' access, so it sees only the data that your account can see.

### How do I connect Qapla' to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Qapla' by UsefulAPI** and the URL `https://qapla.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Qapla' private API key**. Then turn on **Qapla' by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http qapla https://qapla.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/qapla/#connect).

### How do I connect Qapla' to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Qapla' by UsefulAPI** and the URL `https://qapla.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Qapla' private API key**. Then install **Qapla' by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Qapla' MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Qapla' private API key**. See [Before you connect](https://usefulapi.io/qapla/#setup) for where to find it.

### Do I put my Qapla' key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qapla' private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Qapla' credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Qapla' API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Qapla'.

### Can the AI change my Qapla' data?

Yes, if you approve it. 1 of the 14 Qapla' tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`qapla_usage_status` is free). They do not change the limits of the Qapla' API, which still apply. Each subscription covers this Qapla' server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `qapla_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `qapla_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `qapla_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Qapla' tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `qapla_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Qapla' MCP server page](https://usefulapi.io/qapla/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
