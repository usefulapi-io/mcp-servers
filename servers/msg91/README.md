# MSG91 MCP server

> Read SMS templates, delivery logs and analytics; send SMS and OTP codes, verify OTPs in MSG91. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MSG91).

- Server URL: https://msg91.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/msg91/

## Connect MSG91 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MSG91 by UsefulAPI, URL https://msg91.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MSG91%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmsg91.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http msg91 https://msg91.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install msg91@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MSG91 by UsefulAPI' https://msg91.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add msg91 --url https://msg91.usefulapi.io/mcp`, then `codex mcp login msg91`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MSG91 by UsefulAPI, URL https://msg91.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MSG91 by UsefulAPI, URL https://msg91.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://msg91.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MSG91 authkey**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Copy it from your MSG91 account (the API / authkey section). The authkey is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which SMS templates do we have, and what is the template ID for order confirmations?
- How many OTP messages did we send last week, and how many were verified?
- Did the SMS to 919876543210 from request 5e1e93cad6fc054d8e759a5b get delivered?
- Send a one-time code to this phone number with our login template.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MSG91 server only.

## Tools (14)

### Read only (6)

- `msg91_list_sms_templates`: List SMS templates. List the SMS templates (flows) in the account with their flow\_id and name. Use the flow\_id as template\_id in msg91\_send\_sms.
- `msg91_get_sms_template_versions`: Get SMS template versions. Get every version of one SMS template, including which version is the default.
- `msg91_get_sms_logs`: Get SMS delivery logs. Get per-message SMS delivery logs (status, delivery time, recipient) for a window of at most 3 days that starts within the last 3 days. Filter by request\_id (from msg91\_send\_sms) for one send.
- `msg91_get_sms_analytics`: Get SMS analytics. Get aggregated SMS statistics for a date range of at most 31 days: totals, delivered, failed, rejected and credits. Dates from 1 Jan 2024 onward.
- `msg91_get_otp_logs`: Get OTP logs. Get per-message OTP delivery logs for a window of at most 3 days that starts within the last 3 days.
- `msg91_get_otp_analytics`: Get OTP analytics. Get aggregated OTP statistics for a date range (verified, failed and sent counts). Use it for dashboards and delivery monitoring.

### Changes data (4)

- `msg91_send_sms`: Send SMS (paid). SEND SMS messages to real phone numbers using an approved SMS template; each message is billed. Confirm the recipients and template first.
- `msg91_send_otp`: Send OTP (paid). SEND a one-time code by SMS to a real phone number using an OTP template; billed per message. MSG91 generates and stores the code.
- `msg91_resend_otp`: Resend OTP (paid). RESEND the last one-time code to a phone number by SMS or voice call; billed per message.
- `msg91_verify_otp`: Verify OTP. CHECK a code a user typed against the code MSG91 sent to that number. A used or expired code cannot be checked again. Returns type success or error with the reason.

### Your UsefulAPI plan (4)

- `msg91_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `msg91_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MSG91 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `msg91_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MSG91 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `msg91_cancel_subscription`: Cancel the paid plan. Cancel every paid MSG91 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run msg91\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MSG91 in Claude or ChatGPT?

Find an SMS template and its versions. Check the delivery of one SMS send. Review SMS and OTP totals. Send an SMS from an approved template. Send and check a one-time code. See [what you can do](https://usefulapi.io/msg91/#uses) for the details.

### Is this an official MSG91 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MSG91. The server calls the MSG91 API with your own MSG91 access, so it sees only the data that your account can see.

### How do I connect MSG91 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MSG91 by UsefulAPI** and the URL `https://msg91.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MSG91 authkey**. Then turn on **MSG91 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http msg91 https://msg91.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/msg91/#connect).

### How do I connect MSG91 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MSG91 by UsefulAPI** and the URL `https://msg91.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MSG91 authkey**. Then install **MSG91 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MSG91 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MSG91 authkey**. See [Before you connect](https://usefulapi.io/msg91/#setup) for where to find it.

### Do I put my MSG91 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MSG91 authkey**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MSG91 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MSG91 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MSG91.

### Can the AI change my MSG91 data?

Yes, if you approve it. 4 of the 10 MSG91 tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`msg91_usage_status` is free). They do not change the limits of the MSG91 API, which still apply. Each subscription covers this MSG91 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `msg91_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `msg91_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `msg91_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MSG91 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `msg91_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MSG91 MCP server page](https://usefulapi.io/msg91/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
