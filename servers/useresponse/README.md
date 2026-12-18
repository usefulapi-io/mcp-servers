# UseResponse MCP server

> Read tickets, topics, comments and users, and create tickets or comments in UseResponse. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by UseResponse).

- Server URL: https://useresponse.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/useresponse/

## Connect UseResponse to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name UseResponse by UsefulAPI, URL https://useresponse.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=UseResponse%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fuseresponse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http useresponse https://useresponse.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install useresponse@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'UseResponse by UsefulAPI' https://useresponse.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add useresponse --url https://useresponse.usefulapi.io/mcp`, then `codex mcp login useresponse`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name UseResponse by UsefulAPI, URL https://useresponse.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name UseResponse by UsefulAPI, URL https://useresponse.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://useresponse.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **UseResponse subdomain** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in UseResponse → **User profile → Options → API Settings**. The REST API must be enabled under **Administration → Applications**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which help desk tickets are still open, and who is responsible for each?
- Show the latest comments on the ticket about the login bug.
- Find the users who wrote in this month, sorted by name.
- Add a private note to ticket 123 saying the fix ships on Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this UseResponse server only.

## Tools (26)

### Read only (20)

- `useresponse_get_current_user`: Get the current user. Get the user that owns the API key: name, role and team. Good first call to check the connection.
- `useresponse_search_objects`: Search tickets and topics. Search feedback topics and help desk tickets by text, status, category, author, date or type.
- `useresponse_list_tickets`: List tickets. List help desk tickets, with filters for status, responsible agent, forum, author email and completion.
- `useresponse_get_object`: Get a ticket or topic. Get one ticket or topic by id.
- `useresponse_get_object_comments`: List comments on a ticket or topic. List the comments on one ticket or topic.
- `useresponse_list_comments`: List comments. List comments across the account, filtered by date or privacy.
- `useresponse_get_object_changelog`: Get a ticket or topic history. Get the change history of one ticket or topic.
- `useresponse_list_object_custom_fields`: List ticket and topic custom fields. List the custom fields defined for tickets and topics.
- `useresponse_search_users`: Search users. Search customers and staff by name, email, phone, team or status.
- `useresponse_get_user`: Get a user. Get one user by id, with role, team, custom fields and registration date.
- `useresponse_get_user_activity`: List a user's objects. List the tickets and topics one user created.
- `useresponse_list_user_custom_fields`: List user custom fields. List the custom fields defined for users.
- `useresponse_list_categories`: List categories. List the categories for tickets or topics.
- `useresponse_list_statuses`: List statuses. List the statuses that tickets and topics can have.
- `useresponse_list_forums`: List communities. List the communities (forums) of the account.
- `useresponse_list_reports`: List reports. List the saved reports of the account.
- `useresponse_get_report_objects`: Get report rows. Get the rows of one saved report, with sorting, grouping and paging.
- `useresponse_list_chats`: List live chats. List the live chats of the account.
- `useresponse_get_chat`: Get a live chat. Get one live chat by its external id.
- `useresponse_get_chat_messages`: Get live chat messages. Get the messages of one live chat.

### Changes data (2)

- `useresponse_create_object`: Create a ticket or topic. Create a new ticket or topic (no attachments). Visible to customers once created.
- `useresponse_create_comment`: Add a comment. Add a comment to a ticket or topic. A private note is visible to staff only. Visible to customers unless is\_private is 1.

### Your UsefulAPI plan (4)

- `useresponse_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `useresponse_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the UseResponse tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `useresponse_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for UseResponse (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `useresponse_cancel_subscription`: Cancel the paid plan. Cancel every paid UseResponse subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run useresponse\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with UseResponse in Claude or ChatGPT?

Review open tickets and their comments. Trace the history of a ticket. Find a customer and their tickets. Read a saved report. Open a ticket or add a comment. See [what you can do](https://usefulapi.io/useresponse/#uses) for the details.

### Is this an official UseResponse product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by UseResponse. The server calls the UseResponse API with your own UseResponse access, so it sees only the data that your account can see.

### How do I connect UseResponse to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **UseResponse by UsefulAPI** and the URL `https://useresponse.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **UseResponse subdomain** and **API key**. Then turn on **UseResponse by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http useresponse https://useresponse.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/useresponse/#connect).

### How do I connect UseResponse to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **UseResponse by UsefulAPI** and the URL `https://useresponse.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **UseResponse subdomain** and **API key**. Then install **UseResponse by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted UseResponse MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **UseResponse subdomain** and **API key**. See [Before you connect](https://usefulapi.io/useresponse/#setup) for where to find them.

### Do I put my UseResponse key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **UseResponse subdomain** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my UseResponse credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the UseResponse API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in UseResponse.

### Can the AI change my UseResponse data?

Yes, if you approve it. 2 of the 22 UseResponse tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`useresponse_usage_status` is free). They do not change the limits of the UseResponse API, which still apply. Each subscription covers this UseResponse server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `useresponse_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `useresponse_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `useresponse_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a UseResponse tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `useresponse_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [UseResponse MCP server page](https://usefulapi.io/useresponse/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
