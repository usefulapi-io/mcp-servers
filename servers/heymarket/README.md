# Heymarket MCP server

> Read inboxes, contacts, conversations, messages and lists; send SMS or MMS in Heymarket. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Heymarket).

- Server URL: https://heymarket.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/heymarket/

## Connect Heymarket to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Heymarket by UsefulAPI, URL https://heymarket.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Heymarket%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fheymarket.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http heymarket https://heymarket.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install heymarket@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Heymarket by UsefulAPI' https://heymarket.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add heymarket --url https://heymarket.usefulapi.io/mcp`, then `codex mcp login heymarket`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Heymarket by UsefulAPI, URL https://heymarket.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Heymarket by UsefulAPI, URL https://heymarket.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://heymarket.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Secret ID** and **API Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the secret in Heymarket under **Settings → Integrations → API → Generate Secret**. Copy the **Secret ID** and the **Secret Key**: the key is shown only once. Your secret signs short-lived tokens for each call. It is used only to call the API on your behalf and is never shown to anyone. Messages you send through the AI are sent as real SMS or MMS from your team's inbox.

## Example requests

- Which conversations in our inboxes are unread?
- Find the contact with the phone number 14155551234 and show their recent messages.
- List the lists and tags our team uses for broadcasts.
- Send a text from our support inbox to this customer that their order has shipped.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Heymarket server only.

## Tools (18)

### Read only (13)

- `heymarket_get_team`: Get team. Show the Heymarket team that the API Secret belongs to, with its members. Use it first to check the connection.
- `heymarket_list_inboxes`: List inboxes. List the team's inboxes (the phone numbers messages send from) and their members. Use the inbox id and a member id in send calls.
- `heymarket_find_team_members`: Find team members. Find team members by phone number or email address, with their memberships.
- `heymarket_search_contacts`: Search contacts. Find contacts by a channel value such as a phone number or email address.
- `heymarket_list_contacts`: List contacts. Page through the team's contacts, most recently updated first. Pass `date` to list only contacts updated since that time.
- `heymarket_get_contact`: Get contact. Get one contact by its UUID, with its channels, tags and custom fields.
- `heymarket_list_conversations`: List conversations. Page through conversations. Filter by inbox, open or closed state, unread, or unanswered.
- `heymarket_get_conversation`: Get conversation. Get one conversation by its integer id.
- `heymarket_get_message_history`: Get message history. Get the message history of one phone number in one inbox, from an optional timestamp.
- `heymarket_list_messages`: List messages. Page through the team's messages, newest first. For the next page, pass `created_at` of the last message received. History covers the last 12 months.
- `heymarket_list_lists`: List contact lists. Page through the team's contact lists, most recently updated first.
- `heymarket_list_tags`: List tags. Page through the team's contact tags.
- `heymarket_list_templates`: List message templates. Page through the team's saved message templates.

### Changes data (1)

- `heymarket_send_message`: Send SMS or MMS. Send one SMS or MMS now from an inbox to one phone number or one existing chat. A sent message cannot be recalled. Send only to people who consented to messages.

### Your UsefulAPI plan (4)

- `heymarket_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `heymarket_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Heymarket tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `heymarket_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Heymarket (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `heymarket_cancel_subscription`: Cancel the paid plan. Cancel every paid Heymarket subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run heymarket\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Heymarket in Claude or ChatGPT?

Check unread conversations in the team inboxes. Find a contact and read the message history. Review the latest messages across the team. Browse contact lists, tags and saved templates. Send one text from an inbox to a customer. See [what you can do](https://usefulapi.io/heymarket/#uses) for the details.

### Is this an official Heymarket product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Heymarket. The server calls the Heymarket API with your own Heymarket access, so it sees only the data that your account can see.

### How do I connect Heymarket to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Heymarket by UsefulAPI** and the URL `https://heymarket.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API Secret ID** and **API Secret Key**. Then turn on **Heymarket by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http heymarket https://heymarket.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/heymarket/#connect).

### How do I connect Heymarket to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Heymarket by UsefulAPI** and the URL `https://heymarket.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API Secret ID** and **API Secret Key**. Then install **Heymarket by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Heymarket MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API Secret ID** and **API Secret Key**. See [Before you connect](https://usefulapi.io/heymarket/#setup) for where to find them.

### Do I put my Heymarket key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Secret ID** and **API Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Heymarket credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Heymarket API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Heymarket.

### Can the AI change my Heymarket data?

Yes, if you approve it. 1 of the 14 Heymarket tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`heymarket_usage_status` is free). They do not change the limits of the Heymarket API, which still apply. Each subscription covers this Heymarket server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `heymarket_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `heymarket_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `heymarket_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Heymarket tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `heymarket_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Heymarket MCP server page](https://usefulapi.io/heymarket/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
