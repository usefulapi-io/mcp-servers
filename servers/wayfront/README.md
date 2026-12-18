# Wayfront MCP server

> Read orders, tickets, invoices and clients; post messages, create tasks and tickets in Wayfront. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wayfront).

- Server URL: https://wayfront.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wayfront/

## Connect Wayfront to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wayfront by UsefulAPI, URL https://wayfront.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wayfront%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwayfront.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wayfront https://wayfront.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wayfront@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wayfront by UsefulAPI' https://wayfront.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wayfront --url https://wayfront.usefulapi.io/mcp`, then `codex mcp login wayfront`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wayfront by UsefulAPI, URL https://wayfront.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wayfront by UsefulAPI, URL https://wayfront.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wayfront.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace name (the part before .wayfront.com)** and **Wayfront staff API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The workspace name is the part before **.wayfront.com** in your address (for example `acme`). Create a staff API token in your Wayfront workspace, with API access turned on. The token is used only to call the API for you.

## Example requests

- Which orders are waiting on the client, and what do they need?
- Show me the open tickets for our largest client and their last messages.
- Post a staff-only note on order 1042 that the design review is done.
- Which invoices are unpaid, and which clients do they belong to?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wayfront server only.

## Tools (30)

### Read only (20)

- `wayfront_list_clients`: List clients. List clients (customers) of the workspace.
- `wayfront_get_client`: Get a client. Get one client by user id.
- `wayfront_list_companies`: List companies. List client companies (teams) with their members.
- `wayfront_list_orders`: List orders. List orders, newest first. Filter by client user ids.
- `wayfront_get_order`: Get an order. Get one order with its status and details.
- `wayfront_list_order_deliverables`: List order deliverables. List the current deliverables of an order and their latest review decision.
- `wayfront_list_order_messages`: List order messages. List all messages of an order, staff and client.
- `wayfront_list_order_tasks`: List order tasks. List the tasks (checklist items) of an order.
- `wayfront_list_tickets`: List tickets. List helpdesk tickets. Filter by ticket numbers.
- `wayfront_get_ticket`: Get a ticket. Get one ticket with its status, tags, employees and client.
- `wayfront_list_ticket_messages`: List ticket messages. List all messages of a ticket, staff and client.
- `wayfront_list_invoices`: List invoices. List invoices. Filter by client user ids.
- `wayfront_get_invoice`: Get an invoice. Get one invoice with its items and payment state.
- `wayfront_list_subscriptions`: List subscriptions. List recurring subscriptions. Filter by client user ids.
- `wayfront_list_services`: List services. List the services the workspace sells, with prices and folders.
- `wayfront_list_pipelines`: List pipelines. List the visible sales and delivery pipelines.
- `wayfront_list_pipeline_items`: List pipeline items. List the cards of one pipeline.
- `wayfront_list_team`: List team members. List the staff team members of the workspace.
- `wayfront_list_tags`: List tags. List the tags defined in the workspace.
- `wayfront_list_tracked_times`: List tracked time. List tracked time entries across orders.

### Changes data (6)

- `wayfront_post_order_message`: Post an order message. Post a message on an order. Clients see it unless staff\_only is true. Confirm the text with the user first.
- `wayfront_post_ticket_message`: Post a ticket message. Post a reply on a ticket. Clients see it unless staff\_only is true. Confirm the text with the user first.
- `wayfront_create_order_task`: Create an order task. Add a task (checklist item) to an order.
- `wayfront_set_task_complete`: Mark a task complete or open. Mark an order task complete (complete = true) or open again (complete = false). POST or DELETE /order\_tasks/{task}/complete.
- `wayfront_add_order_tags`: Add tags to an order. Add tags to an order by tag name or existing tag id.
- `wayfront_create_ticket`: Create a ticket. Open a helpdesk ticket for a client. An optional message is sent to the client at once. Confirm with the user first.

### Your UsefulAPI plan (4)

- `wayfront_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wayfront_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wayfront tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wayfront_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wayfront (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wayfront_cancel_subscription`: Cancel the paid plan. Cancel every paid Wayfront subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wayfront\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wayfront in Claude or ChatGPT?

Find orders that wait on a client. Read a client's tickets and messages. Check unpaid invoices and subscriptions. Post a staff-only note on an order. Add and complete checklist tasks. See [what you can do](https://usefulapi.io/wayfront/#uses) for the details.

### Is this an official Wayfront product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wayfront. The server calls the Wayfront API with your own Wayfront access, so it sees only the data that your account can see.

### How do I connect Wayfront to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wayfront by UsefulAPI** and the URL `https://wayfront.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Workspace name (the part before .wayfront.com)** and **Wayfront staff API token**. Then turn on **Wayfront by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wayfront https://wayfront.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wayfront/#connect).

### How do I connect Wayfront to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wayfront by UsefulAPI** and the URL `https://wayfront.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Workspace name (the part before .wayfront.com)** and **Wayfront staff API token**. Then install **Wayfront by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wayfront MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Workspace name (the part before .wayfront.com)** and **Wayfront staff API token**. See [Before you connect](https://usefulapi.io/wayfront/#setup) for where to find them.

### Do I put my Wayfront key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace name (the part before .wayfront.com)** and **Wayfront staff API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wayfront credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wayfront API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wayfront.

### Can the AI change my Wayfront data?

Yes, if you approve it. 6 of the 26 Wayfront tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wayfront_usage_status` is free). They do not change the limits of the Wayfront API, which still apply. Each subscription covers this Wayfront server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wayfront_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wayfront_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wayfront_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wayfront tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wayfront_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wayfront MCP server page](https://usefulapi.io/wayfront/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
