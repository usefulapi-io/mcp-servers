# Tatango MCP server

> Read lists, subscribers, opt-outs and messages; add subscribers and send SMS in Tatango. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tatango).

- Server URL: https://tatango.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tatango/

## Connect Tatango to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tatango by UsefulAPI, URL https://tatango.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tatango%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftatango.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tatango https://tatango.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tatango@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tatango by UsefulAPI' https://tatango.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tatango --url https://tatango.usefulapi.io/mcp`, then `codex mcp login tatango`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tatango by UsefulAPI, URL https://tatango.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tatango by UsefulAPI, URL https://tatango.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tatango.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tatango login email** and **Tatango API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the Tatango app under **My Account → API → Create API Key**. The API needs an account with API access enabled, and every text message follows your account's messaging rules. Your key is stored encrypted and used only to call the Tatango API on your behalf; it is never shown to anyone.

## Example requests

- Which of our subscriber lists has the most phone numbers, and how many have unsubscribed?
- Show the messages we sent to the VIP list in the last 30 days.
- Add 2141234567 to the Spring Sale list with the first name Jane.
- Send a one-off SMS to 2141234567 that says the order has shipped.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tatango server only.

## Tools (17)

### Read only (11)

- `tatango_get_account`: Get account. Show the Tatango account that the API key belongs to (id, login email, username). Good first call to confirm the connection.
- `tatango_list_lists`: List lists. List the subscriber lists of the account (name, id, subscriber counts). Use the list id in the other tools.
- `tatango_get_list`: Get list. Show one subscriber list by id, including its keywords and opt-in settings.
- `tatango_list_subscribers`: List subscribers. List the subscribed phone numbers of one list. Opted-out numbers are in tatango\_list\_unsubscribed.
- `tatango_list_unsubscribed`: List unsubscribed numbers. List the phone numbers that unsubscribed from one list. Do not message these numbers.
- `tatango_get_subscriber`: Get subscriber. Show one subscriber of a list: phone number, name, custom fields and tags.
- `tatango_list_custom_fields`: List custom fields. List the custom subscriber fields defined for one list.
- `tatango_list_webhooks`: List webhooks. List the webhooks that send events for one list (delivery status, replies).
- `tatango_list_sent_messages`: List sent messages. List the messages already sent to one list, optionally within a UTC date range.
- `tatango_list_scheduled_messages`: List scheduled messages. List the messages scheduled but not yet sent to one list, optionally within a UTC date range.
- `tatango_get_message`: Get message. Show one sent message of a list: content, send time and delivery counts.

### Changes data (2)

- `tatango_add_subscriber`: Add subscriber. Add a phone number to one list, with optional name, email, birthdate (YYYYMMDD) and zip code. Changes the list.
- `tatango_send_transactional_message`: Send transactional message. Send ONE SMS or MMS to one phone number, for example an order or appointment notice. It sends a real text message to a real person. SMS is limited to 160 characters; MMS needs a subject.

### Your UsefulAPI plan (4)

- `tatango_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tatango_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tatango tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tatango_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tatango (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tatango_cancel_subscription`: Cancel the paid plan. Cancel every paid Tatango subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tatango\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tatango in Claude or ChatGPT?

Check who opted out before a send. Review the messages sent to a list. Check the messages waiting to go out. Look up a subscriber and the list setup. Add a new subscriber to a list. Send an order notice by SMS. See [what you can do](https://usefulapi.io/tatango/#uses) for the details.

### Is this an official Tatango product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tatango. The server calls the Tatango API with your own Tatango access, so it sees only the data that your account can see.

### How do I connect Tatango to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tatango by UsefulAPI** and the URL `https://tatango.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tatango login email** and **Tatango API key**. Then turn on **Tatango by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tatango https://tatango.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tatango/#connect).

### How do I connect Tatango to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tatango by UsefulAPI** and the URL `https://tatango.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tatango login email** and **Tatango API key**. Then install **Tatango by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tatango MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tatango login email** and **Tatango API key**. See [Before you connect](https://usefulapi.io/tatango/#setup) for where to find them.

### Do I put my Tatango key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tatango login email** and **Tatango API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tatango credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tatango API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tatango.

### Can the AI change my Tatango data?

Yes, if you approve it. 2 of the 13 Tatango tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tatango_usage_status` is free). They do not change the limits of the Tatango API, which still apply. Each subscription covers this Tatango server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tatango_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tatango_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tatango_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tatango tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tatango_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tatango MCP server page](https://usefulapi.io/tatango/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
