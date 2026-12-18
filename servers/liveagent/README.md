# LiveAgent MCP server

> Read tickets, SLA state and contacts, and create or update tickets in LiveAgent. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by LiveAgent).

- Server URL: https://liveagent.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/liveagent/

## Connect LiveAgent to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name LiveAgent by UsefulAPI, URL https://liveagent.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LiveAgent%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fliveagent.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http liveagent https://liveagent.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install liveagent@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'LiveAgent by UsefulAPI' https://liveagent.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add liveagent --url https://liveagent.usefulapi.io/mcp`, then `codex mcp login liveagent`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name LiveAgent by UsefulAPI, URL https://liveagent.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name LiveAgent by UsefulAPI, URL https://liveagent.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://liveagent.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LiveAgent account** and **API v3 key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Account name: the part before **.ladesk.com** in your help desk address. Key: **Configuration → System → API** (API v3 section). Use a v3 key, not a v1 key. Give the key only the permissions this server needs. Anyone with the key can access your LiveAgent.

## Example requests

- Which open tickets are waiting for a reply in the billing department?
- Show me the messages and history of ticket 1024, and whether its SLA is breached.
- Which agents are in the Tier 2 group, and what departments are they in?
- Create a ticket for jane@example.com about a failed payment, without emailing her.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this LiveAgent server only.

## Tools (21)

### Read only (15)

- `liveagent_get_api_privileges`: Get API key privileges. Show which permissions the connected API key has. Use it first to see which tools the key can call.
- `liveagent_list_tickets`: List tickets. List tickets with status, department, agent, subject and dates. Use filters for status, department or dates, because one query returns at most 10 000 records.
- `liveagent_get_ticket`: Get a ticket. Get one ticket with its status, department, agent, tags and custom fields.
- `liveagent_get_ticket_messages`: Get ticket messages. Get the message groups (conversation messages) of one ticket.
- `liveagent_get_ticket_history`: Get ticket history. Get the change history (status, agent and department changes) of one ticket.
- `liveagent_get_ticket_sla`: Get ticket SLA. Get the SLA (service level) state of one ticket: due times and breaches.
- `liveagent_list_contacts`: List contacts. List customer contacts (requesters) with their name, email and company.
- `liveagent_get_contact`: Get a contact. Get one customer contact with its details and custom fields.
- `liveagent_list_agents`: List agents. List support agents (staff users) with their names, roles and status.
- `liveagent_get_agent`: Get an agent. Get one agent with their departments, groups and settings.
- `liveagent_list_departments`: List departments. List departments (queues that tickets are routed to).
- `liveagent_list_groups`: List agent groups. List agent groups (teams of agents used for routing and permissions).
- `liveagent_list_companies`: List companies. List customer companies (organizations that contacts belong to).
- `liveagent_list_tags`: List tags. List ticket tags that agents use to label and filter tickets.
- `liveagent_list_predefined_answers`: List predefined answers. List predefined answers (saved reply templates) that agents insert into tickets.

### Changes data (2)

- `liveagent_create_ticket`: Create a ticket. Create a ticket for a customer. By default it sends no email to the customer (doNotSendMail is Y); set it to N only when the user asks to notify the customer.
- `liveagent_update_ticket`: Update a ticket. Change a ticket's status, department, agent, subject or tags. Only the fields you pass change.

### Your UsefulAPI plan (4)

- `liveagent_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `liveagent_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the LiveAgent tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `liveagent_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for LiveAgent (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `liveagent_cancel_subscription`: Cancel the paid plan. Cancel every paid LiveAgent subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run liveagent\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with LiveAgent in Claude or ChatGPT?

Find tickets waiting for a reply. Check whether a ticket breaks its SLA. Look up a customer contact. See the queues and teams of the help desk. Open a ticket for a customer. See [what you can do](https://usefulapi.io/liveagent/#uses) for the details.

### Is this an official LiveAgent product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by LiveAgent. The server calls the LiveAgent API with your own LiveAgent access, so it sees only the data that your account can see.

### How do I connect LiveAgent to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **LiveAgent by UsefulAPI** and the URL `https://liveagent.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **LiveAgent account** and **API v3 key**. Then turn on **LiveAgent by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http liveagent https://liveagent.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/liveagent/#connect).

### How do I connect LiveAgent to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **LiveAgent by UsefulAPI** and the URL `https://liveagent.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **LiveAgent account** and **API v3 key**. Then install **LiveAgent by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted LiveAgent MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **LiveAgent account** and **API v3 key**. See [Before you connect](https://usefulapi.io/liveagent/#setup) for where to find them.

### Do I put my LiveAgent key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LiveAgent account** and **API v3 key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my LiveAgent credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the LiveAgent API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in LiveAgent.

### Can the AI change my LiveAgent data?

Yes, if you approve it. 2 of the 17 LiveAgent tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`liveagent_usage_status` is free). They do not change the limits of the LiveAgent API, which still apply. Each subscription covers this LiveAgent server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `liveagent_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `liveagent_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `liveagent_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a LiveAgent tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `liveagent_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [LiveAgent MCP server page](https://usefulapi.io/liveagent/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
