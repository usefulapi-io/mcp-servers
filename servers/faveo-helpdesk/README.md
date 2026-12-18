# Faveo Helpdesk MCP server

> Read and search tickets; reply, add internal notes and open tickets in Faveo Helpdesk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Faveo Helpdesk).

- Server URL: https://faveo-helpdesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/faveo-helpdesk/

## Connect Faveo Helpdesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Faveo Helpdesk by UsefulAPI, URL https://faveo-helpdesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Faveo%20Helpdesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffaveo-helpdesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http faveo-helpdesk https://faveo-helpdesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install faveo-helpdesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Faveo Helpdesk by UsefulAPI' https://faveo-helpdesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add faveo-helpdesk --url https://faveo-helpdesk.usefulapi.io/mcp`, then `codex mcp login faveo-helpdesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Faveo Helpdesk by UsefulAPI, URL https://faveo-helpdesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Faveo Helpdesk by UsefulAPI, URL https://faveo-helpdesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://faveo-helpdesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Faveo host**, **Username or email** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The API must be on: Admin Panel → **Settings → API**. If your admin made the **API key mandatory**, enter that key too. Your password is used only to log in to your own Faveo instance on your behalf.

## Example requests

- Which open tickets are still unassigned?
- Show me the conversation on ticket 42 and summarize what the customer wants.
- Reply to ticket 42 that we have fixed the login issue.
- Add an internal note to ticket 17 saying the refund is approved.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Faveo Helpdesk server only.

## Tools (22)

### Read only (15)

- `faveo_get_authenticated_user`: Get logged-in user. Return the Faveo user the connection logs in as: name, role, email and status. Use it to confirm the connection works.
- `faveo_list_open_tickets`: List open tickets. List open tickets that are answered or not, 10 per page. Use page to read more.
- `faveo_list_unassigned_tickets`: List unassigned tickets. List open tickets that no agent has taken yet, 10 per page.
- `faveo_list_closed_tickets`: List closed tickets. List closed tickets, 10 per page.
- `faveo_get_ticket`: Get ticket. Return one ticket with its status, priority, department, owner and dates.
- `faveo_get_ticket_thread`: Get ticket thread. Return the messages of one ticket: customer replies, agent replies and internal notes.
- `faveo_search_tickets`: Search tickets. Search tickets by text (subject, body or ticket number).
- `faveo_list_customers`: List customers. List customers, optionally filtered by a search text (name or email).
- `faveo_get_customer`: Get customer. Return one customer's profile by user id.
- `faveo_list_agents`: List agents. List the support agents of the instance.
- `faveo_list_teams`: List teams. List the agent teams of the instance.
- `faveo_list_help_topics`: List help topics. List the help topics. Their ids go into faveo\_create\_ticket.
- `faveo_list_sla_plans`: List SLA plans. List the SLA plans. Their ids go into faveo\_create\_ticket.
- `faveo_list_priorities`: List priorities. List the ticket priorities. Their ids go into faveo\_create\_ticket.
- `faveo_list_departments`: List departments. List the departments. Their ids go into faveo\_create\_ticket.

### Changes data (3)

- `faveo_create_ticket`: Create ticket. Create a new ticket for a customer. Faveo may email the customer. Use the ids from the list tools for help topic, SLA plan and priority.
- `faveo_reply_to_ticket`: Reply to ticket. Post a reply on a ticket as the logged-in agent. Faveo emails the reply to the customer.
- `faveo_add_internal_note`: Add internal note. Add an internal note to a ticket. Customers do not see it. The note is written as the logged-in agent.

### Your UsefulAPI plan (4)

- `faveo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `faveo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Faveo Helpdesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `faveo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Faveo Helpdesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `faveo_cancel_subscription`: Cancel the paid plan. Cancel every paid Faveo Helpdesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run faveo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Faveo Helpdesk in Claude or ChatGPT?

Find the tickets no agent has taken yet. Summarize what a customer wants. Find the tickets of one customer. Reply to a customer ticket. Open a ticket for a customer. See [what you can do](https://usefulapi.io/faveo-helpdesk/#uses) for the details.

### Is this an official Faveo Helpdesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Faveo Helpdesk. The server calls the Faveo Helpdesk API with your own Faveo Helpdesk access, so it sees only the data that your account can see.

### How do I connect Faveo Helpdesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Faveo Helpdesk by UsefulAPI** and the URL `https://faveo-helpdesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Faveo host**, **Username or email** and **Password**. Then turn on **Faveo Helpdesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http faveo-helpdesk https://faveo-helpdesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/faveo-helpdesk/#connect).

### How do I connect Faveo Helpdesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Faveo Helpdesk by UsefulAPI** and the URL `https://faveo-helpdesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Faveo host**, **Username or email** and **Password**. Then install **Faveo Helpdesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Faveo Helpdesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Faveo host**, **Username or email** and **Password**. See [Before you connect](https://usefulapi.io/faveo-helpdesk/#setup) for where to find them.

### Do I put my Faveo Helpdesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Faveo host**, **Username or email** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Faveo Helpdesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Faveo Helpdesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Faveo Helpdesk.

### Can the AI change my Faveo Helpdesk data?

Yes, if you approve it. 3 of the 18 Faveo Helpdesk tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`faveo_usage_status` is free). They do not change the limits of the Faveo Helpdesk API, which still apply. Each subscription covers this Faveo Helpdesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `faveo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `faveo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `faveo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Faveo Helpdesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `faveo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Faveo Helpdesk MCP server page](https://usefulapi.io/faveo-helpdesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
