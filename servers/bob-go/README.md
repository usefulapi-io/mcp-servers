# Bob Go MCP server

> Compare courier rates, book and cancel shipments, print waybills and track parcels in Bob Go. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bob Go).

- Server URL: https://bob-go.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bob-go/

## Connect Bob Go to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bob Go by UsefulAPI, URL https://bob-go.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bob%20Go%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbob-go.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bob-go https://bob-go.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bob-go@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bob Go by UsefulAPI' https://bob-go.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bob-go --url https://bob-go.usefulapi.io/mcp`, then `codex mcp login bob-go`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bob Go by UsefulAPI, URL https://bob-go.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bob Go by UsefulAPI, URL https://bob-go.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bob-go.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bob Go API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Bob Go under **Settings → API keys**. The account's plan must include API access. Channel keys also need the channel identifier.

## Example requests

- What will it cost to send a 2 kg parcel from Johannesburg to Cape Town with each courier?
- Which of our shipments failed to reach a courier this month?
- Where is shipment UATCG4X7Q2 right now?
- Get the waybill PDF for these two shipments.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bob Go server only.

## Tools (16)

### Read only (10)

- `bobgo_get_checkout_rates`: Get checkout shipping rates. Return the shipping options a buyer should see at checkout, priced by the rules configured in the Bob Go account (service levels, zones, markups, exclusions). Use it for a cart, not to pick a courier to book. An empty result means no delivery for that area, not an error.
- `bobgo_get_courier_rates`: Quote courier rates for parcels. Ask every courier on the Bob Go account what the parcels cost to ship between two addresses. Returns per-courier quotes with rate\_amount; use only rates with status success. This is a quote, not a booking, and it does not apply the account's checkout markups. Waits up to about 20 seconds for couriers (timeout\_ms).
- `bobgo_get_rate_request`: Get a courier rate request. Read a rate request made earlier, with the couriers' answers so far. Use it after bobgo\_get\_courier\_rates returned a pending provider. Without an id it lists the most recent rate requests.
- `bobgo_list_shipments`: List or look up shipments. List shipments, newest first, or fetch one by id or tracking\_reference. Without id, tracking\_reference or a date range, only the current month (South African time) is returned: send start\_date and end\_date for older shipments. Use submission\_status to find bookings that never reached a courier.
- `bobgo_get_waybill`: Get shipment waybill PDF. Generate the A4/A5/A6 waybill PDF for shipments and return a download\_url (valid 24 hours). Cancelled or unknown references are skipped. Shipments that the courier has not accepted yet produce no label: read submission\_status per shipment. Two or more shipments are always queued: then poll bobgo\_get\_file with file\_history\_id.
- `bobgo_get_sticker_waybill`: Get sticker label (ZPL or PDF). Generate sticker labels for shipments. type zpl returns ZPL strings inline, one per parcel, for a Zebra printer. type pdf returns the same envelope as the waybill. Sticker labels need a Bob Go plan that includes them.
- `bobgo_get_file`: Collect a queued label file. Read a queued label or waybill batch. Poll until file\_status leaves processing; file\_url is set on success and valid 24 hours. Records are kept for a month.
- `bobgo_get_tracking_events`: Get tracking history. Return every tracking checkpoint for a shipment, with its current status and the courier's branding. Not limited to this account: any Bob Go tracking reference resolves, as on the public tracking page. Bob Go: GET /v2/tracking (returns an array).
- `bobgo_list_orders`: List or look up orders. List orders on the account, most recently placed first, or fetch one by id. Filter by payment, order or fulfilment status, delivery province code or date placed. Items and relations are included by default: ask only for what you need.
- `bobgo_get_order_fulfillments`: Get an order's fulfilments. List every fulfilment (shipment or buyer collection) on an order, newest first. The tracking reference of an order's shipment is here, not on the order.

### Changes data (2)

- `bobgo_create_shipment`: Book a shipment (charges the account). BOOKS a courier for the parcels and charges the customer's own Bob Go account once the courier rate is known. Take provider\_slug and service\_level\_code from a rate you selected. The call returns at once with submission\_status pending-rates; check it later with bobgo\_list\_shipments (id) before you tell anyone the parcel is booked.
- `bobgo_cancel_shipment`: Cancel a shipment (refunds the charge). CANCELS a shipment and refunds its charge to the customer's Bob Go account. Bob Go refuses it once the courier has moved the parcel past collection. Use the Bob Go tracking\_reference, not your custom reference.

### Your UsefulAPI plan (4)

- `bobgo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bobgo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bob Go tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bobgo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bob Go (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bobgo_cancel_subscription`: Cancel the paid plan. Cancel every paid Bob Go subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bobgo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bob Go in Claude or ChatGPT?

Compare courier prices for a parcel. Show the checkout shipping options for a cart. Book a shipment and confirm a courier accepted it. Print waybills and sticker labels. Track a parcel and read its orders. Cancel a shipment after approval. See [what you can do](https://usefulapi.io/bob-go/#uses) for the details.

### Is this an official Bob Go product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bob Go. The server calls the Bob Go API with your own Bob Go access, so it sees only the data that your account can see.

### How do I connect Bob Go to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bob Go by UsefulAPI** and the URL `https://bob-go.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bob Go API key**. Then turn on **Bob Go by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bob-go https://bob-go.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bob-go/#connect).

### How do I connect Bob Go to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bob Go by UsefulAPI** and the URL `https://bob-go.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bob Go API key**. Then install **Bob Go by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bob Go MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bob Go API key**. See [Before you connect](https://usefulapi.io/bob-go/#setup) for where to find it.

### Do I put my Bob Go key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bob Go API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bob Go credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bob Go API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bob Go.

### Can the AI change my Bob Go data?

Yes, if you approve it. 2 of the 12 Bob Go tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bobgo_usage_status` is free). They do not change the limits of the Bob Go API, which still apply. Each subscription covers this Bob Go server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bobgo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bobgo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bobgo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bob Go tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bobgo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bob Go MCP server page](https://usefulapi.io/bob-go/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
