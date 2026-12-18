# Atendize MCP server

> Read conversations, contacts and deals; create contacts and deals, add tags in Atendize. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Atendize).

- Server URL: https://atendize.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/atendize/

## Connect Atendize to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Atendize by UsefulAPI, URL https://atendize.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Atendize%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fatendize.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http atendize https://atendize.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install atendize@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Atendize by UsefulAPI' https://atendize.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add atendize --url https://atendize.usefulapi.io/mcp`, then `codex mcp login atendize`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Atendize by UsefulAPI, URL https://atendize.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Atendize by UsefulAPI, URL https://atendize.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://atendize.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Atendize panel address** and **Atendize API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The panel address is the https address where you open your Atendize panel. Create the key in your Atendize panel → **Integrações** → gerar chave (generate key). The key is shown only once. It is used only to call the Atendize API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which conversations are still open and waiting for a reply?
- Find the contact Maria Souza and show her tags and her last conversation.
- Show the appointments for this week, in time order.
- Move deal 812 to the 'Proposal sent' stage.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Atendize server only.

## Tools (25)

### Read only (13)

- `atendize_list_contacts`: List contacts. List or search contacts by name or phone.
- `atendize_get_contact`: Get a contact. Get one contact by id, with its tags, birthday and notes.
- `atendize_list_conversations`: List conversations. List conversations, optionally only open, waiting or closed ones. Shows the contact, the attendant and the last update.
- `atendize_get_conversation`: Get a conversation. Get one conversation: contact, attendant, department, line and tags. Set messages to also return the latest messages (internal team notes are left out).
- `atendize_list_appointments`: List appointments. List appointments that are scheduled, confirmed or done, in time order. Cancelled ones are left out. Without from, the list starts yesterday.
- `atendize_list_sent_messages`: List sent messages. List messages the account sent, with delivery state (wa\_status 3 = delivered, 4 or more = read; failed 1 = not sent). If total is larger than the list, use a shorter days window or a line\_id to get the rest.
- `atendize_list_users`: List team members. List the team members who can receive a conversation. With line\_id, members of that line's department come first.
- `atendize_list_lines`: List WhatsApp lines. List the active WhatsApp lines of the account, with whether each is connected and can send.
- `atendize_list_templates`: List message templates. List the approved WhatsApp message templates of one line, with the text the customer sees and the number of variables.
- `atendize_list_tags`: List tags. List all tags of the account.
- `atendize_list_funnels`: List funnels and stages. List the sales funnels and their stages in board order. Stages marked is\_won or is\_lost show the win and loss stages.
- `atendize_list_deals`: List deals. List deals (cards) in the sales funnel. Filter by stage, board, conversation or contact. Status is open by default.
- `atendize_get_deal`: Get a deal. Get one deal (card) by id, in the same shape as the list.

### Changes data (8)

- `atendize_create_contact`: Create or update a contact. Create a contact from a phone number. If the phone already exists, nothing is duplicated: the name and email are updated when given.
- `atendize_update_contact`: Update a contact. Change a contact's name, email, birthday or notes. Only the given fields change. The email cannot be cleared with this tool.
- `atendize_add_contact_tag`: Add a tag to a contact. Add a tag to a contact. Adding a tag that is already there changes nothing.
- `atendize_add_conversation_tag`: Add a tag to a conversation. Add a tag to a conversation. The tag runs its flow and can move the conversation's deal, as when a person adds it in the panel.
- `atendize_assign_conversation`: Assign a conversation. Give a conversation to a team member. The customer is not told. Get the member ids from atendize\_list\_users.
- `atendize_create_appointment`: Create an appointment. Create an appointment for a contact. Give contact\_id or contact\_phone (a new phone creates the contact). The appointment has no tags, so reports by tag will not count it.
- `atendize_create_deal`: Create a deal. Create a deal (card) in the sales funnel for a conversation, a contact or a phone. With stage\_id, the deal starts in that stage and runs the stage automations (which can send a message).
- `atendize_update_deal`: Move or update a deal. Move a deal to another stage and/or change its value. A stage change runs the same automations as dragging the card in the panel (a message, a tag, a close, an SLA pause).

### Your UsefulAPI plan (4)

- `atendize_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `atendize_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Atendize tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `atendize_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Atendize (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `atendize_cancel_subscription`: Cancel the paid plan. Cancel every paid Atendize subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run atendize\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Atendize in Claude or ChatGPT?

Catch up on conversations that wait for a reply. Find a contact before you reply. Check delivery of messages the account sent. Review the sales pipeline by stage. Add a new lead as a contact and a deal. Assign a conversation to a team member. See [what you can do](https://usefulapi.io/atendize/#uses) for the details.

### Is this an official Atendize product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Atendize. The server calls the Atendize API with your own Atendize access, so it sees only the data that your account can see.

### How do I connect Atendize to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Atendize by UsefulAPI** and the URL `https://atendize.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Atendize panel address** and **Atendize API key**. Then turn on **Atendize by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http atendize https://atendize.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/atendize/#connect).

### How do I connect Atendize to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Atendize by UsefulAPI** and the URL `https://atendize.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Atendize panel address** and **Atendize API key**. Then install **Atendize by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Atendize MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Atendize panel address** and **Atendize API key**. See [Before you connect](https://usefulapi.io/atendize/#setup) for where to find them.

### Do I put my Atendize key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Atendize panel address** and **Atendize API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Atendize credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Atendize API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Atendize.

### Can the AI change my Atendize data?

Yes, if you approve it. 8 of the 21 Atendize tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`atendize_usage_status` is free). They do not change the limits of the Atendize API, which still apply. Each subscription covers this Atendize server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `atendize_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `atendize_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `atendize_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Atendize tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `atendize_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Atendize MCP server page](https://usefulapi.io/atendize/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
