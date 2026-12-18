# Zoho Desk MCP server

> Search tickets, read contacts and accounts; create and update tickets and add comments in Zoho Desk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zoho Desk).

- Server URL: https://zoho-desk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zoho-desk/

## Connect Zoho Desk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zoho Desk by UsefulAPI, URL https://zoho-desk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zoho%20Desk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzoho-desk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zoho-desk https://zoho-desk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zoho-desk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zoho Desk by UsefulAPI' https://zoho-desk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zoho-desk --url https://zoho-desk.usefulapi.io/mcp`, then `codex mcp login zoho-desk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zoho Desk by UsefulAPI, URL https://zoho-desk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zoho Desk by UsefulAPI, URL https://zoho-desk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zoho-desk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Zoho data center**, then sign in with your Zoho Desk account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your Zoho Desk tickets, contacts, accounts, departments and agents, and creates tickets, updates them and adds comments when you ask it to. You can revoke access any time from your Zoho account.

## Example requests

- Which open tickets are waiting for a reply in the Support department?
- Find the tickets raised by jane@example.com and summarise their status.
- Show the last comments on ticket 1234.
- Create a ticket for the Acme contact about a failed invoice, then assign it to the billing agent.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zoho Desk server only.

## Tools (18)

### Read only (11)

- `zohodesk_get_organization`: Get organization. Get the Zoho Desk organization this login is bound to: company name, country, time zone and edition.
- `zohodesk_list_departments`: List departments. List the departments (support queues) of the organization.
- `zohodesk_list_agents`: List agents. List the agents (staff users) of the organization.
- `zohodesk_list_tickets`: List tickets. List tickets, optionally by department, status or sort order.
- `zohodesk_get_ticket`: Get a ticket. Get one ticket by id: subject, status, priority, department, contact and assignee.
- `zohodesk_search_tickets`: Search tickets. Search tickets by email, contact, account, ticket number, subject, status or free text. Give at least one criterion.
- `zohodesk_list_ticket_comments`: List ticket comments. List the comments (replies and private notes) of one ticket.
- `zohodesk_list_contacts`: List contacts. List the contacts (customers) of the organization.
- `zohodesk_get_contact`: Get a contact. Get one contact by id: name, email, phone and account.
- `zohodesk_list_accounts`: List accounts. List the accounts (companies) of the organization.
- `zohodesk_get_account`: Get an account. Get one account (company) by id.

### Changes data (3)

- `zohodesk_create_ticket`: Create a ticket. Create a ticket in a department for an existing contact. Creates new data in the customer's Zoho Desk.
- `zohodesk_update_ticket`: Update a ticket. Change fields of one existing ticket, for example its status, priority or assignee. Send only the fields to change. Overwrites those values in the customer's Zoho Desk.
- `zohodesk_add_ticket_comment`: Add a ticket comment. Add a comment to one ticket. A public comment shows to the customer on the help-center portal; a private note stays inside the team. This tool sends no email. Creates new data in the customer's Zoho Desk.

### Your UsefulAPI plan (4)

- `zohodesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zohodesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zoho Desk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zohodesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zoho Desk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zohodesk_cancel_subscription`: Cancel the paid plan. Cancel every paid Zoho Desk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zohodesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zoho Desk in Claude or ChatGPT?

Find open tickets in a department. Find every ticket from one customer. Read a customer's contact and company. Open a ticket for a customer. Reassign a ticket or change its priority. See [what you can do](https://usefulapi.io/zoho-desk/#uses) for the details.

### Is this an official Zoho Desk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zoho Desk. The server calls the Zoho Desk API with your own Zoho Desk access, so it sees only the data that your account can see.

### How do I connect Zoho Desk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zoho Desk by UsefulAPI** and the URL `https://zoho-desk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zoho data center**, then sign in to **Zoho Desk** and approve the access. Then turn on **Zoho Desk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zoho-desk https://zoho-desk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zoho-desk/#connect).

### How do I connect Zoho Desk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zoho Desk by UsefulAPI** and the URL `https://zoho-desk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zoho data center**, then sign in to **Zoho Desk** and approve the access. Then install **Zoho Desk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zoho Desk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Zoho Desk account. You sign in to Zoho Desk and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Zoho data center**, then sign in with your Zoho Desk account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zoho Desk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zoho Desk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Zoho Desk at any time.

### Can the AI change my Zoho Desk data?

Yes, if you approve it. 3 of the 14 Zoho Desk tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zohodesk_usage_status` is free). They do not change the limits of the Zoho Desk API, which still apply. Each subscription covers this Zoho Desk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zohodesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zohodesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zohodesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zoho Desk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zohodesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zoho Desk MCP server page](https://usefulapi.io/zoho-desk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
