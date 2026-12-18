# Walletap MCP server

> Read templates and passes; issue, update, stamp or notify wallet passes in Walletap. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Walletap).

- Server URL: https://walletap.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/walletap/

## Connect Walletap to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Walletap by UsefulAPI, URL https://walletap.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Walletap%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwalletap.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http walletap https://walletap.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install walletap@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Walletap by UsefulAPI' https://walletap.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add walletap --url https://walletap.usefulapi.io/mcp`, then `codex mcp login walletap`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Walletap by UsefulAPI, URL https://walletap.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Walletap by UsefulAPI, URL https://walletap.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://walletap.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Walletap API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Walletap → **Settings → API keys** (account owner, paid plan). Use a key with only the scopes you need, for example **Manage passes**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List my Walletap templates and tell me which one is the coffee loyalty card.
- Issue a loyalty pass to maya.chen@example.com with two stamps already collected, but do not email it yet.
- Add one stamp to the pass with external id harbour-crm-1042 on template tmpl\_123, using receipt 88412 as the idempotency key.
- Find the pass for +385915550142 on the gym membership template and show its wallet install count.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Walletap server only.

## Tools (13)

### Read only (5)

- `walletap_list_templates`: List templates. List the account's pass templates (loyalty, membership, ticket, gift card, offer, generic) with their ids and names. Use this first to find a template\_id. Walletap API: GET /templates. Needs the templates.viewAll scope.
- `walletap_get_template`: Get a template. Read one template, including its design as a JSON string. Parse its pass field to find each field id before you issue a pass. Walletap API: GET /templates/{id}. Needs the templates.viewAll scope.
- `walletap_get_pass`: Get a pass. Read one pass: its links, wallet install state (deviceCount) and id. Give pass\_id, or external\_id with template\_id. For field values use walletap\_list\_passes or walletap\_search\_passes. Walletap API: GET /pass. Needs the passes.viewAll scope.
- `walletap_list_passes`: List a template's passes. List the passes issued from one template, newest first, with their field values, stamp count, validity and wallet install count. Page with starting\_after. Walletap API: GET /passes. Needs the passes.viewAll scope. Holder contact details are returned: handle them as personal data.
- `walletap_search_passes`: Find passes by email or phone. Find the passes on one template whose email or phone number equals the search text exactly. Emails are matched in lower case. Walletap API: GET /passes/search. Needs the passes.viewAll scope. Holder contact details are returned: handle them as personal data.

### Changes data (4)

- `walletap_create_pass`: Issue a pass. WRITE: issue one pass from a template for one customer. Field values must match the template's field ids. Walletap email and SMS delivery is OFF unless send\_to\_email or send\_to\_phone is true. Walletap API: POST /pass. Needs the passes.create scope.
- `walletap_update_pass`: Update a pass. WRITE: change field values or validity of one pass. Send only the fields to change. Set is\_valid false to void a pass (the wallet moves it to expired passes), true to reactivate. Moving validUntil into the future also reactivates a voided or expired pass. Walletap API: PATCH /pass. Needs the passes.edit scope.
- `walletap_stamp_pass`: Add or remove stamps. WRITE: change the stamp count of one stamp-card pass. Use an idempotency\_key per real visit (for example the receipt number) so a retry counts once. Walletap API: PATCH /pass with stampOperation. Needs the scanning.stamp scope.
- `walletap_notify_pass`: Notify a pass holder. WRITE: send one message to the holder of one pass. Walletap adds it to the pass and tries a phone notification. Read success, delivery and code in the reply: Apple Wallet may report no\_registered\_devices or unchanged\_message (no alert sent), and Google Wallet may report delivered\_without\_push (on the pass, no alert). Walletap API: POST /pass/{id}/notify. Needs the campaigns.send scope.

### Your UsefulAPI plan (4)

- `walletap_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `walletap_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Walletap tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `walletap_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Walletap (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `walletap_cancel_subscription`: Cancel the paid plan. Cancel every paid Walletap subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run walletap\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Walletap in Claude or ChatGPT?

Find a template and the passes issued from it. Check one pass and its wallet installs. Issue a loyalty pass to a customer. Add stamps for a real visit. Void, reactivate or message a pass holder. See [what you can do](https://usefulapi.io/walletap/#uses) for the details.

### Is this an official Walletap product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Walletap. The server calls the Walletap API with your own Walletap access, so it sees only the data that your account can see.

### How do I connect Walletap to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Walletap by UsefulAPI** and the URL `https://walletap.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Walletap API key**. Then turn on **Walletap by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http walletap https://walletap.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/walletap/#connect).

### How do I connect Walletap to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Walletap by UsefulAPI** and the URL `https://walletap.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Walletap API key**. Then install **Walletap by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Walletap MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Walletap API key**. See [Before you connect](https://usefulapi.io/walletap/#setup) for where to find it.

### Do I put my Walletap key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Walletap API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Walletap credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Walletap API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Walletap.

### Can the AI change my Walletap data?

Yes, if you approve it. 4 of the 9 Walletap tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`walletap_usage_status` is free). They do not change the limits of the Walletap API, which still apply. Each subscription covers this Walletap server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `walletap_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `walletap_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `walletap_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Walletap tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `walletap_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Walletap MCP server page](https://usefulapi.io/walletap/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
