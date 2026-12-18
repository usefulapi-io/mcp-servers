# Zendesk MCP server

> Read tickets, users, orgs, macros and satisfaction ratings; create, update and comment on tickets. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zendesk).

- Server URL: https://zendesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zendesk/

## Connect Zendesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zendesk by UsefulAPI, URL https://zendesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zendesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzendesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zendesk https://zendesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zendesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zendesk by UsefulAPI' https://zendesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zendesk --url https://zendesk.usefulapi.io/mcp`, then `codex mcp login zendesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zendesk by UsefulAPI, URL https://zendesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zendesk by UsefulAPI, URL https://zendesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zendesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zendesk subdomain**, **Agent email** and **Zendesk API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Zendesk → **Admin Center → Apps and integrations → APIs → Zendesk API**. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Show me urgent tickets that are still open.
- Find all tickets from the Acme Ltd organization this month.
- Which customers gave us a bad satisfaction rating recently, and on which tickets?
- Add an internal note to our latest billing ticket saying I called the customer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Zendesk server only.

## Tools (23)

### Read only (16)

- `zendesk_search`: Search. Unified search across tickets, users, organizations and groups using Zendesk search syntax. Examples: `type:ticket status:open`, `type:user email:jane@acme.com`, `type:organization name:acme`.
- `zendesk_list_tickets`: List tickets. List recent tickets (offset pagination, 25 per page by default; use page to read on).
- `zendesk_get_ticket`: Get ticket. Fetch a single ticket by id.
- `zendesk_list_ticket_comments`: List ticket comments. List the comments (public replies and internal notes) on a ticket, oldest first.
- `zendesk_current_user`: Current user (whoami). Return the currently authenticated user — a quick way to verify credentials and subdomain.
- `zendesk_get_user`: Get user. Fetch a single user by id.
- `zendesk_search_users`: Search users. Find users by name, email, phone, or other attributes.
- `zendesk_list_organizations`: List organizations. List organizations (offset pagination).
- `zendesk_get_organization`: Get organization. Fetch a single organization by id.
- `zendesk_list_groups`: List groups. List agent groups.
- `zendesk_list_views`: List views. List saved ticket views (curated ticket lists). Use zendesk\_execute\_view to run one.
- `zendesk_execute_view`: Execute view. Run a saved view by id and return the matching tickets.
- `zendesk_list_macros`: List macros. List macros (reusable sets of ticket actions/replies agents apply).
- `zendesk_list_ticket_fields`: List ticket fields. List all standard and custom ticket fields — useful for discovering field ids/values before creating or updating tickets.
- `zendesk_get_ticket_metrics`: Get ticket metrics. Fetch SLA / response / resolution time metrics for a ticket.
- `zendesk_list_satisfaction_ratings`: List satisfaction ratings. List customer satisfaction (CSAT) ratings, optionally filtered by score.

### Changes data (3)

- `zendesk_create_ticket`: Create ticket. MUTATING: create a new support ticket. `subject` and `comment_body` are required; the comment becomes the ticket's first message.
- `zendesk_update_ticket`: Update ticket. MUTATING: update an existing ticket. Provide the ticket `id` plus at least one field to change (status, priority, assignee\_id, group\_id, type, tags, or a comment).
- `zendesk_add_ticket_comment`: Add ticket comment. MUTATING: add a comment to a ticket. `public` defaults to true (a reply visible to the requester); set it false for an internal agent note. Convenience over PUT /tickets/{id}.json.

### Your UsefulAPI plan (4)

- `zendesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zendesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zendesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zendesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zendesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zendesk_cancel_subscription`: Cancel the paid plan. Cancel every paid Zendesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zendesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zendesk in Claude or ChatGPT?

Find tickets with Zendesk search. Read a ticket with its comments. Check response and resolution times of a ticket. Find customers who gave a low satisfaction rating. Create a ticket, reply or update a ticket. See [what you can do](https://usefulapi.io/zendesk/#uses) for the details.

### Is this an official Zendesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zendesk. The server calls the Zendesk API with your own Zendesk access, so it sees only the data that your account can see.

### How do I connect Zendesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zendesk by UsefulAPI** and the URL `https://zendesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zendesk subdomain**, **Agent email** and **Zendesk API token**. Then turn on **Zendesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zendesk https://zendesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zendesk/#connect).

### How do I connect Zendesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zendesk by UsefulAPI** and the URL `https://zendesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zendesk subdomain**, **Agent email** and **Zendesk API token**. Then install **Zendesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zendesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zendesk subdomain**, **Agent email** and **Zendesk API token**. See [Before you connect](https://usefulapi.io/zendesk/#setup) for where to find them.

### Do I put my Zendesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zendesk subdomain**, **Agent email** and **Zendesk API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zendesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zendesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zendesk.

### Can the AI change my Zendesk data?

Yes, if you approve it. 3 of the 19 Zendesk tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zendesk_usage_status` is free). They do not change the limits of the Zendesk API, which still apply. Each subscription covers this Zendesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zendesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zendesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zendesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zendesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zendesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zendesk MCP server page](https://usefulapi.io/zendesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
