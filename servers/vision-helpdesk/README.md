# Vision Helpdesk MCP server

> Triage Vision Helpdesk tickets, read conversations, find clients and manage internal handoffs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vision Helpdesk).

- Server URL: https://vision-helpdesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vision-helpdesk/

## Connect Vision Helpdesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vision Helpdesk by UsefulAPI, URL https://vision-helpdesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vision%20Helpdesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvision-helpdesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vision-helpdesk https://vision-helpdesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vision-helpdesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vision Helpdesk by UsefulAPI' https://vision-helpdesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vision-helpdesk --url https://vision-helpdesk.usefulapi.io/mcp`, then `codex mcp login vision-helpdesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vision Helpdesk by UsefulAPI, URL https://vision-helpdesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vision Helpdesk by UsefulAPI, URL https://vision-helpdesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vision-helpdesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Helpdesk address** and **API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Address:** where your helpdesk runs, for example `https://acme.visionhelpdesk.com` or `https://support.yourcompany.com` (https only; if it sits in a folder, include it, for example `https://yourcompany.com/support`). **Credential:** use an admin or staff API access token (`vis_txttoken`) for a role with the **API Access** permission (Admin Settings → User → Role). Ask your helpdesk administrator for the token if you do not already have one; this form does not accept staff passwords. A dedicated user with only the permissions you need makes its activity easy to track. The REST API is not part of the Starter plan. Your token is used to call only the helpdesk address you enter and is never shown or returned.

## Example requests

- Which tickets are overdue right now and who owns them?
- Show ticket 218 with the whole conversation and summarize what the customer wants.
- Find the client with the email jane@example.com and list their open tickets.
- Add an internal note to ticket 218 saying the invoice was resent, then set it to the Pending status.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per helpdesk, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per helpdesk, 100,000 tool calls / month
- Max: $95/mo · $950/yr per helpdesk, 1,000,000 tool calls / month

Each paid plan covers this Vision Helpdesk server only.

## Tools (23)

### Read only (12)

- `vision_get_dashboard_counts`: Get dashboard counts. The ticket counts of the staff dashboard (quick view): for example new, open, overdue and assigned tickets. ticket / quick\_view.
- `vision_list_tickets`: List tickets. List tickets, with at most ONE filter: a ticket id, a status id, a department id or a folder (inbox, new, overdue, assigned, trash, spam, draft). Without a filter it lists the tickets the API user can see. Status ids come from vision\_list\_statuses. ticket / get\_tickets.
- `vision_search_tickets`: Search tickets by reference or subject. Find tickets by an EXACT ticket reference (the ticket hash such as VHD-218) or an EXACT subject. Give one of them. ticket / get\_tickets with a filter on ticket\_hash or subject.
- `vision_get_ticket`: Get ticket. One ticket with its fields (status, owner, priority, department...) and its posts (the conversation). ticket / ticket\_details.
- `vision_list_tickets_by_tag`: List tickets by tag. Tickets that carry a tag, by tag id. ticket / tag\_search.
- `vision_list_tickets_by_label`: List tickets by label. Tickets that carry a label, by label id. ticket / search\_label\_tickets.
- `vision_list_statuses`: List ticket statuses. The ticket statuses of a department (ids and names), for filters and status changes. ticket / get\_status.
- `vision_list_priorities`: List ticket priorities. The ticket priorities of a department (ids and names). ticket / get\_priority.
- `vision_list_ticket_types`: List ticket types. The ticket types of a department (ids and names). ticket / get\_ticket\_type.
- `vision_list_clients`: List clients. List clients (customers), with at most ONE filter: a client id, a first name (exact), or a parent client id (lists that client's contacts). client / get\_clients.
- `vision_search_clients`: Search clients. Search clients by name or email text. client / list\_clients.
- `vision_get_client_summary`: Get client summary. A client's summary: notes and ticket counts. client / get\_summary.

### Changes data (7)

- `vision_create_ticket`: Create ticket. WRITE: confirm:true required. open a new ticket for a client, given by client id or email. By default no email and no autoresponder is sent; a normal ticket's first post is created on behalf of the client and shown to the client. Internal tickets are staff-only and cannot have client recipients or email enabled. Look up the department, status, priority and type ids first (vision\_list\_statuses, vision\_list\_priorities, vision\_list\_ticket\_types). ticket / open\_new\_ticket.
- `vision_reply_to_ticket`: Reply to ticket. WRITE: confirm:true required. add a staff reply to a ticket. Say explicitly whether the client can see it (visible\_to\_client) and whether it is emailed to the client (send\_email, default false). ticket / reply\_ticket.
- `vision_add_ticket_note`: Add ticket note. WRITE: confirm:true required. add an internal note to a ticket (not shown to the client). ticket / add\_note with notetype 0.
- `vision_add_client_note`: Add client note. WRITE: confirm:true required. add an internal note to a client record. ticket / add\_note with notetype 1.
- `vision_update_ticket_property`: Update ticket status, priority, department or type. WRITE: confirm:true required. change one property of a ticket to another id: status, priority, department or type. Look the ids up first (vision\_list\_statuses and the like). Changing the department can change which statuses and priorities apply. ticket / update\_properties.
- `vision_assign_ticket_staff`: Assign or unassign ticket staff. WRITE: confirm:true required. add a staff member as an owner of a ticket, or remove one. ticket / update\_properties with action staff.
- `vision_add_ticket_tag`: Add tag to ticket. WRITE: confirm:true required. add a tag (by title) to a ticket. ticket / add\_live\_tag.

### Your UsefulAPI plan (4)

- `vision_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vision_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vision Helpdesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vision_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vision Helpdesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vision_cancel_subscription`: Cancel the paid plan. Cancel every paid Vision Helpdesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vision\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vision Helpdesk in Claude or ChatGPT?

Review overdue support tickets. Look up a customer before replying. Hand off a support ticket. Find tickets by reference or subject. See [what you can do](https://usefulapi.io/vision-helpdesk/#uses) for the details.

### Is this an official Vision Helpdesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vision Helpdesk. The server calls the Vision Helpdesk API with your own Vision Helpdesk access, so it sees only the data that your account can see.

### How do I connect Vision Helpdesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vision Helpdesk by UsefulAPI** and the URL `https://vision-helpdesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Helpdesk address** and **API access token**. Then turn on **Vision Helpdesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vision-helpdesk https://vision-helpdesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vision-helpdesk/#connect).

### How do I connect Vision Helpdesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vision Helpdesk by UsefulAPI** and the URL `https://vision-helpdesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Helpdesk address** and **API access token**. Then install **Vision Helpdesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vision Helpdesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Helpdesk address** and **API access token**. See [Before you connect](https://usefulapi.io/vision-helpdesk/#setup) for where to find them.

### Do I put my Vision Helpdesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Helpdesk address** and **API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vision Helpdesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vision Helpdesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vision Helpdesk.

### Can the AI change my Vision Helpdesk data?

Yes, if you approve it. 7 of the 19 Vision Helpdesk tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vision_usage_status` is free). They do not change the limits of the Vision Helpdesk API, which still apply. Each subscription covers this Vision Helpdesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vision_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vision_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vision_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vision Helpdesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vision_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vision Helpdesk MCP server page](https://usefulapi.io/vision-helpdesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
