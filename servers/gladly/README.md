# Gladly MCP server

> Find customers, read conversations, items and tasks; add internal notes in Gladly. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gladly).

- Server URL: https://gladly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gladly/

## Connect Gladly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gladly by UsefulAPI, URL https://gladly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gladly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgladly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gladly https://gladly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gladly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gladly by UsefulAPI' https://gladly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gladly --url https://gladly.usefulapi.io/mcp`, then `codex mcp login gladly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gladly by UsefulAPI, URL https://gladly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gladly by UsefulAPI, URL https://gladly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gladly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gladly organization**, **Agent email** and **Gladly API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Gladly → **Settings → API → Create API token**. The agent needs the API User permission. The token is used only to call the Gladly API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the customer with the email jane@example.com and show her last 5 conversations.
- Show the full timeline of conversation 9BcE2O0DQ2ynGHRmk9FeoA.
- Which tasks are still open for this customer?
- Add an internal note to this conversation: customer asked for a refund call back.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Gladly server only.

## Tools (20)

### Read only (15)

- `gladly_get_organization`: Get the organization. Get metadata about the Gladly organization: id, name, login domain, time zone, URL.
- `gladly_list_agents`: List agents. List the agents (support users) with id, name and email address.
- `gladly_get_agent`: Get an agent. Get one agent profile by id.
- `gladly_list_inboxes`: List inboxes. List the inboxes with id, name and disabled state.
- `gladly_get_inbox`: Get an inbox. Get the metadata of one inbox by id.
- `gladly_list_topics`: List topics. List the conversation topics (id, name, parentId, disabled). Use it to turn the topicIds of a conversation into names.
- `gladly_list_audiences`: List audiences. List the audiences used to target answers (id, name).
- `gladly_find_customers`: Find customers. Find customer profiles by EXACTLY ONE identifier: email, phone number (E.164, for example +16505551987) or externalCustomerId. Returns at most 50 profiles, newest update first.
- `gladly_get_customer`: Get a customer. Get one customer profile by id: name, emails, phones, address, custom attributes.
- `gladly_list_customer_conversations`: List conversations of a customer. List the conversations of one customer, oldest first (at most 100; the reply says if it was cut). Each has topics, status and assignee.
- `gladly_get_conversation`: Get a conversation. Get the metadata of one conversation: assignee, inbox, topics, custom attributes, status. A merged conversation returns the surviving one.
- `gladly_list_conversation_items`: List the timeline of a conversation. List the timeline items of a conversation (messages, emails, calls, notes), oldest first, at most 1000.
- `gladly_get_conversation_item`: Get a conversation item. Get one conversation item (message, email, note, call) by id.
- `gladly_list_customer_tasks`: List tasks of a customer. List the tasks of one customer, newest first (at most 2000), optionally only OPEN or CLOSED.
- `gladly_get_task`: Get a task. Get one task by id: body, assignee, due date, status, topics.

### Changes data (1)

- `gladly_add_conversation_note`: Add an internal note to a conversation. WRITE: add an internal note to a conversation. The note is for agents only; the customer does not see it. Each call adds a NEW note, so do not repeat a call that succeeded.

### Your UsefulAPI plan (4)

- `gladly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gladly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gladly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gladly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gladly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gladly_cancel_subscription`: Cancel the paid plan. Cancel every paid Gladly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gladly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gladly in Claude or ChatGPT?

Pull up a customer and review their conversations. Read the timeline of one conversation. Check which tasks are still open for a customer. Map topics, inboxes and agents to names. Add an internal note after a customer contact. See [what you can do](https://usefulapi.io/gladly/#uses) for the details.

### Is this an official Gladly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gladly. The server calls the Gladly API with your own Gladly access, so it sees only the data that your account can see.

### How do I connect Gladly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gladly by UsefulAPI** and the URL `https://gladly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gladly organization**, **Agent email** and **Gladly API token**. Then turn on **Gladly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gladly https://gladly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gladly/#connect).

### How do I connect Gladly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gladly by UsefulAPI** and the URL `https://gladly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gladly organization**, **Agent email** and **Gladly API token**. Then install **Gladly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gladly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gladly organization**, **Agent email** and **Gladly API token**. See [Before you connect](https://usefulapi.io/gladly/#setup) for where to find them.

### Do I put my Gladly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gladly organization**, **Agent email** and **Gladly API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gladly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gladly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gladly.

### Can the AI change my Gladly data?

Yes, if you approve it. 1 of the 16 Gladly tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gladly_usage_status` is free). They do not change the limits of the Gladly API, which still apply. Each subscription covers this Gladly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gladly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gladly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gladly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gladly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gladly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gladly MCP server page](https://usefulapi.io/gladly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
