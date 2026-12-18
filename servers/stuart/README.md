# Stuart MCP server

> Quote, validate, book and track Stuart courier deliveries; cancel jobs and check zone coverage. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Stuart).

- Server URL: https://stuart.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/stuart/

## Connect Stuart to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Stuart by UsefulAPI, URL https://stuart.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Stuart%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstuart.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http stuart https://stuart.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install stuart@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Stuart by UsefulAPI' https://stuart.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add stuart --url https://stuart.usefulapi.io/mcp`, then `codex mcp login stuart`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Stuart by UsefulAPI, URL https://stuart.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Stuart by UsefulAPI, URL https://stuart.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://stuart.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment**, **API client ID** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Stuart admin under **API credentials** (admin.stuart.com for production, admin.sandbox.stuart.com for the sandbox; they are separate). Pick the matching environment below. We exchange the pair for an access token with Stuart; your credentials are used only to call the API on your behalf and are never shown to anyone. Creating a job books a real, charged courier on production: use the sandbox to try things out.

## Example requests

- How much would a courier from 32 Coombe Lane, London SW20 0LA to 23 Ethelbert Rd, London SW20 8QD cost for a medium package?
- Show my deliveries that are still in progress and where each courier is.
- Is 10 Rue de Rivoli, Paris inside Stuart's delivery area?
- Cancel job 100202968, the customer changed their mind.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Stuart server only.

## Tools (19)

### Read only (10)

- `stuart_list_jobs`: List delivery jobs. List the delivery jobs of the last 90 days, newest pickup first, with status, deliveries (tracking URLs, courier proof), driver and pricing. Filter by status, active or your client\_reference. Paginated: when a page returns per\_page rows, ask for the next page.
- `stuart_get_job`: Get a delivery job. One job in full: status, each delivery with tracking URL, pickup/dropoff addresses and contacts, ETA, cancellation, proof of delivery, driver, distance and pricing.
- `stuart_estimate_price`: Get a delivery price quote. Price of a job before you create it: amount excluding and including tax, and currency. Nothing is booked. Needs pickup address, dropoff address and package type.
- `stuart_validate_job`: Validate a delivery job. Check that a job would be accepted (addresses geocode inside a covered zone, fields valid) without creating it. Returns {valid}.
- `stuart_estimate_pickup_eta`: Estimate courier arrival at pickup. Estimated seconds until a courier could arrive at the pickup address, for the same job body as create. Nothing is booked.
- `stuart_estimate_dropoff_eta`: Estimate time to dropoff. Estimated seconds to reach the destination address for a job (coordinates need the text address too). Nothing is booked.
- `stuart_validate_address`: Validate a pickup or dropoff address. Check that an address can be geocoded and lies inside a Stuart zone, as a pickup (picking) or a dropoff (delivering). A phone number is needed when the address is approximate.
- `stuart_get_zone_coverage`: Get a zone's coverage area. GeoJSON of the picking or delivery area of an open Stuart zone (for example paris, london).
- `stuart_get_zone_schedule_slots`: Get a zone's scheduling slots. Available time slots (start and end, 15-minute steps) in a zone for a date, from the time of the request onward. Use a future date.
- `stuart_get_courier_phone`: Get the courier's anonymous phone number. Anonymised phone number of the courier assigned to a delivery. Only works once a courier is assigned; expires when the delivery ends.

### Changes data (5)

- `stuart_create_job`: Create a delivery job (dispatches a courier). BOOKS A REAL, CHARGED DELIVERY: creates a job with one pickup and 1-8 dropoffs and starts looking for a courier right away (unless pickup\_at schedules it: up to 4 days ahead, 30 for corporate accounts). Get a quote with stuart\_estimate\_price and check with stuart\_validate\_job first, and confirm with the user. Use the sandbox environment for tests.
- `stuart_update_job`: Update delivery details. Change allowed details of a delivery in a job: client\_reference, package\_description, and the pickup/dropoff comment and contact (what is editable depends on the delivery status: once delivered only client\_reference).
- `stuart_cancel_job`: Cancel a delivery job. Cancels a whole job and all its deliveries. Stuart may charge a cancellation fee once a courier is on the way; confirm with the user first. Give a reason key for reporting.
- `stuart_cancel_delivery`: Cancel one delivery. Cancels a single delivery (one dropoff) of a multi-drop job. A cancellation fee may apply; confirm with the user first.
- `stuart_mark_order_ready`: Signal that an order is ready for pickup. Tell Stuart the order is packed and ready for the courier to collect. Pass exactly one of job\_id (all orders of the job) or delivery\_id (one order). Send it only when the order is really ready.

### Your UsefulAPI plan (4)

- `stuart_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `stuart_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Stuart tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `stuart_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Stuart (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `stuart_cancel_subscription`: Cancel the paid plan. Cancel every paid Stuart subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run stuart\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Stuart in Claude or ChatGPT?

Get a price quote and courier ETA before booking. Check if addresses are covered and valid. Follow deliveries that are in progress. Book a delivery and tell Stuart it is ready. Update or cancel a delivery. See [what you can do](https://usefulapi.io/stuart/#uses) for the details.

### Is this an official Stuart product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Stuart. The server calls the Stuart API with your own Stuart access, so it sees only the data that your account can see.

### How do I connect Stuart to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Stuart by UsefulAPI** and the URL `https://stuart.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment**, **API client ID** and **API client secret**. Then turn on **Stuart by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http stuart https://stuart.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/stuart/#connect).

### How do I connect Stuart to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Stuart by UsefulAPI** and the URL `https://stuart.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment**, **API client ID** and **API client secret**. Then install **Stuart by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Stuart MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment**, **API client ID** and **API client secret**. See [Before you connect](https://usefulapi.io/stuart/#setup) for where to find them.

### Do I put my Stuart key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment**, **API client ID** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Stuart credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Stuart API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Stuart.

### Can the AI change my Stuart data?

Yes, if you approve it. 5 of the 15 Stuart tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`stuart_usage_status` is free). They do not change the limits of the Stuart API, which still apply. Each subscription covers this Stuart server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `stuart_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `stuart_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `stuart_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Stuart tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `stuart_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Stuart MCP server page](https://usefulapi.io/stuart/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
