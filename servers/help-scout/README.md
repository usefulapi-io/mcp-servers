# Help Scout MCP server

> Read conversations, threads and customers; add notes and change status in Help Scout. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Help Scout).

- Server URL: https://help-scout.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/help-scout/

## Connect Help Scout to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Help Scout by UsefulAPI, URL https://help-scout.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Help%20Scout%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhelp-scout.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http help-scout https://help-scout.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install help-scout@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Help Scout by UsefulAPI' https://help-scout.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add help-scout --url https://help-scout.usefulapi.io/mcp`, then `codex mcp login help-scout`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Help Scout by UsefulAPI, URL https://help-scout.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Help Scout by UsefulAPI, URL https://help-scout.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://help-scout.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application ID** and **Application Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Help Scout, open **Your Profile → My apps**, click **Create My App**, and copy both values. The app's user must be an active, invited user.

## Example requests

- Which conversations are waiting for a reply in our support inbox?
- Show me the open conversations tagged VIP and who they are assigned to.
- What did this customer write in their last three conversations?
- Add an internal note to conversation 1234 that the refund is approved.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Help Scout server only.

## Tools (21)

### Read only (15)

- `helpscout_list_inboxes`: List inboxes. List the inboxes (mailboxes) of the account. Start here to get inbox ids.
- `helpscout_get_inbox`: Get an inbox. Get one inbox by id, with its name and email address.
- `helpscout_list_inbox_folders`: List inbox folders. List the folders of one inbox (for example Inbox, Sent, Spam).
- `helpscout_list_saved_replies`: List saved replies. List the saved reply templates of one inbox.
- `helpscout_list_conversations`: List conversations. List conversations, newest first. Filter by inbox, folder, status, tag, assignee or last change time. Use helpscout\_search\_conversations for complex filters.
- `helpscout_search_conversations`: Search conversations. Search conversations with Help Scout query syntax, for example status:active AND tag:"VIP". Counts 2x toward the rate limit.
- `helpscout_get_conversation`: Get a conversation. Get one conversation: subject, status, assignee, inbox, customer and timestamps. Set embed\_threads to include its threads.
- `helpscout_list_threads`: List conversation threads. List the threads (messages, replies, notes, and events) of one conversation, oldest first.
- `helpscout_list_customers`: List customers. List customers (contacts), newest first, with exact-match filters. Use the cursor from the reply to get the next page.
- `helpscout_search_customers`: Search customers. Search customers with Help Scout query syntax, for example email:"john@example.com" OR email:"jane@example.com". Counts 2x toward the rate limit.
- `helpscout_get_customer`: Get a customer. Get one customer with name, organization, emails, phones and timestamps.
- `helpscout_list_users`: List users. List the users (team members) of the account. Use their ids for assignments.
- `helpscout_get_current_user`: Get the connected user. Get the user that owns the connected Help Scout app.
- `helpscout_list_teams`: List teams. List the teams of the account. A team id can be used as an assignee.
- `helpscout_list_tags`: List tags. List the tags of the account. Use a tag name to filter conversations.

### Changes data (2)

- `helpscout_add_note`: Add an internal note. Add an internal note to a conversation. Only the team sees a note; no email goes to the customer.
- `helpscout_update_conversation`: Change a conversation. Change one field of a conversation: its status, its assignee (user or team id), or remove the assignee. Send exactly one change per call.

### Your UsefulAPI plan (4)

- `helpscout_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `helpscout_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Help Scout tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `helpscout_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Help Scout (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `helpscout_cancel_subscription`: Cancel the paid plan. Cancel every paid Help Scout subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run helpscout\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Help Scout in Claude or ChatGPT?

Find open conversations in an inbox. Read a customer and the threads of a known conversation. Add an internal note for the team. Change the status or assignee of a conversation. See [what you can do](https://usefulapi.io/help-scout/#uses) for the details.

### Is this an official Help Scout product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Help Scout. The server calls the Help Scout API with your own Help Scout access, so it sees only the data that your account can see.

### How do I connect Help Scout to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Help Scout by UsefulAPI** and the URL `https://help-scout.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Application ID** and **Application Secret**. Then turn on **Help Scout by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http help-scout https://help-scout.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/help-scout/#connect).

### How do I connect Help Scout to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Help Scout by UsefulAPI** and the URL `https://help-scout.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Application ID** and **Application Secret**. Then install **Help Scout by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Help Scout MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Application ID** and **Application Secret**. See [Before you connect](https://usefulapi.io/help-scout/#setup) for where to find them.

### Do I put my Help Scout key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application ID** and **Application Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Help Scout credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Help Scout API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Help Scout.

### Can the AI change my Help Scout data?

Yes, if you approve it. 2 of the 17 Help Scout tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`helpscout_usage_status` is free). They do not change the limits of the Help Scout API, which still apply. Each subscription covers this Help Scout server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `helpscout_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `helpscout_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `helpscout_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Help Scout tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `helpscout_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Help Scout MCP server page](https://usefulapi.io/help-scout/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
