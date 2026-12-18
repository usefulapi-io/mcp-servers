# Atera MCP server

> Check devices, alerts and tickets in Atera, and open tickets, comment or resolve alerts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Atera).

- Server URL: https://atera.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/atera/

## Connect Atera to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Atera by UsefulAPI, URL https://atera.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Atera%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fatera.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http atera https://atera.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install atera@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Atera by UsefulAPI' https://atera.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add atera --url https://atera.usefulapi.io/mcp`, then `codex mcp login atera`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Atera by UsefulAPI, URL https://atera.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Atera by UsefulAPI, URL https://atera.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://atera.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Atera API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Atera → **Admin → Data management → API**. Create an **API token** there (recommended; legacy keys stop working on 26 January 2027) with allowed IP addresses set to 'Allow all'. A legacy key also works until then. The key is account-wide; this server only reads data and writes tickets, comments, contacts and alert resolutions — it never deletes anything or runs scripts on devices. Your key is used only to call the Atera API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List my devices with their current connection status and customer details.
- Show open tickets with their priorities and assigned staff.
- Show the open monitoring alerts with their severity and affected devices.
- Show my open tickets with their assigned staff and latest comments.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Atera server only.

## Tools (25)

### Read only (15)

- `atera_get_account`: Get the account. Fetch the Atera account this key belongs to — company name, plan, country and timezone. A cheap way to confirm the key works.
- `atera_list_customers`: List customers. List the customers (client companies) managed in Atera, paginated.
- `atera_get_customer`: Get one customer. Fetch a single customer by id — address, domain, phone, notes.
- `atera_list_agents`: List agents (devices). List Atera agents — the managed machines — with online status, last seen, OS, hardware and logged-in user. Pass customer\_id to list only one customer's devices.
- `atera_get_agent`: Get one agent (device). Fetch a single agent by its AgentID — full device inventory, online status, IPs, OS build and last reboot.
- `atera_find_agents_by_machine`: Find agents by machine name. Find the agent(s) installed on a machine by its machine name, e.g. DESKTOP-4F2K9.
- `atera_get_agent_patches`: Get an agent's patches. List the Windows/OS patches on one device — either those still AVAILABLE (missing) or those already INSTALLED. Takes the device's DeviceGuid (from atera\_list\_agents / atera\_get\_agent), not the AgentID.
- `atera_list_alerts`: List alerts. List monitoring alerts (disk, CPU, availability, hardware...) with severity, device, customer and linked ticket. Filter by status.
- `atera_list_tickets`: List tickets. List helpdesk tickets with priority, status, type, end user, technician, SLA durations and last comments. Filter by customer and/or status.
- `atera_get_ticket`: Get one ticket. Fetch a single ticket by its TicketID.
- `atera_list_ticket_comments`: List a ticket's comments. List the comment thread on one ticket — end-user and technician replies, with internal notes flagged.
- `atera_list_ticket_work_hours`: List a ticket's work hours. List the time entries logged on one ticket — technician, start/end, billable, on-site, rate.
- `atera_list_contacts`: List contacts. List end-user contacts, optionally searching by whole or partial email or phone number.
- `atera_list_contracts`: List contracts. List service contracts (retainer, block hours, hourly, remote monitoring...) with their rates and billing periods. Pass customer\_id for one customer's contracts.
- `atera_list_kb_articles`: List knowledge-base articles. List knowledge-base articles with their product, keywords, section, category and ratings.

### Changes data (6)

- `atera_create_ticket`: Create a ticket. Open a new helpdesk ticket. Give either end\_user\_id (an existing contact's EndUserID) or all of end\_user\_first\_name, end\_user\_last\_name and end\_user\_email to create a new contact with it.
- `atera_update_ticket`: Update a ticket. Change a ticket's title, status, type, priority, impact or assigned technician. Only the fields you pass are sent.
- `atera_add_ticket_comment`: Comment on a ticket. Add a comment to a ticket, either as a technician (technician\_id, with is\_internal=true for a private note or false for a reply the end user sees) or on behalf of an end user (enduser\_id).
- `atera_create_contact`: Create a contact. Create a new end-user contact under an existing customer (give customer\_id or customer\_name).
- `atera_resolve_alert`: Resolve an alert. Mark one monitoring alert as resolved. If the underlying condition persists, Atera raises it again on the next check.
- `atera_create_alert`: Create an alert. Raise a custom monitoring alert on one device (agent), for example from an outside check. It shows in Atera's alert list and follows the account's alert rules (notifications, auto tickets). Get device\_guid and customer\_id from atera\_list\_agents or atera\_find\_agents\_by\_machine. A token needs the Alerts write permission. Ask the user before calling it.

### Your UsefulAPI plan (4)

- `atera_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `atera_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Atera tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `atera_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Atera (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `atera_cancel_subscription`: Cancel the paid plan. Cancel every paid Atera subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run atera\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Atera in Claude or ChatGPT?

Check which devices are offline or need patches. Review open monitoring alerts. Review open tickets and read their threads. Check the hours logged on tickets. Open a ticket or update one. Comment on a ticket or resolve an alert. See [what you can do](https://usefulapi.io/atera/#uses) for the details.

### Is this an official Atera product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Atera. The server calls the Atera API with your own Atera access, so it sees only the data that your account can see.

### How do I connect Atera to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Atera by UsefulAPI** and the URL `https://atera.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Atera API key**. Then turn on **Atera by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http atera https://atera.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/atera/#connect).

### How do I connect Atera to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Atera by UsefulAPI** and the URL `https://atera.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Atera API key**. Then install **Atera by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Atera MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Atera API key**. See [Before you connect](https://usefulapi.io/atera/#setup) for where to find it.

### Do I put my Atera key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Atera API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Atera credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Atera API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Atera.

### Can the AI change my Atera data?

Yes, if you approve it. 6 of the 21 Atera tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`atera_usage_status` is free). They do not change the limits of the Atera API, which still apply. Each subscription covers this Atera server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `atera_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `atera_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `atera_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Atera tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `atera_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Atera MCP server page](https://usefulapi.io/atera/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
