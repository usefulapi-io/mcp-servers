# Twilio MCP server

> Read messages, calls, numbers and usage; send SMS and end calls in Twilio. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Twilio).

- Server URL: https://twilio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/twilio/

## Connect Twilio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Twilio by UsefulAPI, URL https://twilio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Twilio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftwilio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http twilio https://twilio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install twilio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Twilio by UsefulAPI' https://twilio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add twilio --url https://twilio.usefulapi.io/mcp`, then `codex mcp login twilio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Twilio by UsefulAPI, URL https://twilio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Twilio by UsefulAPI, URL https://twilio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://twilio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account SID (starts with AC)** and **Auth Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both on the Twilio Console dashboard (**Account Info**). The Auth Token is sent only to call the Twilio API on your behalf; it is never shown to anyone. Use the main Auth Token, or a sub-account's own values.

## Example requests

- How many SMS messages failed to deliver this week, and why?
- Show the calls that ended in no-answer yesterday.
- Send a text to +14155550123 saying the order has shipped.
- What did we spend on SMS last month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Twilio server only.

## Tools (16)

### Read only (10)

- `twilio_get_account`: Get account. Get the Twilio account for the connected credentials: friendly name, status (active/suspended/closed), type, and created date. Good first call to confirm which account is connected.
- `twilio_get_balance`: Get account balance. Get the prepaid account balance and currency. Trial and postpaid accounts may return a zero or not-applicable balance.
- `twilio_list_messages`: List messages. List SMS, MMS and WhatsApp messages on the account, newest first. Filter by recipient, sender and sent date.
- `twilio_get_message`: Get a message. Get one message by SID: status (queued, sent, delivered, undelivered, failed), error code, price and segment count.
- `twilio_list_calls`: List calls. List voice calls on the account, newest first. Filter by number, status and start date.
- `twilio_get_call`: Get a call. Get one call by SID: status, direction, duration, price, start and end times.
- `twilio_list_incoming_phone_numbers`: List phone numbers. List the Twilio phone numbers the account owns: number, friendly name, capabilities (voice, SMS, MMS) and configured webhook URLs.
- `twilio_list_conferences`: List conferences. List voice conferences on the account, with friendly name and status (init, in-progress, completed).
- `twilio_list_recordings`: List recordings. List call and conference recordings on the account: SID, duration, status and the parent call or conference.
- `twilio_get_usage_records`: Get usage records. Get billed usage and cost for a period by category (for example sms-outbound, calls, phonenumbers). Use start\_date and end\_date to choose the period.

### Changes data (2)

- `twilio_send_sms`: Send an SMS or MMS. SEND a real SMS (or MMS when media\_url is set) from the account to a phone number. This costs money and reaches a real person; it cannot be undone. Use a From number you own, or a messaging\_service\_sid.
- `twilio_end_call`: End a live call. END a call that is in progress or ringing by setting its status to completed. The caller and callee are disconnected. Repeating it on an ended call is harmless. Twilio API: POST /2010-04-01/Accounts/{AccountSid}/Calls/{Sid}.json with Status=completed.

### Your UsefulAPI plan (4)

- `twilio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `twilio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Twilio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `twilio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Twilio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `twilio_cancel_subscription`: Cancel the paid plan. Cancel every paid Twilio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run twilio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Twilio in Claude or ChatGPT?

Check why SMS messages failed. Review calls and recordings. Check usage and cost by category. Send one SMS from your number. End a live call. See [what you can do](https://usefulapi.io/twilio/#uses) for the details.

### Is this an official Twilio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Twilio. The server calls the Twilio API with your own Twilio access, so it sees only the data that your account can see.

### How do I connect Twilio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Twilio by UsefulAPI** and the URL `https://twilio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account SID (starts with AC)** and **Auth Token**. Then turn on **Twilio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http twilio https://twilio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/twilio/#connect).

### How do I connect Twilio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Twilio by UsefulAPI** and the URL `https://twilio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account SID (starts with AC)** and **Auth Token**. Then install **Twilio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Twilio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account SID (starts with AC)** and **Auth Token**. See [Before you connect](https://usefulapi.io/twilio/#setup) for where to find them.

### Do I put my Twilio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account SID (starts with AC)** and **Auth Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Twilio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Twilio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Twilio.

### Can the AI change my Twilio data?

Yes, if you approve it. 2 of the 12 Twilio tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`twilio_usage_status` is free). They do not change the limits of the Twilio API, which still apply. Each subscription covers this Twilio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `twilio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `twilio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `twilio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Twilio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `twilio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Twilio MCP server page](https://usefulapi.io/twilio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
