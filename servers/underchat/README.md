# UnderChat MCP server

> List WhatsApp chats, contacts and sectors; send, transfer and label chats in UnderChat. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by UnderChat).

- Server URL: https://underchat.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/underchat/

## Connect UnderChat to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name UnderChat by UsefulAPI, URL https://underchat.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=UnderChat%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Funderchat.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http underchat https://underchat.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install underchat@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'UnderChat by UsefulAPI' https://underchat.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add underchat --url https://underchat.usefulapi.io/mcp`, then `codex mcp login underchat`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name UnderChat by UsefulAPI, URL https://underchat.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name UnderChat by UsefulAPI, URL https://underchat.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://underchat.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **UnderChat API token** and **Active user id (UUID)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in UnderChat → **Integração → API pública → Gerar token**. The user id is the UUID of an active user in your account; permissions, sectors and channels are checked for that user on every call. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which chats are waiting in the queue, and how long have they been there?
- Show me the last messages in the chat with the contact Maria Silva.
- Move this chat to the sales sector and leave a note for the new attendant.
- Create a contact for +49 170 1234567 and add the label Hot lead.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this UnderChat server only.

## Tools (25)

### Read only (15)

- `underchat_list_chats`: List chats. List conversations in one state (my\_chats = the executor's own chats; or queue, in\_chat, closed, and so on), with optional filters.
- `underchat_search_chats`: Search chats. Search conversations by contact name or phone.
- `underchat_get_chat_messages`: Get chat messages. Read the message history of one chat, newest first, with paging.
- `underchat_search_chat_messages`: Search messages in a chat. Search the messages of one chat for a text.
- `underchat_get_chat_details`: Get chat details. Get one chat with its state, assigned channel, user, sector and labels.
- `underchat_get_unread_summary`: Get unread summary. Count the unread messages for the executor.
- `underchat_list_channels`: List channels. List the account's channels (for example WhatsApp numbers) with their status. Use the ids as channel or worker ids in other tools.
- `underchat_list_workers`: List workers. List the workers (channels) that can receive or transfer a chat, for filters and transfers.
- `underchat_list_contacts`: List contacts. List the account's chat contacts with paging and filters.
- `underchat_get_contact`: Get a contact. Get one chat contact by id.
- `underchat_find_contact_by_phone`: Find a contact by phone. Find the chat contact that has a phone number.
- `underchat_list_label_templates`: List label templates. List the label templates (etiquetas) of the account.
- `underchat_list_sectors`: List sectors. List the sectors (setores) of the account.
- `underchat_list_users`: List users. List the users (attendants) of the account with paging and filters.
- `underchat_get_user`: Get a user. Get one user of the account by id, with the status and access group.

### Changes data (6)

- `underchat_send_text_message`: Send a text message. Send a WhatsApp text message into an existing chat, as the executor. The customer receives it. POST /chat/{chat\_id} with type=text.
- `underchat_update_chat_status`: Change a chat status. Move a chat to another state, for example closed, queue or in\_chat. Closing ends the attendance for the customer.
- `underchat_transfer_chat`: Transfer a chat. Transfer a chat to another worker (channel), user or sector. Set at least one of worker\_id, user\_id or sector\_id.
- `underchat_set_chat_labels`: Set chat labels. Send a list of label template ids to a chat. The API decides whether the list replaces or adds to the current labels; check the chat after the call.
- `underchat_create_contact`: Create a contact. Create a chat contact with a name and a phone number.
- `underchat_update_contact`: Update a contact. Change the fields you send for one chat contact. Fields you omit stay as they are.

### Your UsefulAPI plan (4)

- `underchat_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `underchat_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the UnderChat tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `underchat_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for UnderChat (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `underchat_cancel_subscription`: Cancel the paid plan. Cancel every paid UnderChat subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run underchat\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with UnderChat in Claude or ChatGPT?

See which chats wait in the queue. Read the history of a customer chat. Answer a customer on WhatsApp. Hand a chat to a sector and label it. Create a contact for a new lead. See [what you can do](https://usefulapi.io/underchat/#uses) for the details.

### Is this an official UnderChat product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by UnderChat. The server calls the UnderChat API with your own UnderChat access, so it sees only the data that your account can see.

### How do I connect UnderChat to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **UnderChat by UsefulAPI** and the URL `https://underchat.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **UnderChat API token** and **Active user id (UUID)**. Then turn on **UnderChat by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http underchat https://underchat.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/underchat/#connect).

### How do I connect UnderChat to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **UnderChat by UsefulAPI** and the URL `https://underchat.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **UnderChat API token** and **Active user id (UUID)**. Then install **UnderChat by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted UnderChat MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **UnderChat API token** and **Active user id (UUID)**. See [Before you connect](https://usefulapi.io/underchat/#setup) for where to find them.

### Do I put my UnderChat key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **UnderChat API token** and **Active user id (UUID)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my UnderChat credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the UnderChat API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in UnderChat.

### Can the AI change my UnderChat data?

Yes, if you approve it. 6 of the 21 UnderChat tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`underchat_usage_status` is free). They do not change the limits of the UnderChat API, which still apply. Each subscription covers this UnderChat server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `underchat_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `underchat_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `underchat_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a UnderChat tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `underchat_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [UnderChat MCP server page](https://usefulapi.io/underchat/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
