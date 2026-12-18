# Freshdesk MCP server

> Read tickets, contacts, companies, agents and groups; create, update and reply to tickets. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Freshdesk).

- Server URL: https://freshdesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freshdesk/

## Connect Freshdesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Freshdesk by UsefulAPI, URL https://freshdesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Freshdesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreshdesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freshdesk https://freshdesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freshdesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Freshdesk by UsefulAPI' https://freshdesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freshdesk --url https://freshdesk.usefulapi.io/mcp`, then `codex mcp login freshdesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Freshdesk by UsefulAPI, URL https://freshdesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Freshdesk by UsefulAPI, URL https://freshdesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freshdesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freshdesk domain** and **Freshdesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your API key in Freshdesk → **Profile settings** (right-hand panel). Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- How many tickets are still open and unassigned right now?
- Show me urgent tickets that have not been resolved yet.
- What replies and notes are on the latest ticket from Jane Smith?
- Add an internal note to ticket 1042 saying we are waiting on the supplier.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Freshdesk server only.

## Tools (70)

### Read only (39)

- `freshdesk_list_tickets`: List tickets. List/filter tickets (max page 300).
- `freshdesk_get_ticket`: Get ticket. Get a single ticket by id.
- `freshdesk_search_tickets`: Search tickets. Filter tickets with the Freshdesk query language. Only these fields work: agent\_id, group\_id, priority, status, tag, type, due\_by, fr\_due\_by, created\_at, updated\_at, closed\_at, and custom fields by name. There is no subject or text search; for a requester or company use freshdesk\_list\_tickets (requester\_id, email, company\_id). Date fields (due\_by, fr\_due\_by, created\_at, updated\_at, closed\_at) take 'YYYY-MM-DD' only, no time. The query VALUE is wrapped in double quotes automatically. Examples: `status:2 AND priority:3`, `created_at:>'2026-01-01'`, `agent_id:123`, `tag:'urgent'`. Up to 30 results per page, pages 1-10.
- `freshdesk_list_ticket_conversations`: List ticket conversations. List the conversations (replies and notes) on a ticket.
- `freshdesk_list_contacts`: List contacts. List/filter contacts.
- `freshdesk_get_contact`: Get contact. Get a single contact by id.
- `freshdesk_search_contacts`: Search contacts. Filter contacts with the Freshdesk query language. Only these fields work: active, company\_id, twitter\_id, email, phone, mobile, tag, language, time\_zone, created\_at, updated\_at, and custom fields by name. There is no name search. created\_at and updated\_at take 'YYYY-MM-DD' only, no time. The query VALUE is wrapped in double quotes automatically. Examples: `email:'ada@example.com'`, `company_id:123`, `active:true`. Up to 30 results per page, pages 1-10.
- `freshdesk_list_companies`: List companies. List companies.
- `freshdesk_get_company`: Get company. Get a single company by id.
- `freshdesk_list_agents`: List agents. List/filter agents.
- `freshdesk_get_agent`: Get agent. Get a single agent by id.
- `freshdesk_list_groups`: List groups. List groups (agent groups tickets are routed to).
- `freshdesk_get_job`: Get background job status. Status and progress of a Freshdesk background job, e.g. a bulk ticket update (for example "IN PROGRESS" until it ends).
- `freshdesk_list_ticket_fields`: List ticket fields. Ticket fields with their names, labels, types and dropdown choices: the status, priority and type values and the custom field names (cf\_...) the other tools take.
- `freshdesk_list_email_configs`: List support email addresses. Support email addresses (email configs) with their ids, group and product.
- `freshdesk_list_time_entries`: List time entries. Time logged on tickets. Give ticket\_id for one ticket, or filter all entries by agent, company, billable and date.
- `freshdesk_list_satisfaction_ratings`: List CSAT ratings. Customer satisfaction survey results. Give ticket\_id for one ticket, or list all ratings since a date or for one customer. Each rating has agent\_id (the responder) and group\_id.
- `freshdesk_list_surveys`: List surveys. Satisfaction surveys with their questions and rating scales (to read rating values).
- `freshdesk_find_contacts`: Find contacts by name. Find contacts by the start of a name word ("joh" finds John Jonz; "hn" does not).
- `freshdesk_list_contact_fields`: List contact fields. Contact fields with names, types and choices, incl. custom fields.
- `freshdesk_get_current_agent`: Who am I. The agent that owns this API key: id, email, role, groups, ticket scope.
- `freshdesk_find_agents`: Find agents by name or email. Find agents by the start of a name or email word.
- `freshdesk_list_roles`: List roles. Agent roles (Agent, Supervisor, Admin ...) with ids for freshdesk\_create\_agent.
- `freshdesk_get_group`: Get group. One group with its agents, escalation and assignment settings.
- `freshdesk_find_companies`: Find companies by name. Find companies by the start of a name word ("acme" or "corp" finds Acme Corporation).
- `freshdesk_search_companies`: Search companies. Filter companies with the Freshdesk query language on domain, created\_at, updated\_at and custom company fields (names from freshdesk\_list\_company\_fields). The query is wrapped in double quotes for you. Examples: `domain:'acme.com'`, `created_at:>'2026-01-01'`. 30 per page, pages 1-10.
- `freshdesk_list_company_fields`: List company fields. Company fields with names, types and choices, incl. custom fields.
- `freshdesk_list_canned_response_folders`: List canned response folders. Folders of canned (saved) replies with counts.
- `freshdesk_list_canned_responses`: List canned responses in folder. The canned replies in one folder, with their full text.
- `freshdesk_get_canned_response`: Get canned response. One canned reply with its HTML text.
- `freshdesk_search_solution_articles`: Search knowledge base. Search knowledge-base (solution) articles by keyword.
- `freshdesk_list_solution_categories`: List knowledge base categories. Knowledge-base categories.
- `freshdesk_list_solution_folders`: List knowledge base folders. Folders in a knowledge-base category, or the subfolders of a folder.
- `freshdesk_list_solution_articles`: List knowledge base articles. Articles in a knowledge-base folder.
- `freshdesk_get_solution_article`: Get knowledge base article. One knowledge-base article with its full text.
- `freshdesk_list_products`: List products. Products (brands) with their ids.
- `freshdesk_list_sla_policies`: List SLA policies. SLA policies with response and resolution targets per priority.
- `freshdesk_list_business_hours`: List business hours. Business hours calendars with time zone and working hours.
- `freshdesk_support_report`: Support report: volume, backlog and response times. Ticket volume, backlog and response times for a date range (UTC, at most 92 days), computed here in ONE call: per agent (default; the ticket's current agent) or per group — tickets created, tickets first resolved in the period (stats.resolved\_at, whenever created; a reopened ticket keeps its first resolution), of the created ones still open, overdue (still open past due\_by) and first\_response\_escalated (fr\_escalated: Freshdesk escalated the first response as late), and the median first response and first resolution hours. Rows are sorted by overdue, then still open, then created. Spam never counts. Archived tickets are not in Freshdesk's ticket list, so they are not counted (an old period can show fewer tickets than the helpdesk). Reads the tickets updated since start\_date with their stats (oldest created first, pages of 100, at most 10 pages: Freshdesk limits ticket list calls per minute). complete is false when the read was cut by the page cap or by Freshdesk's rate limit (rate\_limited: true), or when pages overlapped (the list moved). start\_date filters by update time (tickets updated since then are read, oldest created first) and the read stops once it passes end\_date by creation time, so an earlier end\_date shortens the read; a later start\_date helps only when many older tickets were updated. Freshdesk: GET /agents, /groups, /tickets?include=stats. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (27)

- `freshdesk_create_ticket`: Create ticket. Create a ticket. `subject` and `description` (HTML) are required, plus a requester — provide at least one of `email`, `requester_id`, or `phone`. status: 2=Open, 3=Pending, 4=Resolved, 5=Closed. priority: 1=Low, 2=Medium, 3=High, 4=Urgent. source: 1=Email, 2=Portal, 3=Phone, 7=Chat, 9=Feedbackwidget, 10=Outbound email.
- `freshdesk_update_ticket`: Update ticket. Update fields on an existing ticket. Only provided fields are changed. status: 2=Open, 3=Pending, 4=Resolved, 5=Closed. priority: 1=Low, 2=Medium, 3=High, 4=Urgent.
- `freshdesk_reply_ticket`: Reply to ticket. Add a public reply to a ticket (sent to the requester).
- `freshdesk_add_note`: Add note to ticket. Add a note to a ticket. Notes are internal (private) by default; set `private: false` for a public note.
- `freshdesk_create_contact`: Create contact. Create a contact. `name` is required.
- `freshdesk_update_contact`: Update contact. Update fields on an existing contact. Only provided fields are changed.
- `freshdesk_create_company`: Create company. Create a company. `name` is required.
- `freshdesk_bulk_update_tickets`: Update many tickets. Set the same properties on 2 to 100 tickets in one request (status, priority, type, group, agent, source, product), and optionally add the same public reply to each (a Pro+ action). For one ticket use freshdesk\_update\_ticket. Freshdesk runs it as a background job: the reply has a job\_id; check it with freshdesk\_get\_job. Freshdesk REST: POST /tickets/bulk\_update. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).
- `freshdesk_forward_ticket`: Forward ticket by email. Forward a ticket to external email addresses (sends an email).
- `freshdesk_merge_tickets`: Merge tickets. Merge duplicate tickets into one primary ticket. The secondary tickets get closed and their conversations move to the primary ticket. This cannot be undone.
- `freshdesk_delete_ticket`: Delete ticket (to trash). Move a ticket to the trash. freshdesk\_restore\_ticket brings it back (list trashed tickets with freshdesk\_list\_tickets filter=deleted).
- `freshdesk_restore_ticket`: Restore deleted ticket. Restore a ticket from the trash.
- `freshdesk_create_outbound_email`: Send outbound email (new ticket). Start a new conversation by email: creates an outbound ticket and emails the contact (a new contact is created for an unknown address). By default the ticket is Closed and assigned to you; subject and description cannot be edited later. email\_config\_id comes from freshdesk\_list\_email\_configs.
- `freshdesk_update_note`: Edit ticket note. Change the text of a note (public or private) on a ticket. Replies sent to customers cannot be edited. Conversation ids come from freshdesk\_list\_ticket\_conversations.
- `freshdesk_create_time_entry`: Log time on ticket. Log time on a ticket. Give time\_spent (hh:mm) for finished work; without time\_spent a timer starts. One agent can run only one timer.
- `freshdesk_update_time_entry`: Update time entry. Change a time entry: time spent, note, billable, agent or date.
- `freshdesk_toggle_timer`: Start or stop timer. Start a stopped timer or stop a running one on a time entry.
- `freshdesk_create_agent`: Create agent. Invite a new agent (admin only; may use a paid seat).
- `freshdesk_update_agent`: Update agent. Change an agent's ticket scope, groups, roles, skills, signature, language or time zone (admin only). Name, phone and job title cannot change through the API. Arrays replace the list.
- `freshdesk_create_group`: Create group. Create an agent group (admin only).
- `freshdesk_update_group`: Update group. Rename a group or change its agents and escalation (admin only). agent\_ids replaces the member list.
- `freshdesk_update_company`: Update company. Change a company's name, domains, description, note, health score, account tier, renewal date, industry or custom fields. domains REPLACES the list (\[\] removes all).
- `freshdesk_create_canned_response`: Create canned response. Save a reusable reply.
- `freshdesk_create_solution_category`: Create knowledge base category. Create a knowledge-base category.
- `freshdesk_create_solution_folder`: Create knowledge base folder. Create a folder in a knowledge-base category. visibility: 1 all users, 2 logged-in users, 3 agents, 4 selected companies, 5 bots, 6 selected contact segments, 7 selected company segments.
- `freshdesk_create_solution_article`: Create knowledge base article. Write a new knowledge-base article in a folder, as a draft (status 1) or published (status 2).
- `freshdesk_update_solution_article`: Update knowledge base article. Edit a knowledge-base article: title, text, status (1 draft, 2 published), tags, author. tags replaces the list.

