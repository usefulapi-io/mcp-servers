# SpedirePRO MCP server

> Get quotes, track shipments, create labels and book pickups in SpedirePRO. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SpedirePRO).

- Server URL: https://spedire.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spedire/

## Connect SpedirePRO to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SpedirePRO by UsefulAPI, URL https://spedire.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SpedirePRO%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspedire.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spedire https://spedire.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spedire@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SpedirePRO by UsefulAPI' https://spedire.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spedire --url https://spedire.usefulapi.io/mcp`, then `codex mcp login spedire`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SpedirePRO by UsefulAPI, URL https://spedire.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SpedirePRO by UsefulAPI, URL https://spedire.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spedire.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SpedirePRO API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in SpedirePRO → **IMPOSTAZIONI → App e Integrazioni → API**. The API must be enabled for your account first. Your key is used only to call the SpedirePRO API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my shipments are still in transit, and which were delivered this week?
- What does it cost to send a 2 kg parcel from Rome to Milan? Compare the couriers.
- Find the InPost lockers near postcode 20121 in Milan.
- Show the status history of the shipment with tracker code 1Z999AA10123456784.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SpedirePRO server only.

## Tools (18)

### Read only (11)

- `spedire_get_account`: Get account. Return the SpedirePRO account name, email, wallet credit (credits\_amount) and creation date. Also confirms the API key works.
- `spedire_get_wallet_movements`: Wallet movements. List wallet credit movements (top-ups, shipment charges, refunds), newest first.
- `spedire_list_shipments`: List shipments. List shipments with status, tracker, sender, receiver, courier and price. Filter by any reference, status or archived flag.
- `spedire_get_shipment`: Get a shipment. Get one shipment by reference, tracker, order\_reference or merchant\_reference (give one). Returns status, exception\_code, sender, receiver, courier and price. POST /v1/shipment (read only).
- `spedire_get_shipment_events`: Shipment events. List the webhook event history of one shipment (status changes sent to your webhook). Give reference or tracker. POST /v1/shipment/webhooks (read only).
- `spedire_get_label_url`: Get label download URL. Return a download URL (url, expire) for the shipping label PDF of a shipment. Creates no new label. POST /v1/get-label (read only).
- `spedire_get_quotes`: Get shipping quotes. Return courier rates for a route and parcels (from, to, packages, optional insurance protection\_amount). Creates no shipment.
- `spedire_list_couriers`: List couriers. List the couriers enabled for the account, with their alias (the value for create\_shipment courier), service info, mockable and pickup\_type.
- `spedire_lookup_postcode`: Resolve postcode. Look up a postcode in a country to check address data before creating a shipment.
- `spedire_find_drop_off_points`: Find drop-off points. Search lockers and post offices near a city or postcode. direction sender = pickup side (ritiro), receiver = delivery side (consegna). Points come back in the raw format that create\_shipment expects. POST /v1/drop-off-points (read only).
- `spedire_get_drop_off_point`: Get a drop-off point. Return one drop-off point by vendor and point\_id (from spedire\_find\_drop\_off\_points). POST /v1/drop-off-by-id (read only).

### Changes data (3)

- `spedire_create_shipment`: Create a shipment. Create a shipment and its label with a courier. This is a real booking: it charges the account wallet credit (amount in the reply) and cannot be undone by this tool. Get the courier alias from spedire\_list\_couriers and rates from spedire\_get\_quotes first. Pass drop-off points exactly as spedire\_find\_drop\_off\_points returned them.
- `spedire_correct_address`: Correct shipment addresses. Correct the sender and receiver addresses of a shipment, for example one with address error status E. Send both full addresses.
- `spedire_book_pickup`: Book a courier pickup. Book a courier pickup on one date for a list of shipment references. The courier collects the parcels at the sender address.

### Your UsefulAPI plan (4)

- `spedire_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spedire_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SpedirePRO tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spedire_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SpedirePRO (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spedire_cancel_subscription`: Cancel the paid plan. Cancel every paid SpedirePRO subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spedire\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SpedirePRO in Claude or ChatGPT?

Compare courier rates for a parcel. Track shipments and read their event history. Find a locker or post office near an address. Create a shipment and download its label. Book a courier pickup for existing shipments. See [what you can do](https://usefulapi.io/spedire/#uses) for the details.

### Is this an official SpedirePRO product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SpedirePRO. The server calls the SpedirePRO API with your own SpedirePRO access, so it sees only the data that your account can see.

### How do I connect SpedirePRO to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SpedirePRO by UsefulAPI** and the URL `https://spedire.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SpedirePRO API key**. Then turn on **SpedirePRO by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spedire https://spedire.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spedire/#connect).

### How do I connect SpedirePRO to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SpedirePRO by UsefulAPI** and the URL `https://spedire.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SpedirePRO API key**. Then install **SpedirePRO by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SpedirePRO MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SpedirePRO API key**. See [Before you connect](https://usefulapi.io/spedire/#setup) for where to find it.

### Do I put my SpedirePRO key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SpedirePRO API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SpedirePRO credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SpedirePRO API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SpedirePRO.

### Can the AI change my SpedirePRO data?

Yes, if you approve it. 3 of the 14 SpedirePRO tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spedire_usage_status` is free). They do not change the limits of the SpedirePRO API, which still apply. Each subscription covers this SpedirePRO server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spedire_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spedire_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spedire_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SpedirePRO tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spedire_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SpedirePRO MCP server page](https://usefulapi.io/spedire/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
