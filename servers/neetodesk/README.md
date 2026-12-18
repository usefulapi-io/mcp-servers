# NeetoDesk MCP server

> Read tickets, customers and reports; update tickets and add internal notes in NeetoDesk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NeetoDesk).

- Server URL: https://neetodesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/neetodesk/

## Connect NeetoDesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NeetoDesk by UsefulAPI, URL https://neetodesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NeetoDesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fneetodesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http neetodesk https://neetodesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install neetodesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NeetoDesk by UsefulAPI' https://neetodesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add neetodesk --url https://neetodesk.usefulapi.io/mcp`, then `codex mcp login neetodesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NeetoDesk by UsefulAPI, URL https://neetodesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NeetoDesk by UsefulAPI, URL https://neetodesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://neetodesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace subdomain** and **NeetoDesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in NeetoDesk → **Admin panel → API keys** (type General). The subdomain is the part before .neetodesk.com in your workspace URL. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many tickets did we get in the last 7 days, and how many did we close?
- Which open tickets are unassigned, and which are urgent?
- Which agent has the fastest first response time this month?
- Add an internal note to ticket 1234 saying we are waiting on the billing team.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this NeetoDesk server only.

## Tools (20)

### Read only (14)

- `neetodesk_list_tickets`: List tickets. List tickets in the workspace, newest first unless sort and order say otherwise. Filter by status (comma-separated, e.g. open,on\_hold), priority, assignee, customer, tags, free-text query or a time window. Returns tickets plus pagination.
- `neetodesk_get_ticket`: Get a ticket. Get one ticket with its status, priority, group, assignee, customer, tags, custom fields and timestamps.
- `neetodesk_list_ticket_comments`: List ticket comments. List the comments (replies and internal notes) on one ticket, oldest first.
- `neetodesk_get_ticket_comment`: Get a ticket comment. Get one comment on a ticket by its id.
- `neetodesk_list_customers`: List customers. List the customers in the workspace, oldest first. Optionally filter by email.
- `neetodesk_get_customer`: Get a customer. Get one customer's name, email and phone numbers.
- `neetodesk_list_team_members`: List team members. List the agents (team members) in the workspace. Optionally filter by email.
- `neetodesk_get_team_member`: Get a team member. Get one team member's details, role and groups.
- `neetodesk_list_ticket_fields`: List custom ticket fields. List the custom ticket fields in the workspace, in display order.
- `neetodesk_get_ticket_volume_report`: Ticket volume report. Ticket volume for a time window: counts by status and the change against the previous period.
- `neetodesk_get_ticket_time_series`: Ticket volume over time. Daily counts of new and closed tickets for a time window, for charting.
- `neetodesk_get_agent_performance_report`: Agent performance report. Per-agent response time, resolution time and ticket counts for a time window, with the previous period for comparison.
- `neetodesk_get_team_performance_report`: Team performance report. Per-team (group) response time, resolution time and ticket counts for a time window, with the previous period for comparison.
- `neetodesk_get_customer_satisfaction_report`: Customer satisfaction report. Customer satisfaction survey results for a time window: the response count for each rating option.

### Changes data (2)

- `neetodesk_update_ticket`: Update a ticket. Change a ticket's status, priority, group, assignee, due date or tags. tags replaces every tag, so use add\_tags or remove\_tags to change some tags only; do not combine tags with them. Status trash, spam and moved are refused here: use the NeetoDesk app for those.
- `neetodesk_add_internal_note`: Add an internal note. Add an internal note to a ticket. Agents see it; the customer does not receive it by email. This server posts notes only, never customer replies. API: POST /tickets/{ticket\_id}/comments with comment\_type note.

### Your UsefulAPI plan (4)

- `neetodesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `neetodesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NeetoDesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `neetodesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NeetoDesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `neetodesk_cancel_subscription`: Cancel the paid plan. Cancel every paid NeetoDesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run neetodesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NeetoDesk in Claude or ChatGPT?

Review tickets by status and owner. Read the conversation on a ticket. Check ticket volume and response times. Read customer satisfaction results. Update a ticket. Add an internal note to a ticket. See [what you can do](https://usefulapi.io/neetodesk/#uses) for the details.

### Is this an official NeetoDesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NeetoDesk. The server calls the NeetoDesk API with your own NeetoDesk access, so it sees only the data that your account can see.

### How do I connect NeetoDesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NeetoDesk by UsefulAPI** and the URL `https://neetodesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Workspace subdomain** and **NeetoDesk API key**. Then turn on **NeetoDesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http neetodesk https://neetodesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/neetodesk/#connect).

### How do I connect NeetoDesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NeetoDesk by UsefulAPI** and the URL `https://neetodesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Workspace subdomain** and **NeetoDesk API key**. Then install **NeetoDesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NeetoDesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Workspace subdomain** and **NeetoDesk API key**. See [Before you connect](https://usefulapi.io/neetodesk/#setup) for where to find them.

### Do I put my NeetoDesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace subdomain** and **NeetoDesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NeetoDesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NeetoDesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NeetoDesk.

### Can the AI change my NeetoDesk data?

Yes, if you approve it. 2 of the 16 NeetoDesk tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`neetodesk_usage_status` is free). They do not change the limits of the NeetoDesk API, which still apply. Each subscription covers this NeetoDesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `neetodesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `neetodesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `neetodesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NeetoDesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `neetodesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NeetoDesk MCP server page](https://usefulapi.io/neetodesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
