# Biteship MCP server

> Compare courier rates, book courier pickups, cancel orders and track parcels in Biteship. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Biteship).

- Server URL: https://biteship.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/biteship/

## Connect Biteship to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Biteship by UsefulAPI, URL https://biteship.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Biteship%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbiteship.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http biteship https://biteship.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install biteship@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Biteship by UsefulAPI' https://biteship.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add biteship --url https://biteship.usefulapi.io/mcp`, then `codex mcp login biteship`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Biteship by UsefulAPI, URL https://biteship.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Biteship by UsefulAPI, URL https://biteship.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://biteship.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Biteship API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in the Biteship dashboard: **Integrations \> Pengaturan \> Tambah Kunci API**. Keys start with **biteship_live.**, or **biteship_test.** for the sandbox. Order tools need the Biteship Order API active for your key. The key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which couriers can ship from Pesanggrahan to Pacet this week, and what does each one cost?
- Track the shipment with tracking id 66eba364e2e5a642a092819a.
- Show the status of order 5dd599ebdefcd4158eb8470b.
- Cancel order 5dd599ebdefcd4158eb8470b because the pickup is delayed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Biteship server only.

## Tools (12)

### Read only (6)

- `biteship_list_couriers`: List couriers. List the courier services Biteship can book, with courier\_code, courier\_service\_code, service type and cash-on-delivery and proof-of-delivery support. Good first call.
- `biteship_search_areas`: Search areas. Find Biteship area ids by place name, for example 'Pesanggrahan' or 'Jakarta Selatan'. Use the id in biteship\_get\_rates and biteship\_create\_order. Each call counts against the Maps quota on live keys.
- `biteship_get_rates`: Get shipping rates. Quote the price and delivery time of each courier service for one route. Returns quotes only; no order is created. Each quote has company and type values; biteship\_create\_order takes them as courier\_company and courier\_type. Each call counts against the Rates quota on live keys.
- `biteship_get_location`: Get a saved location. Read one saved location (an address in the customer's Biteship address book) by its id.
- `biteship_get_order`: Get an order. Read one order by its id: status, courier, waybill\_id, tracking\_id and status history.
- `biteship_get_tracking`: Track a shipment. Read the tracking status and history of a shipment by its tracking id (courier.tracking\_id on the order).

### Changes data (2)

- `biteship_create_order`: Create a shipping order (spends balance). BOOKS A LIVE SHIPMENT: creates a Biteship order and asks the courier to pick up the parcel. It uses the customer's monthly Orders quota or Biteship balance. Call only when the user asks to book this exact shipment, after a rate check with biteship\_get\_rates. Set confirm\_spend to true only after the user approves the cost. Undo with biteship\_cancel\_order.
- `biteship_cancel_order`: Cancel an order. Cancel a live Biteship order by its id. Use only when the user asks to cancel that order. Reason codes in the docs: change\_courier, pickup\_delay, change\_address, others.

### Your UsefulAPI plan (4)

- `biteship_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `biteship_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Biteship tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `biteship_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Biteship (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `biteship_cancel_subscription`: Cancel the paid plan. Cancel every paid Biteship subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run biteship\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Biteship in Claude or ChatGPT?

Compare courier rates for a route. List the courier services before a booking. Book a courier pickup after approval. Track a parcel and read its order. Cancel an order when the user asks. See [what you can do](https://usefulapi.io/biteship/#uses) for the details.

### Is this an official Biteship product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Biteship. The server calls the Biteship API with your own Biteship access, so it sees only the data that your account can see.

### How do I connect Biteship to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Biteship by UsefulAPI** and the URL `https://biteship.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Biteship API key**. Then turn on **Biteship by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http biteship https://biteship.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/biteship/#connect).

### How do I connect Biteship to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Biteship by UsefulAPI** and the URL `https://biteship.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Biteship API key**. Then install **Biteship by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Biteship MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Biteship API key**. See [Before you connect](https://usefulapi.io/biteship/#setup) for where to find it.

### Do I put my Biteship key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Biteship API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Biteship credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Biteship API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Biteship.

### Can the AI change my Biteship data?

Yes, if you approve it. 2 of the 8 Biteship tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`biteship_usage_status` is free). They do not change the limits of the Biteship API, which still apply. Each subscription covers this Biteship server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `biteship_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `biteship_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `biteship_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Biteship tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `biteship_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Biteship MCP server page](https://usefulapi.io/biteship/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
