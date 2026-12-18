# ManyRequests MCP server

> Read clients, requests, invoices and services; create requests and comments in ManyRequests. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ManyRequests).

- Server URL: https://manyrequests.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/manyrequests/

## Connect ManyRequests to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ManyRequests by UsefulAPI, URL https://manyrequests.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ManyRequests%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmanyrequests.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http manyrequests https://manyrequests.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install manyrequests@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ManyRequests by UsefulAPI' https://manyrequests.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add manyrequests --url https://manyrequests.usefulapi.io/mcp`, then `codex mcp login manyrequests`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ManyRequests by UsefulAPI, URL https://manyrequests.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ManyRequests by UsefulAPI, URL https://manyrequests.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://manyrequests.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ManyRequests portal** and **ManyRequests API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in ManyRequests → **Settings → Integrations → API → Create token**. The API needs the Pro plan. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which requests are due this week, and who is assigned to each?
- Show the open requests for client Acme and their latest comments.
- List the unpaid invoices for the organization Northwind.
- Add an internal note to request 1042 saying the design review is booked.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ManyRequests server only.

## Tools (23)

### Read only (17)

- `manyrequests_list_clients`: List clients. List the portal's clients (customers): name, email and creation date. Use it first to find a client id.
- `manyrequests_get_client`: Get a client. Get one client by id, optionally with its organization.
- `manyrequests_list_organizations`: List organizations. List organizations (companies that clients belong to), with optional search and subscription status filters.
- `manyrequests_get_organization`: Get an organization. Get one organization by id.
- `manyrequests_list_organization_subscriptions`: List organization subscriptions. List the recurring services (subscriptions) of one organization, with their status.
- `manyrequests_list_requests`: List requests. List service requests (the work items of the portal), filterable by text, status, priority, client, organization, service, tags and due date.
- `manyrequests_get_request`: Get a request. Get one request by id or slug, optionally with its status, client, service, assignees, tags and counts.
- `manyrequests_list_request_comments`: List request comments. List the comments on one request, optionally only internal or only client-visible ones.
- `manyrequests_list_request_time_entries`: List request time entries. List the logged time entries of one request, filterable by user and description.
- `manyrequests_list_request_activity`: List request activity. List the activity log of one request (status changes, comments, time entries and other events).
- `manyrequests_list_services`: List services. List the services the portal sells or runs requests for (one-off and recurring), with optional search.
- `manyrequests_get_service`: Get a service. Get one service by id.
- `manyrequests_list_service_form_fields`: List service form fields. List the intake form fields of one service: the questions a client answers when they create a request.
- `manyrequests_list_request_statuses`: List request statuses. List the request statuses of the portal (for example To do, In progress, Done). Use the ids with manyrequests\_list\_requests.
- `manyrequests_list_team_members`: List team members. List the team members of the portal (staff who work on requests), with their roles. Use the ids as assignees or comment authors.
- `manyrequests_list_invoices`: List invoices. List invoices, filterable by client, organization, status, number and payment gateway.
- `manyrequests_get_invoice`: Get an invoice. Get one invoice by id, with its status, number, notes and payment reference.

### Changes data (2)

- `manyrequests_create_request`: Create a request. CREATE a new service request for a client. Required: service\_id, client\_id, title. Visible to the client's portal once created; not undoable from this tool (there is no delete).
- `manyrequests_create_request_comment`: Add a comment to a request. ADD a comment to one request. Set is\_internal true to keep it staff-only; false (default) makes it visible to the client. Required: body, user\_id (the team member who writes it).

### Your UsefulAPI plan (4)

- `manyrequests_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `manyrequests_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ManyRequests tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `manyrequests_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ManyRequests (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `manyrequests_cancel_subscription`: Cancel the paid plan. Cancel every paid ManyRequests subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run manyrequests\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ManyRequests in Claude or ChatGPT?

Review open requests for one client. Read the discussion on a request. Check unpaid invoices. Review recurring services of an organization. Open a request for a client. Add a comment to a request. See [what you can do](https://usefulapi.io/manyrequests/#uses) for the details.

### Is this an official ManyRequests product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ManyRequests. The server calls the ManyRequests API with your own ManyRequests access, so it sees only the data that your account can see.

### How do I connect ManyRequests to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ManyRequests by UsefulAPI** and the URL `https://manyrequests.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ManyRequests portal** and **ManyRequests API token**. Then turn on **ManyRequests by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http manyrequests https://manyrequests.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/manyrequests/#connect).

### How do I connect ManyRequests to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ManyRequests by UsefulAPI** and the URL `https://manyrequests.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ManyRequests portal** and **ManyRequests API token**. Then install **ManyRequests by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ManyRequests MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ManyRequests portal** and **ManyRequests API token**. See [Before you connect](https://usefulapi.io/manyrequests/#setup) for where to find them.

### Do I put my ManyRequests key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ManyRequests portal** and **ManyRequests API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ManyRequests credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ManyRequests API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ManyRequests.

### Can the AI change my ManyRequests data?

Yes, if you approve it. 2 of the 19 ManyRequests tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`manyrequests_usage_status` is free). They do not change the limits of the ManyRequests API, which still apply. Each subscription covers this ManyRequests server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `manyrequests_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `manyrequests_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `manyrequests_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ManyRequests tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `manyrequests_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ManyRequests MCP server page](https://usefulapi.io/manyrequests/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
