# Userlike MCP server

> Read conversations, contacts and operators, and add notes or set operators away in Userlike. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Userlike).

- Server URL: https://userlike.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/userlike/

## Connect Userlike to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Userlike by UsefulAPI, URL https://userlike.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Userlike%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fuserlike.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http userlike https://userlike.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install userlike@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Userlike by UsefulAPI' https://userlike.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add userlike --url https://userlike.usefulapi.io/mcp`, then `codex mcp login userlike`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Userlike by UsefulAPI, URL https://userlike.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Userlike by UsefulAPI, URL https://userlike.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://userlike.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Userlike API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Userlike → **Dashboard → API**. An organization token reaches one organization; a customer token reaches all of them. The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which conversations are still open for my team today?
- Show me the notes and recent conversations for this contact.
- Add an internal note to the conversation about the refund request.
- Set operator 154 to away, then show the operator's slot use.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Userlike server only.

## Tools (17)

### Read only (10)

- `userlike_list_conversations`: List conversations. List conversations with contacts (newest first by default). Filter by operator, status, search text or update time.
- `userlike_get_conversation`: Get conversation. Get one conversation by id.
- `userlike_list_conversation_messages`: List conversation messages. List the messages of one conversation, using cursor pagination (pass the cursor from the previous page).
- `userlike_list_contacts`: List contacts. List contacts (contact identities) of the organization, with optional text search and ordering (for example email or -email).
- `userlike_get_contact`: Get contact. Get one contact by id.
- `userlike_list_notes`: List notes. List internal notes, optionally only those of one conversation or one contact.
- `userlike_get_note`: Get note. Get one note by id.
- `userlike_list_operators`: List operators. List the operators (agents) of the organization.
- `userlike_get_operator`: Get operator. Get one operator by id.
- `userlike_get_operator_slots`: Get operator slots. Get one operator's chat slot use (free, used, total, availability). Use it to check capacity before routing work.

### Changes data (3)

- `userlike_update_contact`: Update contact. Update fields of one contact. Only the fields you pass change; the rest stay as they are. The contact's data is overwritten, so check the id first.
- `userlike_create_note`: Create note. Add an internal note to one conversation or one contact. Pass exactly one of conversation\_id or contact\_identity\_id. The note is visible to operators, not to the contact.
- `userlike_set_operator_away`: Set operator away status. Set one operator to away (true) or back online (false). An away operator receives no new chats.

### Your UsefulAPI plan (4)

- `userlike_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `userlike_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Userlike tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `userlike_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Userlike (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `userlike_cancel_subscription`: Cancel the paid plan. Cancel every paid Userlike subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run userlike\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Userlike in Claude or ChatGPT?

Check open conversations for the team. Review a contact before a reply. Check operator capacity before routing chats. Add an internal note to a chat or contact. Set an operator away or back online. See [what you can do](https://usefulapi.io/userlike/#uses) for the details.

### Is this an official Userlike product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Userlike. The server calls the Userlike API with your own Userlike access, so it sees only the data that your account can see.

### How do I connect Userlike to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Userlike by UsefulAPI** and the URL `https://userlike.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Userlike API token**. Then turn on **Userlike by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http userlike https://userlike.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/userlike/#connect).

### How do I connect Userlike to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Userlike by UsefulAPI** and the URL `https://userlike.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Userlike API token**. Then install **Userlike by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Userlike MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Userlike API token**. See [Before you connect](https://usefulapi.io/userlike/#setup) for where to find it.

### Do I put my Userlike key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Userlike API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Userlike credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Userlike API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Userlike.

### Can the AI change my Userlike data?

Yes, if you approve it. 3 of the 13 Userlike tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`userlike_usage_status` is free). They do not change the limits of the Userlike API, which still apply. Each subscription covers this Userlike server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `userlike_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `userlike_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `userlike_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Userlike tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `userlike_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Userlike MCP server page](https://usefulapi.io/userlike/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
