# SuperOps MCP server

> Read tickets, assets, alerts and invoices; create tickets, add notes, resolve alerts in SuperOps. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SuperOps).

- Server URL: https://superops.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/superops/

## Connect SuperOps to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SuperOps by UsefulAPI, URL https://superops.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SuperOps%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsuperops.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http superops https://superops.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install superops@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SuperOps by UsefulAPI' https://superops.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add superops --url https://superops.usefulapi.io/mcp`, then `codex mcp login superops`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SuperOps by UsefulAPI, URL https://superops.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SuperOps by UsefulAPI, URL https://superops.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://superops.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SuperOps API token** and **Customer subdomain**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Get the token in SuperOps → **Settings → My Profile → API token** (one token per user). The subdomain is under **Settings → MSP Information**. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which tickets are open for our biggest client, and who is working on each?
- List the RMM alerts from the last day that are still unresolved.
- Create a ticket for Acme's office printer and add a private note with the details.
- Which assets have not checked in for more than 7 days?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SuperOps server only.

## Tools (22)

### Read only (14)

- `superops_list_clients`: List clients. List MSP clients (companies) with their name, stage and status. Good first call to find a client's accountId. Vendor: getClientList.
- `superops_get_client`: Get client. Get one MSP client by accountId, with its HQ site and contacts. Vendor: getClient.
- `superops_list_client_sites`: List client sites. List sites (locations) of clients. Pass client\_id to limit to one client. Vendor: getClientSiteList.
- `superops_list_client_users`: List client users. List end users (requesters) of clients. Pass client\_id to limit to one client. Vendor: getClientUserList.
- `superops_list_tickets`: List tickets. List service tickets (PSA). Use filter to narrow by a field such as status or subject. Vendor: getTicketList.
- `superops_get_ticket`: Get ticket. Get one ticket by its ticketId, with status, priority, client, site, requester, technician and SLA times. Vendor: getTicket.
- `superops_list_ticket_notes`: List ticket notes. List the notes of one ticket, in order. Vendor: getTicketNoteList.
- `superops_list_assets`: List assets. List managed assets (RMM devices) with their status, platform, host name and last contact time. Vendor: getAssetList.
- `superops_get_asset`: Get asset. Get one asset by assetId, with client, site, platform, serial number and patch status. Vendor: getAsset.
- `superops_list_alerts`: List alerts. List RMM alerts with severity, status and the asset that raised them. Vendor: getAlertList.
- `superops_list_tasks`: List tasks. List project and ticket tasks with status, due date and overdue flag. Vendor: getTaskList.
- `superops_list_invoices`: List invoices. List client invoices with status, dates and total amount. Vendor: getInvoiceList.
- `superops_get_invoice`: Get invoice. Get one invoice by invoiceId, with dates, status, total and payment details. Vendor: getInvoice.
- `superops_list_technicians`: List technicians. List technicians (staff users) with their team and role. Use the userId in ticket tools. Vendor: getTechnicianList.

### Changes data (4)

- `superops_create_ticket`: Create ticket. Create a new service ticket for a client. The source is set to INTEGRATION. Required: subject, client\_id and status (a status name from this platform). Many platforms also require request\_type. Vendor: createTicket.
- `superops_update_ticket`: Update ticket. Change the subject, status, priority or technician of one ticket. Only the fields you pass change. Vendor: updateTicket.
- `superops_add_ticket_note`: Add ticket note. Add a note to a ticket. privacy\_type PUBLIC shows the note to the requester; PRIVATE (the default) keeps it internal. Vendor: createNote.
- `superops_resolve_alerts`: Resolve alerts. Mark one or more alerts as resolved. Resolving an alert that is already resolved does nothing. Vendor: resolveAlerts.

### Your UsefulAPI plan (4)

- `superops_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `superops_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SuperOps tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `superops_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SuperOps (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `superops_cancel_subscription`: Cancel the paid plan. Cancel every paid SuperOps subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run superops\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SuperOps in Claude or ChatGPT?

Review the tickets of one client. Triage RMM alerts and resolve the fixed ones. Find devices that stopped checking in. Open a ticket with a private note. Check the invoices of a client. See [what you can do](https://usefulapi.io/superops/#uses) for the details.

### Is this an official SuperOps product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SuperOps. The server calls the SuperOps API with your own SuperOps access, so it sees only the data that your account can see.

### How do I connect SuperOps to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SuperOps by UsefulAPI** and the URL `https://superops.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SuperOps API token** and **Customer subdomain**. Then turn on **SuperOps by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http superops https://superops.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/superops/#connect).

### How do I connect SuperOps to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SuperOps by UsefulAPI** and the URL `https://superops.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SuperOps API token** and **Customer subdomain**. Then install **SuperOps by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SuperOps MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SuperOps API token** and **Customer subdomain**. See [Before you connect](https://usefulapi.io/superops/#setup) for where to find them.

### Do I put my SuperOps key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SuperOps API token** and **Customer subdomain**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SuperOps credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SuperOps API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SuperOps.

### Can the AI change my SuperOps data?

Yes, if you approve it. 4 of the 18 SuperOps tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`superops_usage_status` is free). They do not change the limits of the SuperOps API, which still apply. Each subscription covers this SuperOps server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `superops_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `superops_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `superops_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SuperOps tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `superops_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SuperOps MCP server page](https://usefulapi.io/superops/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
