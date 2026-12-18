# HaloPSA MCP server

> Read tickets, clients, assets and invoices; create and update tickets, add notes in HaloPSA. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HaloPSA).

- Server URL: https://halopsa.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/halopsa/

## Connect HaloPSA to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HaloPSA by UsefulAPI, URL https://halopsa.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HaloPSA%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhalopsa.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http halopsa https://halopsa.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install halopsa@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HaloPSA by UsefulAPI' https://halopsa.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add halopsa --url https://halopsa.usefulapi.io/mcp`, then `codex mcp login halopsa`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HaloPSA by UsefulAPI, URL https://halopsa.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HaloPSA by UsefulAPI, URL https://halopsa.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://halopsa.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Halo tenant (the first part of your Halo URL, e.g. acme)**, **API application client ID** and **API application client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Halo, open **Configuration → Integrations → Halo API**, create an application with **Client ID and Secret (Services)** and grant it the permissions you need. The secret is shown once. Disable or delete the application in Halo to end access.

## Example requests

- Which open tickets does Acme have, and who is working on them?
- Show the notes on ticket 1234 and add an internal note that the customer called back.
- Create a ticket for Acme's Berlin site: printer offline on the second floor.
- List the assets at one site and their status.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HaloPSA server only.

## Tools (18)

### Read only (11)

- `halopsa_list_tickets`: List tickets. List tickets (faults) in the HaloPSA tenant. Filter by text, client, site, agent, user, status, or open state.
- `halopsa_get_ticket`: Get ticket. Get one ticket by id, optionally with its details and its last action.
- `halopsa_list_ticket_notes`: List ticket notes. List the notes and actions on one ticket, oldest to newest.
- `halopsa_list_clients`: List clients. List clients (customers) in the HaloPSA tenant.
- `halopsa_get_client`: Get client. Get one client by id, optionally with its details.
- `halopsa_list_sites`: List sites. List sites (locations) of clients, optionally for one client.
- `halopsa_list_users`: List end users. List end users (the customers' people who raise tickets), optionally for one client or site.
- `halopsa_list_agents`: List agents. List agents (the tenant's technicians), optionally filtered by text or client.
- `halopsa_list_assets`: List assets. List assets (devices) in the tenant, optionally for one client, site or end user.
- `halopsa_list_invoices`: List invoices. List invoices, optionally for one client and a date range.
- `halopsa_list_statuses`: List ticket statuses. List ticket statuses (with their ids), optionally for one ticket type. Use the ids in ticket filters and updates.

### Changes data (3)

- `halopsa_create_ticket`: Create ticket. Create a ticket (fault) in the tenant. Only the summary is required. Customers may see the ticket.
- `halopsa_update_ticket`: Update ticket. Change fields of one existing ticket. Only the fields you pass change. Use it to set status, priority or agent. Halo API: POST /api/Tickets with the ticket id.
- `halopsa_add_ticket_note`: Add ticket note. Add a note to one ticket. Set hidden\_from\_user to keep it internal. The tool does not ask Halo to send e-mail.

### Your UsefulAPI plan (4)

- `halopsa_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `halopsa_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HaloPSA tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `halopsa_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HaloPSA (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `halopsa_cancel_subscription`: Cancel the paid plan. Cancel every paid HaloPSA subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run halopsa\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HaloPSA in Claude or ChatGPT?

Check open tickets for a client. Look up a client's sites, users and assets. Open a ticket for a customer. Set the status, priority or agent of a ticket. Add an internal ticket note. Review invoices for a client. See [what you can do](https://usefulapi.io/halopsa/#uses) for the details.

### Is this an official HaloPSA product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HaloPSA. The server calls the HaloPSA API with your own HaloPSA access, so it sees only the data that your account can see.

### How do I connect HaloPSA to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HaloPSA by UsefulAPI** and the URL `https://halopsa.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Halo tenant (the first part of your Halo URL, e.g. acme)**, **API application client ID** and **API application client secret**. Then turn on **HaloPSA by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http halopsa https://halopsa.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/halopsa/#connect).

### How do I connect HaloPSA to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HaloPSA by UsefulAPI** and the URL `https://halopsa.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Halo tenant (the first part of your Halo URL, e.g. acme)**, **API application client ID** and **API application client secret**. Then install **HaloPSA by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HaloPSA MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Halo tenant (the first part of your Halo URL, e.g. acme)**, **API application client ID** and **API application client secret**. See [Before you connect](https://usefulapi.io/halopsa/#setup) for where to find them.

### Do I put my HaloPSA key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Halo tenant (the first part of your Halo URL, e.g. acme)**, **API application client ID** and **API application client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HaloPSA credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HaloPSA API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HaloPSA.

### Can the AI change my HaloPSA data?

Yes, if you approve it. 3 of the 14 HaloPSA tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`halopsa_usage_status` is free). They do not change the limits of the HaloPSA API, which still apply. Each subscription covers this HaloPSA server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `halopsa_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `halopsa_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `halopsa_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HaloPSA tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `halopsa_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HaloPSA MCP server page](https://usefulapi.io/halopsa/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
