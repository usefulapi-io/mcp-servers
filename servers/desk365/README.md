# Desk365 MCP server

> Read Desk365 tickets, conversations, contacts, companies, time entries and knowledge articles. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Desk365).

- Server URL: https://desk365.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/desk365/

## Connect Desk365 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Desk365 by UsefulAPI, URL https://desk365.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Desk365%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdesk365.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http desk365 https://desk365.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install desk365@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Desk365 by UsefulAPI' https://desk365.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add desk365 --url https://desk365.usefulapi.io/mcp`, then `codex mcp login desk365`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Desk365 by UsefulAPI, URL https://desk365.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Desk365 by UsefulAPI, URL https://desk365.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://desk365.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Desk365 subdomain** and **Desk365 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before **.desk365.io** in your helpdesk address. Find the API key in Desk365 → **Settings → Integrations → API** (the API is part of the Standard, Plus and Premium plans). This hosted connection reads helpdesk records and can update a ticket's status after confirmation; status changes may trigger helpdesk notifications and automations. It can also send a public agent reply after preview and explicit confirmation; replies email the ticket contact and the approved recipients. Requested ticket conversations (including private notes), contact and company details, time entries and knowledge-base records pass to your chosen AI client and its LLM provider. Connect only records you are authorized to share. Regenerate or revoke the key in Desk365 to stop vendor access. Billing follows this helpdesk subdomain; rotating its key keeps that identity.

## Example requests

- Which tickets are still open and unassigned right now?
- Show me the urgent tickets from this week and who is working on them.
- Summarise the conversation on ticket 1042.
- Which contacts at Contoso have open tickets, and how many hours did we log for them this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per helpdesk subdomain, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per helpdesk subdomain, 100,000 tool calls / month
- Max: $95/mo · $950/yr per helpdesk subdomain, 1,000,000 tool calls / month

Each paid plan covers this Desk365 server only.

## Tools (20)

### Read only (14)

- `desk365_reply_operation_status`: Check reply operation. Read the stored state and reply ID of a previous send operation. Does not send or retry any email. If uncertain, reconcile the original attempt in Desk365; do not create a new operation ID to blindly retry it.
- `desk365_list_tickets`: List tickets. List helpdesk tickets, newest first by default, with subject, status, priority (1 Low, 5 Medium, 10 High, 20 Urgent), source, assignee, group, category, contact, company, SLA and dates. Filter by status, priority, type, group, assignee, category, contact, company or source. Use "--" in a list to match unassigned/empty. Descriptions are left out unless include\_description is set.
- `desk365_search_tickets`: Search tickets. Full-text search over tickets, most relevant first. Searches subject and ticket number by default; widen it with search\_in (description, replies and notes, attachment names, custom fields, contacts and companies, archived tickets). Double quotes around a phrase match it exactly; \*text\* matches inside words.
- `desk365_get_ticket`: Get ticket. Everything on one ticket by its number: subject, description, status, priority, source, assignee, group, category, contact, company, SLA, due date, response/resolution durations (minutes), custom fields, watchers.
- `desk365_get_ticket_conversations`: Get ticket conversation. The conversation on a ticket: customer replies, agent replies, private and public notes and forwarded messages, each with sender, recipients, HTML and plain-text body, attachment details and time. The original description is not included (it is on desk365\_get\_ticket).
- `desk365_list_contacts`: List contacts. List contacts (customers/requesters), 30 per call, sorted by name by default, optionally only those of one company.
- `desk365_get_contact`: Get contact. One contact by primary email (or, if the primary is not known, a secondary email): name, title, phones, company, departments, custom fields.
- `desk365_list_companies`: List companies. List companies (customer organisations), 30 per call, sorted by name.
- `desk365_get_company`: Get company. One company by exact name: description, phone, address, SLA, domains, departments, custom fields.
- `desk365_list_time_entries`: List time entries. List logged time entries (ticket, agent, minutes, billable, note), filtered by ticket, agent, company, billable flag, running timers or date ranges.
- `desk365_get_time_entry`: Get time entry. One time entry by id.
- `desk365_list_survey_ratings`: List survey ratings. Customer satisfaction survey ratings (type 1 CSAT, 2 five-star, 3 NPS), oldest reply first, 30 per call.
- `desk365_list_kb_articles`: List knowledge base articles. The titles of all live knowledge base articles. Open one with desk365\_get\_kb\_article.
- `desk365_get_kb_article`: Get knowledge base article. A live knowledge base article by its exact title: HTML and plain-text content, category, folder, author, views, likes and status (0 unpublished, 1 published).

### Changes data (2)

- `desk365_add_ticket_reply`: Preview or send a ticket reply. WRITE: preview a public agent reply, optionally appending signature\_html. With confirm:true and the approved preview\_hash, SENDS AN EMAIL to the ticket contact and explicit CC/BCC recipients. Supply an explicit sender and agent. Reuse operation\_id for status/retries; uncertain attempts are never replayed. Confirmed sends require hosted persistent operation storage.
- `desk365_set_ticket_status`: Set ticket status. WRITE: change only a ticket's status by its ticket number, including closing or resolving it. Supply the exact status name configured in the helpdesk (for example Resolved or Closed); no priority, assignee or other fields are changed. Desk365 may run status automations and send notifications. Pass confirm=true after the user approved the ticket and destination status. PUT /v3/tickets/update?ticket\_number=... with only {status}.

### Your UsefulAPI plan (4)

- `desk365_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `desk365_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Desk365 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `desk365_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Desk365 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `desk365_cancel_subscription`: Cancel the paid plan. Cancel every paid Desk365 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run desk365\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Desk365 in Claude or ChatGPT?

Review urgent or unassigned tickets. Read a ticket’s conversation. Look up a customer’s company. Review logged support time. Find a knowledge-base article. See [what you can do](https://usefulapi.io/desk365/#uses) for the details.

### Is this an official Desk365 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Desk365. The server calls the Desk365 API with your own Desk365 access, so it sees only the data that your account can see.

### How do I connect Desk365 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Desk365 by UsefulAPI** and the URL `https://desk365.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Desk365 subdomain** and **Desk365 API key**. Then turn on **Desk365 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http desk365 https://desk365.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/desk365/#connect).

### How do I connect Desk365 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Desk365 by UsefulAPI** and the URL `https://desk365.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Desk365 subdomain** and **Desk365 API key**. Then install **Desk365 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Desk365 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Desk365 subdomain** and **Desk365 API key**. See [Before you connect](https://usefulapi.io/desk365/#setup) for where to find them.

### Do I put my Desk365 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Desk365 subdomain** and **Desk365 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Desk365 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Desk365 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Desk365.

### Can the AI change my Desk365 data?

Yes, if you approve it. 2 of the 16 Desk365 tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`desk365_usage_status` is free). They do not change the limits of the Desk365 API, which still apply. Each subscription covers this Desk365 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `desk365_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `desk365_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `desk365_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Desk365 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `desk365_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Desk365 MCP server page](https://usefulapi.io/desk365/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
