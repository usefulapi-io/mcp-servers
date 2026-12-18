# TrackingMore MCP server

> Track parcels with TrackingMore: detect couriers, create and read trackings, delivery status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TrackingMore).

- Server URL: https://trackingmore.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/trackingmore/

## Connect TrackingMore to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TrackingMore by UsefulAPI, URL https://trackingmore.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TrackingMore%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftrackingmore.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http trackingmore https://trackingmore.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install trackingmore@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TrackingMore by UsefulAPI' https://trackingmore.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add trackingmore --url https://trackingmore.usefulapi.io/mcp`, then `codex mcp login trackingmore`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TrackingMore by UsefulAPI, URL https://trackingmore.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TrackingMore by UsefulAPI, URL https://trackingmore.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://trackingmore.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TrackingMore API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the TrackingMore dashboard under **Settings → API** (the Tracking API needs a Basic or Pro plan; a 14-day trial is available). The key lets this server register, update and delete trackings in your account; it is used only to call the TrackingMore API on your behalf and is never shown to anyone.

## Example requests

- Which of my registered parcels have been delivered recently?
- What is the current status of tracking number 1Z999AA10123456784?
- Which courier does tracking number 9400111899223344556677 belong to?
- Start tracking parcel 1Z999AA10123456784 with order number 1042.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TrackingMore server only.

## Tools (11)

### Read only (4)

- `trackingmore_list_couriers`: List supported couriers. List the carriers TrackingMore supports with their courier\_code, name, country, website, phone and the extra fields some of them need. The full list is long (1,000+), so filter with `search` (matches name or code) and/or `country`; replies hold at most `limit` couriers.
- `trackingmore_detect_courier`: Detect courier from a tracking number. Find which couriers a tracking number most likely belongs to (returns matching courier codes and names). Use the code with trackingmore\_create\_tracking. Does not create anything.
- `trackingmore_list_trackings`: List trackings. List the shipments already registered in the TrackingMore account, newest first as the API returns them: id, tracking number, courier, delivery\_status (pending, notfound, transit, pickup, delivered, undelivered, exception, expired, inforeceived), latest event and milestone dates. Checkpoint lists are left out (use trackingmore\_get\_tracking for one shipment's full history). Filters: tracking numbers, courier, delivery status, created/updated date range.
- `trackingmore_get_tracking`: Get a shipment's tracking. The full tracking record of one shipment already registered in the account, including every checkpoint (origin\_info / destination\_info trackinfo with date, status, details and location). Look it up by tracking number; add courier\_code if the number is used by several couriers. A number that was never registered is not found: register it with trackingmore\_create\_tracking first.

### Changes data (3)

- `trackingmore_create_tracking`: Register a shipment for tracking. WRITE: register ONE shipment so TrackingMore starts tracking it. This uses one credit of the account's plan (credits beyond the plan are billed by TrackingMore as overage): confirm with the user before creating, and never create trackings in bulk. Fails with 'Tracking No. already exists' if it is already registered. Needs the tracking number and the courier code (use trackingmore\_detect\_courier if unknown). Some couriers need extra fields (postal code, ship date, key). Returns the new tracking with its id.
- `trackingmore_update_tracking`: Update a tracking's details. WRITE: change the descriptive fields of a registered tracking (order number, customer name/email, title, note, label, language, postal code, ship date ...). Only the fields you pass change; the tracking number and courier cannot be changed here.
- `trackingmore_delete_tracking`: Delete a tracking. WRITE (destructive): permanently remove one tracking from the TrackingMore account by id. Its checkpoint history is lost; registering the shipment again later uses another credit. Confirm with the user first.

### Your UsefulAPI plan (4)

- `trackingmore_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `trackingmore_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TrackingMore tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `trackingmore_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TrackingMore (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `trackingmore_cancel_subscription`: Cancel the paid plan. Cancel every paid TrackingMore subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run trackingmore\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TrackingMore in Claude or ChatGPT?

Find which courier a tracking number belongs to. Check the status and checkpoints of a parcel. List registered shipments by delivery status. Start tracking a parcel. Update or remove a tracking. See [what you can do](https://usefulapi.io/trackingmore/#uses) for the details.

### Is this an official TrackingMore product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TrackingMore. The server calls the TrackingMore API with your own TrackingMore access, so it sees only the data that your account can see.

### How do I connect TrackingMore to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TrackingMore by UsefulAPI** and the URL `https://trackingmore.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TrackingMore API key**. Then turn on **TrackingMore by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http trackingmore https://trackingmore.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/trackingmore/#connect).

### How do I connect TrackingMore to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TrackingMore by UsefulAPI** and the URL `https://trackingmore.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TrackingMore API key**. Then install **TrackingMore by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TrackingMore MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TrackingMore API key**. See [Before you connect](https://usefulapi.io/trackingmore/#setup) for where to find it.

### Do I put my TrackingMore key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TrackingMore API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TrackingMore credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TrackingMore API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TrackingMore.

### Can the AI change my TrackingMore data?

Yes, if you approve it. 3 of the 7 TrackingMore tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`trackingmore_usage_status` is free). They do not change the limits of the TrackingMore API, which still apply. Each subscription covers this TrackingMore server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `trackingmore_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `trackingmore_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `trackingmore_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TrackingMore tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `trackingmore_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TrackingMore MCP server page](https://usefulapi.io/trackingmore/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
