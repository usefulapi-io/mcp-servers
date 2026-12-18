# smsmode MCP server

> Read smsmode balance, messages, replies, campaigns and usage; send SMS to up to 10 numbers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by smsmode).

- Server URL: https://smsmode.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smsmode/

## Connect smsmode to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name smsmode by UsefulAPI, URL https://smsmode.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=smsmode%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmsmode.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smsmode https://smsmode.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smsmode@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'smsmode by UsefulAPI' https://smsmode.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smsmode --url https://smsmode.usefulapi.io/mcp`, then `codex mcp login smsmode`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name smsmode by UsefulAPI, URL https://smsmode.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name smsmode by UsefulAPI, URL https://smsmode.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smsmode.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **smsmode API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an API key in your smsmode account under **Settings → Developers** ([ui.smsmode.com/settings/dev](https://ui.smsmode.com/settings/dev)). Its role (user, manager or administrator) decides what it can see. Your key is used only to call the smsmode API on your behalf; it is never shown to anyone.

## Example requests

- How much SMS credit do I have left on my account?
- How many texts did we send last month and what did they cost?
- Show my SMS campaigns and how many messages in each were delivered.
- Were yesterday's appointment reminder texts all delivered?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per organisation, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per organisation, 100,000 tool calls / month
- Max: $95/mo · $950/yr per organisation, 1,000,000 tool calls / month

Each paid plan covers this smsmode server only.

## Tools (17)

### Read only (11)

- `smsmode_get_balance`: Get the account balance. The credit balance of the connected smsmode account (and sub-organisations an administrator key can see): amount and currency (negative = owed on a POST\_PAY account), payment type (PRE\_PAY / POST\_PAY), state, monthly consumption and its limit. Good first call; check it before sending SMS.
- `smsmode_get_organisation`: Get an organisation. Full details of one organisation: contacts, addresses, company information, balance, monthly limit and consumption.
- `smsmode_list_channels`: List channels. List messaging channels (SMS or RCS; flow TRANSACTIONAL / MARKETING / OTP) with default sender, daily and monthly limits and consumption. A channel id is needed to scope messages or consumption to one channel.
- `smsmode_get_channel`: Get a channel. Details of one channel: type, flow, default sender ID and authorized sender IDs, limits and consumption.
- `smsmode_list_consumptions`: List consumption statistics. Sent-message counts and money spent per month or per day (price amount and currency), optionally for one channel. Default: monthly, the last 3 months.
- `smsmode_get_consumption`: Get a consumption with its breakdown. One consumption record broken down by country (mcc) or network (mccMnc) with quantity and price per sub-item, optionally with delivery statuses.
- `smsmode_lookup_number`: Look up a phone number's network. Country and mobile network (mcc/mnc, operator) of a phone number. Only for customers with a premium smsmode subscription and, for now, only French numbers (403 otherwise).
- `smsmode_list_messages`: List sent and received messages. Messages with delivery status (SCHEDULED, ENROUTE, DELIVERED, UNDELIVERABLE, UNDELIVERED; status.detail names the cause), recipient, sender, text, parts and price. Default window: the last 10 days. Filter by direction (MT = sent, MO = replies received), recipient, your reference, channel or campaign. Paged: pass next\_page as page.
- `smsmode_get_message`: Get a message and its delivery status. One message: delivery status and detail, delivery date, recipient network, text, parts and price.
- `smsmode_list_campaigns`: List SMS campaigns. Existing SMS campaigns (grouped sends) with status SCHEDULED / ONGOING / ENDED, quantity, price and per-status delivery counts. Read only: this server does not send campaigns.
- `smsmode_get_campaign`: Get an SMS campaign. One campaign: state, period, recipients count, text, price and delivery counts per status. Use smsmode\_list\_messages with campaign\_id for its individual messages.

### Changes data (2)

- `smsmode_send_sms`: Send an SMS to 1-10 recipients. WRITE, SPENDS CREDIT: sends one SMS text to 1 to 10 recipients (one message each, a batch of unit messages) and texts REAL people immediately, or at send\_at. Cost: every message is charged to the account at its destination's price per SMS part (GSM7: 160 characters for 1 part, 306 for 2, 459 for 3...; UNICODE: 70, 134, 201...); the accept reply returns each message's id and status (the price may only appear later on smsmode\_get\_message / smsmode\_list\_messages; total\_price is given when present). A batch can partly fail: failures lists the refused numbers, which are not charged. A message is never retried: after a timeout or error, check smsmode\_list\_messages (ref\_client) before sending again. Max 10 recipients, no campaigns or lists. Check smsmode\_get\_balance first.
- `smsmode_cancel_scheduled_message`: Cancel a scheduled message. WRITE: cancels ONE message that is still scheduled (status SCHEDULED, sent with send\_at) so it is not sent; smsmode refuses messages already sent. Cannot be undone.

### Your UsefulAPI plan (4)

- `smsmode_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smsmode_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the smsmode tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smsmode_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for smsmode (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smsmode_cancel_subscription`: Cancel the paid plan. Cancel every paid smsmode subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smsmode\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with smsmode in Claude or ChatGPT?

Check your SMS credit balance. See how many texts were sent and what they cost. Check whether messages were delivered. Review SMS campaigns and delivery counts. Check channels, sender IDs and limits. Send a text, or cancel one that is still scheduled. See [what you can do](https://usefulapi.io/smsmode/#uses) for the details.

### Is this an official smsmode product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by smsmode. The server calls the smsmode API with your own smsmode access, so it sees only the data that your account can see.

### How do I connect smsmode to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **smsmode by UsefulAPI** and the URL `https://smsmode.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **smsmode API key**. Then turn on **smsmode by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smsmode https://smsmode.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smsmode/#connect).

### How do I connect smsmode to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **smsmode by UsefulAPI** and the URL `https://smsmode.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **smsmode API key**. Then install **smsmode by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted smsmode MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **smsmode API key**. See [Before you connect](https://usefulapi.io/smsmode/#setup) for where to find it.

### Do I put my smsmode key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **smsmode API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my smsmode credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the smsmode API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in smsmode.

### Can the AI change my smsmode data?

Yes, if you approve it. 2 of the 13 smsmode tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smsmode_usage_status` is free). They do not change the limits of the smsmode API, which still apply. Each subscription covers this smsmode server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smsmode_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smsmode_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smsmode_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a smsmode tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smsmode_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [smsmode MCP server page](https://usefulapi.io/smsmode/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