### Your UsefulAPI plan (4)

- `freshdesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freshdesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Freshdesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freshdesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Freshdesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freshdesk_cancel_subscription`: Cancel the paid plan. Cancel every paid Freshdesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freshdesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Freshdesk in Claude or ChatGPT?

Find open, urgent or unassigned tickets. Reply to a ticket or add an internal note. Update many tickets at once. Answer from the knowledge base and canned responses. Write or update a knowledge base article. Log time and read satisfaction ratings. See [what you can do](https://usefulapi.io/freshdesk/#uses) for the details.

### Is this an official Freshdesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Freshdesk. The server calls the Freshdesk API with your own Freshdesk access, so it sees only the data that your account can see.

### How do I connect Freshdesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Freshdesk by UsefulAPI** and the URL `https://freshdesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Freshdesk domain** and **Freshdesk API key**. Then turn on **Freshdesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freshdesk https://freshdesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freshdesk/#connect).

### How do I connect Freshdesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Freshdesk by UsefulAPI** and the URL `https://freshdesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Freshdesk domain** and **Freshdesk API key**. Then install **Freshdesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Freshdesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Freshdesk domain** and **Freshdesk API key**. See [Before you connect](https://usefulapi.io/freshdesk/#setup) for where to find them.

### Do I put my Freshdesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freshdesk domain** and **Freshdesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Freshdesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Freshdesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Freshdesk.

### Can the AI change my Freshdesk data?

Yes, if you approve it. 27 of the 66 Freshdesk tools can create or change data. The other 39 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freshdesk_usage_status` is free). They do not change the limits of the Freshdesk API, which still apply. Each subscription covers this Freshdesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freshdesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freshdesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freshdesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Freshdesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freshdesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Freshdesk MCP server page](https://usefulapi.io/freshdesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
