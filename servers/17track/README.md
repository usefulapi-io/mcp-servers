# 17TRACK MCP server

> Track parcels across 3000+ carriers with 17TRACK: register numbers, read tracking events and quota. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by 17TRACK).

- Server URL: https://17track.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/17track/

## Connect 17TRACK to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name 17TRACK by UsefulAPI, URL https://17track.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=17TRACK%20by%20UsefulAPI&connectorUrl=https%3A%2F%2F17track.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http 17track https://17track.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install 17track@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web '17TRACK by UsefulAPI' https://17track.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add 17track --url https://17track.usefulapi.io/mcp`, then `codex mcp login 17track`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name 17TRACK by UsefulAPI, URL https://17track.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name 17TRACK by UsefulAPI, URL https://17track.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://17track.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **17TRACK Security Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the 17TRACK API dashboard under **Settings → Security Key**. Registering a number uses your own tracking quota. Do not enable an IP whitelist for this key: this hosted server has no fixed IP address. Your key is used only to call the 17TRACK API on your behalf; it is never shown to anyone.

## Example requests

- Which of my tracked parcels have already been delivered?
- How much of my tracking quota have I used so far?
- List the parcels I am tracking and their current delivery status.
- Start tracking these two parcel numbers for me: RR123456789CN and RR987654321CN.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this 17TRACK server only.

## Tools (13)

### Read only (3)

- `track17_get_quota`: Get tracking quota. The account's tracking quota: total, used, remaining, used today, the daily registration limit (0 = no limit) and the free e-mail quota. Each registered tracking number uses 1 quota.
- `track17_list_tracking_numbers`: List registered tracking numbers. Search the tracking numbers registered on this account (40 per page) with their carrier, status, registration and last-update times, and latest event; fields without a value are left out. Filter by number(s), carrier, tracking state, package status or registration date. Free: it does not use quota.
- `track17_get_tracking`: Get tracking details. Full tracking details (status, sub-status, milestones, every carrier event with time and location, estimated delivery) for up to 10 numbers that are ALREADY registered on this account. Free: it does not use quota. A number that is not registered comes back in `rejected` — register it first with track17\_register\_numbers, or use track17\_realtime\_lookup.

### Changes data (6)

- `track17_realtime_lookup`: Real-time lookup of one number. WRITE (uses quota): look up ONE tracking number directly at the carrier right now, without registering it. Costs 1 quota per call (standard: carrier data up to 3 hours old). If the number is already registered, a changed result is also pushed to the account. Not supported for USPS, Royal Mail, Australia Post, Direct Freight Express, DHL eCommerce US and DHL Global Forwarding; some accounts are not enabled for real-time lookups.
- `track17_register_numbers`: Register tracking numbers. WRITE (uses quota): start tracking up to 10 tracking numbers per call. Each ACCEPTED number costs 1 quota from this account (see track17\_get\_quota); rejected numbers cost nothing. Deleting and re-registering a number costs again. 17TRACK then updates the status itself every 6-12 hours; read it with track17\_get\_tracking. The carrier is detected automatically unless a carrier code is given. No e-mail notifications are enabled.
- `track17_change_carrier`: Change the carrier of a number. WRITE: assign a different carrier to registered tracking numbers (up to 10 per call), for example when auto-detection picked the wrong one. A number can change carrier at most 5 times, and a successful change can be charged as one shipment (see track17\_get\_quota).
- `track17_change_tag`: Change the tag of a number. WRITE: set the tag (your own label, max 100 characters) of a registered tracking number. It replaces the old tag. Free.
- `track17_stop_tracking`: Stop tracking numbers. WRITE: stop tracking registered numbers (up to 10 per call). The numbers stay in the account for 90 days with their history and can be restarted ONCE each with track17\_retrack. Stopping does not refund quota.
- `track17_retrack`: Restart tracking of stopped numbers. WRITE: restart tracking of stopped numbers (up to 10 per call). Each number can be restarted only ONCE in its lifetime, so a second restart is rejected.

### Your UsefulAPI plan (4)

- `track17_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `track17_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the 17TRACK tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `track17_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for 17TRACK (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `track17_cancel_subscription`: Cancel the paid plan. Cancel every paid 17TRACK subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run track17\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with 17TRACK in Claude or ChatGPT?

List tracked parcels and their delivery status. Read the full history of a parcel. Look up one number directly at the carrier. Start tracking new parcel numbers. Fix a carrier, label a number or stop tracking. See [what you can do](https://usefulapi.io/17track/#uses) for the details.

### Is this an official 17TRACK product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by 17TRACK. The server calls the 17TRACK API with your own 17TRACK access, so it sees only the data that your account can see.

### How do I connect 17TRACK to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **17TRACK by UsefulAPI** and the URL `https://17track.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **17TRACK Security Key**. Then turn on **17TRACK by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http 17track https://17track.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/17track/#connect).

### How do I connect 17TRACK to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **17TRACK by UsefulAPI** and the URL `https://17track.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **17TRACK Security Key**. Then install **17TRACK by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted 17TRACK MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **17TRACK Security Key**. See [Before you connect](https://usefulapi.io/17track/#setup) for where to find it.

### Do I put my 17TRACK key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **17TRACK Security Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my 17TRACK credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the 17TRACK API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in 17TRACK.

### Can the AI change my 17TRACK data?

Yes, if you approve it. 6 of the 9 17TRACK tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`track17_usage_status` is free). They do not change the limits of the 17TRACK API, which still apply. Each subscription covers this 17TRACK server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `track17_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `track17_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `track17_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a 17TRACK tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `track17_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [17TRACK MCP server page](https://usefulapi.io/17track/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
