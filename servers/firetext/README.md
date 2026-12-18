# FireText MCP server

> Read FireText credit, messages and reports; send an SMS to up to 10 numbers; manage opt-outs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FireText).

- Server URL: https://firetext.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/firetext/

## Connect FireText to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FireText by UsefulAPI, URL https://firetext.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FireText%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffiretext.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http firetext https://firetext.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install firetext@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FireText by UsefulAPI' https://firetext.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add firetext --url https://firetext.usefulapi.io/mcp`, then `codex mcp login firetext`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FireText by UsefulAPI, URL https://firetext.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FireText by UsefulAPI, URL https://firetext.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://firetext.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FireText API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Log in to FireText and open **Settings \> API** to view or generate a key ([API docs](https://www.firetext.co.uk/docs)). Your key is used only to call the FireText API on your behalf; it is never shown to anyone. You can revoke it by generating a new one.

## Example requests

- How many SMS credits do I have left on my account today?
- How many texts did I send last month and how many credits did they use?
- Who has opted out of receiving my text messages so far?
- Which messages are scheduled to go out later?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FireText server only.

## Tools (17)

### Read only (10)

- `firetext_get_credit`: Get SMS credit. Number of SMS credits (messages) remaining on the FireText account or a sub-account. FireText: /credit.
- `firetext_list_received_messages`: List received messages. Inbound SMS received on the account's FireText numbers/keywords (messageID, sentTo, keyword, receivedFrom, receivedOn, message). Dates YYYY-MM-DD; from="last" returns only what is new since the last call. FireText: /receivedmessages.
- `firetext_list_sent_messages`: List sent messages. Messages (campaigns) sent from the account: messageID, sentOn, sentTo (group), recipientCount, message. The messageID is what the delivery and click reports need. Dates YYYY-MM-DD. FireText: /sentmessages.
- `firetext_get_sent_summary`: Get sent summary. Totals for a date range: number of campaigns, recipients and credits used. FireText: /sentreport.
- `firetext_list_scheduled_messages`: List scheduled messages. Messages queued for later sending (messageID, queuedOn, scheduledFor, recipientCount, sourceAddress, sendTo, message). FireText: /scheduledmessages.
- `firetext_get_delivery_report`: Get delivery report. Per-recipient delivery status of one sent message (mobile, names, messageSent, messageUpdate, status: Delivered / Declined / Buffered / Pending with Network / Rejected / Unconfirmed). Give the FireText message id OR the custom reference used when sending. FireText: /deliveryreport.
- `firetext_get_click_report`: Get click report. Link clicks for one sent message (mobile, names, clicked, userAgent). Only for messages that used FireText's Trackable SMS feature (otherwise the vendor answers URL error). FireText: /clickreport.
- `firetext_get_contact`: Get contact. Stored details of one contact by mobile number (firstname, lastname, mobile, customField1-3). FireText: /contactinfo.
- `firetext_list_unsubscribed`: List unsubscribed contacts. Contacts that opted out (names, mobile, custom fields, addedOn, unsubscribedOn, reason). Optional date range and group API id. FireText: /unsubscribed.
- `firetext_list_keywords`: List keywords. SMS keywords on the account (keywordID, number, keyword, reference). FireText: /keywords.

### Changes data (3)

- `firetext_send_sms`: Send SMS. WRITE, SPENDS MONEY: sends a REAL SMS to real phones and uses the account's SMS credits (one credit per 160 GSM characters per recipient; long and unicode messages cost more). Cannot be undone. At most 10 recipients per call; no groups, templates, scheduling or repeats. Only call after the user confirmed the exact text, sender and numbers. FireText: /sendsms.
- `firetext_subscribe_contact`: Add or update contact. WRITE: adds a contact (by mobile number) to the FireText account, optionally into a group, or with update=true refreshes the names/custom fields of an existing contact. Does not send any SMS. A contact that opted out cannot be re-added this way (they must rejoin by SMS). FireText: /subscribe.
- `firetext_unsubscribe_contact`: Unsubscribe contact. WRITE: opts a contact out of the FireText account (all groups by default), so it no longer receives group messages. The contact can only rejoin by SMS. Does not send any SMS. FireText: /unsubscribe.

### Your UsefulAPI plan (4)

- `firetext_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `firetext_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FireText tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `firetext_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FireText (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `firetext_cancel_subscription`: Cancel the paid plan. Cancel every paid FireText subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run firetext\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FireText in Claude or ChatGPT?

Check your SMS credit and what you sent. Review sent and scheduled messages. Check delivery and link clicks of a message. Read incoming texts and keywords. Review opt-outs or opt a contact out. Add a contact or send a text. See [what you can do](https://usefulapi.io/firetext/#uses) for the details.

### Is this an official FireText product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FireText. The server calls the FireText API with your own FireText access, so it sees only the data that your account can see.

### How do I connect FireText to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FireText by UsefulAPI** and the URL `https://firetext.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **FireText API key**. Then turn on **FireText by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http firetext https://firetext.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/firetext/#connect).

### How do I connect FireText to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FireText by UsefulAPI** and the URL `https://firetext.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **FireText API key**. Then install **FireText by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FireText MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **FireText API key**. See [Before you connect](https://usefulapi.io/firetext/#setup) for where to find it.

### Do I put my FireText key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FireText API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FireText credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FireText API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FireText.

### Can the AI change my FireText data?

Yes, if you approve it. 3 of the 13 FireText tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`firetext_usage_status` is free). They do not change the limits of the FireText API, which still apply. Each subscription covers this FireText server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `firetext_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `firetext_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `firetext_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FireText tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `firetext_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FireText MCP server page](https://usefulapi.io/firetext/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
