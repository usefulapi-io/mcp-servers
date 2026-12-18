# Gallabox MCP server

> Read contacts, templates and message status; send WhatsApp messages in Gallabox. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gallabox).

- Server URL: https://gallabox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gallabox/

## Connect Gallabox to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gallabox by UsefulAPI, URL https://gallabox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gallabox%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgallabox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gallabox https://gallabox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gallabox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gallabox by UsefulAPI' https://gallabox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gallabox --url https://gallabox.usefulapi.io/mcp`, then `codex mcp login gallabox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gallabox by UsefulAPI, URL https://gallabox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gallabox by UsefulAPI, URL https://gallabox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gallabox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gallabox API key**, **Gallabox API secret** and **Gallabox account ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Gallabox → **Settings → Developer → API Keys** (two-factor verification is required). The secret is shown once, so copy it then. The account ID is the 24-character id of your account, used in every account route of the API. Pick a key with **Read only** or **Restricted** scope if you only need reads.

## Example requests

- Find the contact with phone 917825877730 and show their tags.
- Send our approved shipping-update template to Priya with her order number.
- Which WhatsApp channel can our sales team send from, and who is available?
- Check whether the message I sent to Arjun has been read yet.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Gallabox server only.

## Tools (16)

### Read only (8)

- `gallabox_list_users`: List users and channels. List the people on the account with availability and team ids, and the WhatsApp channelIds each one can use. Use it to find a channelId before sending.
- `gallabox_list_webhooks`: List webhooks. List the webhooks of the configured account: event names, target URL, enabled state and failure count. API: GET /webhooks (filtered to the account).
- `gallabox_search_contacts`: Search contacts. Search contacts by name, phone or email text. Returns matching contacts with their phones, emails and tags.
- `gallabox_get_contact_by_phone`: Get contact by phone. Find the contact that has this phone number, with its tags and opt-in state.
- `gallabox_get_contact`: Get a contact. Get one contact by id: name, phones, emails, tags and opt-in state.
- `gallabox_get_message_status`: Get message status. Check the delivery status of a sent message. Use the message id returned when the message was sent.
- `gallabox_list_whatsapp_templates`: List WhatsApp templates. List the WhatsApp message templates on the account with their approval status, language and category.
- `gallabox_get_whatsapp_template`: Get a WhatsApp template. Get one WhatsApp template in full, including its components and variables. Read it before sending a template message.

### Changes data (4)

- `gallabox_add_contact`: Add a contact. Create a contact with a name, phone numbers, emails and tags. Creates a new record on each call.
- `gallabox_send_text_message`: Send a WhatsApp text message. Send a plain text WhatsApp message to a phone number from a channel. Free text works only inside the customer's 24-hour session window; otherwise send a template. Sends to a real person: check the text first. API: POST /messages/whatsapp (type text).
- `gallabox_send_template_message`: Send a WhatsApp template message. Send an approved WhatsApp template to a phone number. Works outside the 24-hour window. Read the variable names with gallabox\_get\_whatsapp\_template first. Sends to a real person: check the values first. API: POST /messages/whatsapp (type template).
- `gallabox_resolve_conversation`: Resolve a conversation. Mark a conversation as resolved (closed) in the inbox.

### Your UsefulAPI plan (4)

- `gallabox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gallabox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gallabox tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gallabox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gallabox (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gallabox_cancel_subscription`: Cancel the paid plan. Cancel every paid Gallabox subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gallabox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gallabox in Claude or ChatGPT?

Find a contact and read their tags. Choose a channel and a template. Send an approved template message. Check the delivery status of a sent message. Add a contact and close a conversation. See [what you can do](https://usefulapi.io/gallabox/#uses) for the details.

### Is this an official Gallabox product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gallabox. The server calls the Gallabox API with your own Gallabox access, so it sees only the data that your account can see.

### How do I connect Gallabox to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gallabox by UsefulAPI** and the URL `https://gallabox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gallabox API key**, **Gallabox API secret** and **Gallabox account ID**. Then turn on **Gallabox by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gallabox https://gallabox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gallabox/#connect).

### How do I connect Gallabox to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gallabox by UsefulAPI** and the URL `https://gallabox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gallabox API key**, **Gallabox API secret** and **Gallabox account ID**. Then install **Gallabox by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gallabox MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gallabox API key**, **Gallabox API secret** and **Gallabox account ID**. See [Before you connect](https://usefulapi.io/gallabox/#setup) for where to find them.

### Do I put my Gallabox key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gallabox API key**, **Gallabox API secret** and **Gallabox account ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gallabox credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gallabox API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gallabox.

### Can the AI change my Gallabox data?

Yes, if you approve it. 4 of the 12 Gallabox tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gallabox_usage_status` is free). They do not change the limits of the Gallabox API, which still apply. Each subscription covers this Gallabox server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gallabox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gallabox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gallabox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gallabox tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gallabox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gallabox MCP server page](https://usefulapi.io/gallabox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
