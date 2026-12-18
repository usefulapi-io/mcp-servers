# Mobile Text Alerts MCP server

> Read subscribers, groups, sent messages and unsubscribes; send texts in Mobile Text Alerts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mobile Text Alerts).

- Server URL: https://mobile-text-alerts.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mobile-text-alerts/

## Connect Mobile Text Alerts to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mobile Text Alerts by UsefulAPI, URL https://mobile-text-alerts.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mobile%20Text%20Alerts%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmobile-text-alerts.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mobile-text-alerts https://mobile-text-alerts.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mobile-text-alerts@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mobile Text Alerts by UsefulAPI' https://mobile-text-alerts.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mobile-text-alerts --url https://mobile-text-alerts.usefulapi.io/mcp`, then `codex mcp login mobile-text-alerts`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mobile Text Alerts by UsefulAPI, URL https://mobile-text-alerts.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mobile Text Alerts by UsefulAPI, URL https://mobile-text-alerts.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mobile-text-alerts.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mobile Text Alerts API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Mobile Text Alerts dashboard → **Settings → Developer → Developer Resources** → GENERATE A NEW KEY. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who unsubscribed from our texts this month?
- Estimate the cost of sending 'Your order shipped' to our VIP group.
- Show the delivery report for our last sent message.
- Add the new customer +14155550123 to the Spring Offer group.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mobile Text Alerts server only.

## Tools (20)

### Read only (12)

- `mobiletextalerts_list_subscribers`: List subscribers. List subscribers (contacts) on the account. Use it to find a subscriber id.
- `mobiletextalerts_get_subscriber`: Get a subscriber. Get one subscriber by id, phone number, or email.
- `mobiletextalerts_list_groups`: List groups. List subscriber groups (used for targeted sends).
- `mobiletextalerts_get_group`: Get a group. Get one group by id.
- `mobiletextalerts_list_sent_messages`: List sent messages. List messages already sent from the account.
- `mobiletextalerts_get_sent_message`: Get a sent message. Get one sent message by outboundId. Set isMMS to match how it was sent.
- `mobiletextalerts_get_delivery_report`: Get a delivery report. Get the delivery report for one sent message.
- `mobiletextalerts_get_sent_message_analytics`: Get sent message analytics. Get analytics for one sent message.
- `mobiletextalerts_list_deliveries`: List deliveries. List message deliveries on the account.
- `mobiletextalerts_list_unsubscribes`: List unsubscribes. List phone numbers that unsubscribed from this account. Check this before a campaign.
- `mobiletextalerts_get_unsubscribe`: Check an unsubscribe. Check whether one phone number is unsubscribed from this account.
- `mobiletextalerts_get_message_cost`: Estimate message cost. Estimate the cost and segment count of one message to one phone number, before sending. Sends nothing.

### Changes data (4)

- `mobiletextalerts_send_message`: Send a text message. SENDS REAL SMS MESSAGES that the account pays for. Recipients: subscriberIds, groups (group ids), or subscribers (phone numbers or emails; a new number becomes a subscriber). Set scheduledDate to schedule the send instead of sending now. Use mobiletextalerts\_get\_message\_cost first.
- `mobiletextalerts_create_subscriber`: Create or update a subscriber. Add a subscriber by phone number or email. If the number or email already exists on the account, the existing subscriber is updated. Give number or email.
- `mobiletextalerts_add_subscriber_to_group`: Add a subscriber to a group. Add an existing subscriber to a group.
- `mobiletextalerts_remove_subscriber_from_group`: Remove a subscriber from a group. Remove a subscriber from a group.

### Your UsefulAPI plan (4)

- `mobiletextalerts_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mobiletextalerts_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mobile Text Alerts tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mobiletextalerts_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mobile Text Alerts (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mobiletextalerts_cancel_subscription`: Cancel the paid plan. Cancel every paid Mobile Text Alerts subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mobiletextalerts\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mobile Text Alerts in Claude or ChatGPT?

Check unsubscribes before a campaign. Review the delivery of a sent message. Find a subscriber and the groups. Estimate a message cost before sending. Add a new number and send a text. See [what you can do](https://usefulapi.io/mobile-text-alerts/#uses) for the details.

### Is this an official Mobile Text Alerts product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mobile Text Alerts. The server calls the Mobile Text Alerts API with your own Mobile Text Alerts access, so it sees only the data that your account can see.

### How do I connect Mobile Text Alerts to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mobile Text Alerts by UsefulAPI** and the URL `https://mobile-text-alerts.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mobile Text Alerts API key**. Then turn on **Mobile Text Alerts by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mobile-text-alerts https://mobile-text-alerts.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mobile-text-alerts/#connect).

### How do I connect Mobile Text Alerts to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mobile Text Alerts by UsefulAPI** and the URL `https://mobile-text-alerts.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mobile Text Alerts API key**. Then install **Mobile Text Alerts by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mobile Text Alerts MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mobile Text Alerts API key**. See [Before you connect](https://usefulapi.io/mobile-text-alerts/#setup) for where to find it.

### Do I put my Mobile Text Alerts key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mobile Text Alerts API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mobile Text Alerts credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mobile Text Alerts API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mobile Text Alerts.

### Can the AI change my Mobile Text Alerts data?

Yes, if you approve it. 4 of the 16 Mobile Text Alerts tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mobiletextalerts_usage_status` is free). They do not change the limits of the Mobile Text Alerts API, which still apply. Each subscription covers this Mobile Text Alerts server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mobiletextalerts_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mobiletextalerts_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mobiletextalerts_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mobile Text Alerts tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mobiletextalerts_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mobile Text Alerts MCP server page](https://usefulapi.io/mobile-text-alerts/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
