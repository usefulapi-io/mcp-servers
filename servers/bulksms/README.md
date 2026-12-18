# BulkSMS MCP server

> Read BulkSMS messages, replies, profile and webhooks; send SMS to up to 10 numbers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BulkSMS).

- Server URL: https://bulksms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bulksms/

## Connect BulkSMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BulkSMS by UsefulAPI, URL https://bulksms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BulkSMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbulksms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bulksms https://bulksms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bulksms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BulkSMS by UsefulAPI' https://bulksms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bulksms --url https://bulksms.usefulapi.io/mcp`, then `codex mcp login bulksms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BulkSMS by UsefulAPI, URL https://bulksms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BulkSMS by UsefulAPI, URL https://bulksms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bulksms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API token ID** and **API token secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in BulkSMS under **Settings \> Developer Settings \> API Tokens** (not your account password). Sending SMS through this server spends credits from your account. Your token is used only to call the BulkSMS API on your behalf; it is never shown to anyone.

## Example requests

- How many SMS credits do I have left in my account?
- Show the text messages we sent since yesterday and their delivery status.
- Did anyone reply to the text I sent this morning?
- Which phone numbers are blocked from receiving our messages?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BulkSMS server only.

## Tools (12)

### Read only (6)

- `bulksms_get_profile`: Get account profile and credits. Show the BulkSMS account: username, credit balance, credit limit, whether credit transfer is allowed, the daily message quota (size and remaining today) and the sender ids this account may use. Company and billing details are left out.
- `bulksms_list_messages`: List messages. List sent (SENT) and received (RECEIVED) SMS messages, newest first by default. BulkSMS limits the window to the last 7 days unless submission\_date\_from is given. To page newest-first, pass before\_id = the smallest id of the previous page; with sort\_order ASCENDING pass after\_id = the largest id of the previous page. REST: GET /messages with a `filter` built from the arguments.
- `bulksms_get_message`: Get message. Get one sent or received message by its id: body, recipient, delivery status, number of parts and credit cost.
- `bulksms_list_replies`: List replies to a sent message. List the received (RECEIVED) replies linked to a sent message id. Only messages sent with a REPLIABLE sender have linked replies. An empty list means none or an unknown id.
- `bulksms_list_blocked_numbers`: List blocked numbers. List phone numbers the account may not send to (added via the API, by a recipient replying STOP, or by BulkSMS). To page, pass min\_id = the largest id of the previous page + 1.
- `bulksms_list_webhooks`: List webhooks. List the account's webhooks (name, trigger SENT/RECEIVED, active flag, invoke option). Only the host of each webhook URL is shown: the path and query can hold a secret. Read-only: webhooks are not changed by this server.

### Changes data (2)

- `bulksms_send_message`: Send SMS. WRITE: SENDS REAL SMS to real people and SPENDS CREDITS from the user's BulkSMS account; it cannot be undone or recalled. One message text to 1 to 10 phone numbers in international format (e.g. +447700900000). Cost = credits per message part x number of parts x number of recipients (about 1 credit per 160-character GSM part to a standard-route destination; the exact cost depends on the destination and appears as creditCost on the sent messages afterwards). Messages longer than one part are concatenated up to max\_parts parts (default 3). Non-GSM characters (emoji, accents outside GSM 03.38) are replaced by "?" unless auto\_unicode is true, which sends Unicode (shorter parts, more credits). Messages to blocked numbers still cost credits. Only send what the user explicitly asked for, confirm the text and recipients first. No groups, no scheduling. Texts containing BulkSMS template placeholders such as {F0###}, {fn###} or {sn###} are rejected (they would merge contact data).
- `bulksms_block_number`: Block a phone number. WRITE: adds ONE phone number to the account's blocked list, so that no further messages are sent to it (a send to a blocked number fails with FAILED.BLOCKED and still costs credits). This API has no way to remove a block again: do it only when the user asks for it.

### Your UsefulAPI plan (4)

- `bulksms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bulksms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BulkSMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bulksms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BulkSMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bulksms_cancel_subscription`: Cancel the paid plan. Cancel every paid BulkSMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bulksms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BulkSMS in Claude or ChatGPT?

Check our credits, daily quota and sender ids. Review sent and received messages and their status. Check if anyone replied to a message. Check blocked numbers and webhooks. Send a text message to up to 10 numbers. Block a phone number. See [what you can do](https://usefulapi.io/bulksms/#uses) for the details.

### Is this an official BulkSMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BulkSMS. The server calls the BulkSMS API with your own BulkSMS access, so it sees only the data that your account can see.

### How do I connect BulkSMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BulkSMS by UsefulAPI** and the URL `https://bulksms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API token ID** and **API token secret**. Then turn on **BulkSMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bulksms https://bulksms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bulksms/#connect).

### How do I connect BulkSMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BulkSMS by UsefulAPI** and the URL `https://bulksms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API token ID** and **API token secret**. Then install **BulkSMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BulkSMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API token ID** and **API token secret**. See [Before you connect](https://usefulapi.io/bulksms/#setup) for where to find them.

### Do I put my BulkSMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API token ID** and **API token secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BulkSMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BulkSMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BulkSMS.

### Can the AI change my BulkSMS data?

Yes, if you approve it. 2 of the 8 BulkSMS tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bulksms_usage_status` is free). They do not change the limits of the BulkSMS API, which still apply. Each subscription covers this BulkSMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bulksms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bulksms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bulksms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BulkSMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bulksms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BulkSMS MCP server page](https://usefulapi.io/bulksms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
