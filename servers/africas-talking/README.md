# Africa's Talking MCP server

> Read Africa's Talking balance, incoming SMS, transactions; send SMS, airtime, data and voice calls. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Africa's Talking).

- Server URL: https://africas-talking.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/africas-talking/

## Connect Africa's Talking to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Africa's Talking by UsefulAPI, URL https://africas-talking.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Africa's%20Talking%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fafricas-talking.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http africas-talking https://africas-talking.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install africas-talking@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Africa'\''s Talking by UsefulAPI' https://africas-talking.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add africas-talking --url https://africas-talking.usefulapi.io/mcp`, then `codex mcp login africas-talking`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Africa's Talking by UsefulAPI, URL https://africas-talking.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Africa's Talking by UsefulAPI, URL https://africas-talking.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://africas-talking.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **App username** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in your Africa's Talking dashboard: open the app, then **Settings → API Key** at **account.africastalking.com**. The username is the one you chose when creating the app, shown on the app dashboard; it is not the app name ("sandbox" for the free sandbox app). Sends spend your account credit, so every send tool asks the assistant for your approval first. Your key is used only to call the Africa's Talking API on your behalf; it is never shown to anyone.

## Example requests

- What is my Africa's Talking balance?
- Fetch the incoming SMS on my shortcode since message 0.
- Send an SMS to +254711000000 saying the order is ready (ask me to confirm first).
- Check the status of airtime transaction ATPid\_abc123.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Africa's Talking server only.

## Tools (14)

### Read only (6)

- `africastalking_get_balance`: Get account balance. The Africa's Talking app balance (SMS/airtime wallet), e.g. {"balance": "KES 1250.0000"}. The sandbox app has no balance.
- `africastalking_fetch_messages`: Fetch received SMS. Fetch incoming SMS received on your shortcodes/numbers, oldest first, in batches (default 25 per call). Pass last\_received\_id (0 for the first call, then `next_last_received_id` from the previous reply) to move through them; `has_more` stays true while a call returns messages, so keep calling until `count` is 0. Optional shortcode and keyword filters.
- `africastalking_find_airtime_transaction`: Find airtime transaction. Look up an airtime transaction by its transaction id (the requestId / ATPid\_... from a send reply): status, amount, destination and discount.
- `africastalking_find_mobile_data_transaction`: Find mobile data transaction. Look up a mobile data transaction by its transactionId (from a send reply): status, product, destination and cost. GET bundles /query/transaction/find.
- `africastalking_get_mobile_data_wallet_balance`: Get mobile data wallet balance. The balance of the mobile data wallet, e.g. {"status": "Success", "balance": "KES 500.0000"}. GET bundles /query/wallet/balance.
- `africastalking_get_voice_queue_status`: Get voice queue status. Number of outbound calls currently queued on each of your voice numbers. Live apps only. POST voice /queueStatus (a read: nothing is changed).

### Changes data (4)

- `africastalking_send_sms`: Send SMS. WRITE: send one text message to up to 100 phone numbers. Spends account credit and delivers to real phones (the sandbox app only reaches the simulator). Needs confirm=true after the user approved the recipients and text. Returns the vendor's per-recipient status (statusCode 101 = sent), message ids and cost. Never retried.
- `africastalking_send_airtime`: Send airtime. WRITE: top up mobile airtime for up to 25 phone numbers. Spends account credit immediately and cannot be reversed. Needs confirm=true after the user approved each number and amount. Amounts are in the given ISO currency (e.g. KES, UGX, TZS). Pass an idempotency\_key to make a retry safe. Returns per-number status and requestId (use africastalking\_find\_airtime\_transaction to follow up).
- `africastalking_send_mobile_data`: Send mobile data bundle. WRITE: send mobile data bundles to up to 25 phone numbers from your Africa's Talking data wallet. Spends wallet credit and cannot be reversed. Needs confirm=true after the user approved each number and bundle. product\_name is your data product (created in the Africa's Talking dashboard). Pass an idempotency\_key to make a retry safe. Returns per-number status and transactionId (see africastalking\_find\_mobile\_data\_transaction). POST bundles /mobile/data/request.
- `africastalking_make_voice_call`: Make voice call. WRITE: place an outbound voice call from one of your Africa's Talking numbers to up to 10 phone numbers. The call is billed and rings real phones; what is said is decided by the voice callback URL configured for the number in the dashboard. Needs confirm=true after the user approved the numbers. Live apps only (the sandbox has no voice service). Returns a per-number queue status. POST voice /call.

### Your UsefulAPI plan (4)

- `africastalking_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `africastalking_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Africa's Talking tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `africastalking_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Africa's Talking (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `africastalking_cancel_subscription`: Cancel the paid plan. Cancel every paid Africa's Talking subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run africastalking\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Africa's Talking in Claude or ChatGPT?

Check your account and data wallet balance. Read incoming SMS on your shortcode. Send an SMS to a list of numbers. Top up airtime or send data bundles. Check the status of an airtime or data transaction. Call numbers and check the voice queue. See [what you can do](https://usefulapi.io/africas-talking/#uses) for the details.

### Is this an official Africa's Talking product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Africa's Talking. The server calls the Africa's Talking API with your own Africa's Talking access, so it sees only the data that your account can see.

### How do I connect Africa's Talking to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Africa's Talking by UsefulAPI** and the URL `https://africas-talking.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **App username** and **API key**. Then turn on **Africa's Talking by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http africas-talking https://africas-talking.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/africas-talking/#connect).

### How do I connect Africa's Talking to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Africa's Talking by UsefulAPI** and the URL `https://africas-talking.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **App username** and **API key**. Then install **Africa's Talking by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Africa's Talking MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **App username** and **API key**. See [Before you connect](https://usefulapi.io/africas-talking/#setup) for where to find them.

### Do I put my Africa's Talking key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **App username** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Africa's Talking credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Africa's Talking API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Africa's Talking.

### Can the AI change my Africa's Talking data?

Yes, if you approve it. 4 of the 10 Africa's Talking tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`africastalking_usage_status` is free). They do not change the limits of the Africa's Talking API, which still apply. Each subscription covers this Africa's Talking server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `africastalking_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `africastalking_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `africastalking_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Africa's Talking tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `africastalking_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Africa's Talking MCP server page](https://usefulapi.io/africas-talking/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
