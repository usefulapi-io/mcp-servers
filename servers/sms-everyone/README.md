# SMS Everyone MCP server

> Send confirmed SMS, check credits, delivery and replies, and manage opt-outs with SMS Everyone. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SMS Everyone).

- Server URL: https://sms-everyone.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sms-everyone/

## Connect SMS Everyone to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SMS Everyone by UsefulAPI, URL https://sms-everyone.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SMS%20Everyone%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsms-everyone.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sms-everyone https://sms-everyone.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sms-everyone@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SMS Everyone by UsefulAPI' https://sms-everyone.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sms-everyone --url https://sms-everyone.usefulapi.io/mcp`, then `codex mcp login sms-everyone`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SMS Everyone by UsefulAPI, URL https://sms-everyone.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SMS Everyone by UsefulAPI, URL https://sms-everyone.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sms-everyone.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API username** and **API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the API username and password SMS Everyone provided. If you have not received them, ask SMS Everyone for API access. Sending SMS through this server spends credits from your account. Your login is used only to call the SMS Everyone API on your behalf; it is never shown to anyone.

## Example requests

- How many SMS credits do I have left on my SMS Everyone account?
- Did anyone reply to our texts today?
- Show the delivery status of campaign 11967215.
- Which phone numbers have opted out of our messages?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per SMS Everyone account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per SMS Everyone account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per SMS Everyone account, 1,000,000 tool calls / month

Each paid plan covers this SMS Everyone server only.

## Tools (15)

### Read only (7)

- `smseveryone_get_account`: Get account settings and credits. Show the SMS Everyone account: user id, remaining SMS credits, whether unicode (emoji, non-English text) is enabled and whether international messaging is allowed.
- `smseveryone_get_campaign_status`: Get campaign status. Show whether a sent or scheduled campaign is Scheduled, Running, Paused or Deleted. SMS Everyone REST: POST /api/campaign with Action status.
- `smseveryone_get_delivery_status`: Get delivery status. Delivery receipts of a campaign: one entry per destination with a timestamp, a DeliveryReceiptStatusId and a carrier code. Pass destination to see one number only. An empty list means no receipt has arrived yet (carriers can take up to 24 hours) or the campaign id is not on this account. SMS Everyone asks for no more than one request per minute in production.
- `smseveryone_list_replies`: List SMS replies. List SMS replies received on the account: received time, the sender's number (Originator), the account number it was sent to (Recipient), the text and a reference id. Always asks for a time window (the last `days` days, 1 to 7, counted back to 12am yesterday for 1, or a date range of at most 30 days), which leaves the replies available for later calls. Default: days 1. Production polling is limited to once per minute per account through this MCP; five minutes is recommended.
- `smseveryone_list_optouts`: List opted-out numbers. List phone numbers in the account's optout database (messages to them are never sent): number, date added, reason. The API returns the whole list; this tool shows the first `limit` entries and the total. SMS Everyone REST: POST /api/optouts with Action list.
- `smseveryone_list_contact_lists`: List contact lists. List the stored lists (CRM groups) of mobile numbers: list id (CrmId), description and number count. SMS Everyone REST: POST /api/crm with Action list.
- `smseveryone_get_contact_list`: Get the numbers in a contact list. Show the mobile numbers stored in one list. The API returns the whole list; this tool shows the first `limit` numbers and the total count. SMS Everyone REST: POST /api/crm with Action details.

### Changes data (4)

- `smseveryone_send_sms`: Send SMS. WRITE: SENDS REAL SMS to real people and SPENDS CREDITS from the user's SMS Everyone account; a sent message cannot be recalled (a campaign scheduled for later can be cancelled with cancel\_campaign). One message text to 1 to 25 phone numbers in international format without "+" (e.g. 61400123456 for Australia, 6421123456 for New Zealand). Cost = credits per part x number of parts x recipients: a text is 160 characters per part (153 when longer), and one emoji or non-English character makes it unicode: 70 characters per part (67 when longer), more credits. Numbers on the account's optout list are skipped. The originator is where the message appears to come from and must be one registered with SMS Everyone for the account (an Australian alphanumeric sender must be ACMA registered). Optional time\_scheduled (YYYYMMDDHHmm in the account's time zone; a time in the past sends at once). Only send what the user explicitly asked for; confirm the text, recipients and sender first. No stored lists, no bulk. SMS Everyone REST: POST /api/campaign with Action create.
- `smseveryone_cancel_campaign`: Cancel a scheduled campaign. WRITE: deletes a scheduled SMS campaign so it is not sent. Only works before the campaign start time (afterwards SMS Everyone refuses it with an error code). It cannot be undone. SMS Everyone REST: POST /api/campaign with Action delete.
- `smseveryone_pause_campaign`: Pause a campaign. WRITE: pauses a scheduled campaign (or one that is sending; SMS Everyone sends over 1000 messages a second, so a running campaign usually finishes first). A campaign scheduled in the past cannot be paused. This server has no way to resume it: the user must do that in SMS Everyone. SMS Everyone REST: POST /api/campaign with Action pause.
- `smseveryone_add_optouts`: Opt numbers out. WRITE: adds 1 to 25 phone numbers to the account's optout database, so no later campaign is sent to them. This server cannot opt a number back in. Do it only when the user asks. SMS Everyone REST: POST /api/optouts with Action add.

### Your UsefulAPI plan (4)

- `smseveryone_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smseveryone_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SMS Everyone tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smseveryone_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SMS Everyone (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smseveryone_cancel_subscription`: Cancel the paid plan. Cancel every paid SMS Everyone subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smseveryone\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SMS Everyone in Claude or ChatGPT?

Check credits before sending. Follow campaign progress and delivery. Review recent customer replies. Send a confirmed reminder or alert. Record customer opt-outs. See [what you can do](https://usefulapi.io/sms-everyone/#uses) for the details.

### Is this an official SMS Everyone product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SMS Everyone. The server calls the SMS Everyone API with your own SMS Everyone access, so it sees only the data that your account can see.

### How do I connect SMS Everyone to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SMS Everyone by UsefulAPI** and the URL `https://sms-everyone.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API username** and **API password**. Then turn on **SMS Everyone by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sms-everyone https://sms-everyone.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sms-everyone/#connect).

### How do I connect SMS Everyone to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SMS Everyone by UsefulAPI** and the URL `https://sms-everyone.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API username** and **API password**. Then install **SMS Everyone by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SMS Everyone MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API username** and **API password**. See [Before you connect](https://usefulapi.io/sms-everyone/#setup) for where to find them.

### Do I put my SMS Everyone key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API username** and **API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SMS Everyone credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SMS Everyone API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SMS Everyone.

### Can the AI change my SMS Everyone data?

Yes, if you approve it. 4 of the 11 SMS Everyone tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smseveryone_usage_status` is free). They do not change the limits of the SMS Everyone API, which still apply. Each subscription covers this SMS Everyone server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smseveryone_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smseveryone_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smseveryone_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SMS Everyone tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smseveryone_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SMS Everyone MCP server page](https://usefulapi.io/sms-everyone/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
