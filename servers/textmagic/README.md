# Textmagic MCP server

> Check credits and prices, read messages and contacts, and send SMS in Textmagic. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Textmagic).

- Server URL: https://textmagic.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/textmagic/

## Connect Textmagic to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Textmagic by UsefulAPI, URL https://textmagic.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Textmagic%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftextmagic.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http textmagic https://textmagic.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install textmagic@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Textmagic by UsefulAPI' https://textmagic.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add textmagic --url https://textmagic.usefulapi.io/mcp`, then `codex mcp login textmagic`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Textmagic by UsefulAPI, URL https://textmagic.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Textmagic by UsefulAPI, URL https://textmagic.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://textmagic.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Textmagic username** and **Textmagic API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API key in Textmagic under **Settings → API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What is my Textmagic credit balance, and which sender IDs can I use?
- How much would it cost to send 'Your appointment is tomorrow at 10:00' to everyone on my Clients list?
- Show me the messages that were undelivered today.
- Find the contact for +447700900123 and tell me which lists they are on.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Textmagic server only.

## Tools (20)

### Read only (15)

- `textmagic_get_account`: Get account. Get the Textmagic account behind the API key: username, name, currency, timezone, and credit balance. Good first call to check that the credentials work.
- `textmagic_check_message_price`: Check message price. Estimate the cost and SMS part count of a message for the given recipients, before sending it. Sends nothing and spends no credit.
- `textmagic_list_messages`: List sent messages. List outbound messages, newest first, with status, recipient, text, price, and send time.
- `textmagic_search_messages`: Search sent messages. Find outbound messages by text, status, session, or id. Use it to find failed or undelivered messages.
- `textmagic_get_message`: Get a sent message. Get one outbound message by id: status, reject reason, delivery time, parts, and price.
- `textmagic_list_sessions`: List message sessions. List message sessions. A session groups the messages of one send or campaign.
- `textmagic_list_contacts`: List contacts. List contacts in the account, with phone, name, lists, and tags.
- `textmagic_search_contacts`: Search contacts. Find contacts by name, phone, or email text, optionally inside one list.
- `textmagic_get_contact`: Get a contact. Get one contact by id, with phone, name, lists, tags, and custom fields.
- `textmagic_get_contact_by_phone`: Get a contact by phone. Get the contact that has this phone number.
- `textmagic_list_lists`: List contact lists. List the contact lists in the account, with member counts.
- `textmagic_get_list`: Get a contact list. Get one contact list by id, with its name, description, and member count.
- `textmagic_list_contacts_in_list`: List contacts in a list. List the contacts that belong to one contact list.
- `textmagic_list_unsubscribers`: List unsubscribed contacts. List contacts who unsubscribed or replied STOP. Messages to them are blocked.
- `textmagic_list_sender_ids`: List sender IDs. List the approved sender IDs (phone numbers or names) that the account can send from.

### Changes data (1)

- `textmagic_send_sms`: Send an SMS. Send one SMS to one or more phone numbers, now or at a set time. This spends account credits and reaches real people. Check the cost first with textmagic\_check\_message\_price.

### Your UsefulAPI plan (4)

- `textmagic_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `textmagic_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Textmagic tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `textmagic_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Textmagic (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `textmagic_cancel_subscription`: Cancel the paid plan. Cancel every paid Textmagic subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run textmagic\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Textmagic in Claude or ChatGPT?

Check credits and sender IDs before a send. Estimate the cost of a message. Find failed or undelivered messages. Send an SMS to one or more numbers. Check who has opted out. See [what you can do](https://usefulapi.io/textmagic/#uses) for the details.

### Is this an official Textmagic product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Textmagic. The server calls the Textmagic API with your own Textmagic access, so it sees only the data that your account can see.

### How do I connect Textmagic to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Textmagic by UsefulAPI** and the URL `https://textmagic.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Textmagic username** and **Textmagic API key**. Then turn on **Textmagic by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http textmagic https://textmagic.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/textmagic/#connect).

### How do I connect Textmagic to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Textmagic by UsefulAPI** and the URL `https://textmagic.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Textmagic username** and **Textmagic API key**. Then install **Textmagic by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Textmagic MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Textmagic username** and **Textmagic API key**. See [Before you connect](https://usefulapi.io/textmagic/#setup) for where to find them.

### Do I put my Textmagic key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Textmagic username** and **Textmagic API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Textmagic credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Textmagic API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Textmagic.

### Can the AI change my Textmagic data?

Yes, if you approve it. 1 of the 16 Textmagic tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`textmagic_usage_status` is free). They do not change the limits of the Textmagic API, which still apply. Each subscription covers this Textmagic server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `textmagic_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `textmagic_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `textmagic_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Textmagic tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `textmagic_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Textmagic MCP server page](https://usefulapi.io/textmagic/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
