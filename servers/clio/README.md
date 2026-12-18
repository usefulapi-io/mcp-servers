# Clio MCP server

> Read Clio matters, contacts, time, tasks, calendar and bills; add matters, time entries, notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clio).

- Server URL: https://clio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clio/

## Connect Clio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clio by UsefulAPI, URL https://clio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clio https://clio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clio by UsefulAPI' https://clio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clio --url https://clio.usefulapi.io/mcp`, then `codex mcp login clio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clio by UsefulAPI, URL https://clio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clio by UsefulAPI, URL https://clio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Clio account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your firm's matters, contacts, time and expense entries, tasks, calendar, bills, document details (names and metadata, never file contents), notes, logged phone calls and emails, and custom fields. It can create contacts, matters, time entries, tasks, notes, calendar entries, document folders and document comments, log a phone call or email (it never sends one) and update tasks when you ask it to; it never deletes anything, changes a bill or touches payments or trust accounts. It can do only what your Clio user is allowed to do. This server is for Clio accounts in the US region. You can revoke access any time in Clio.

## Example requests

- Which of my matters are open, and who is the responsible attorney on each?
- What tasks are due this week across the firm?
- Show unbilled time for the Smith matter and which bills are overdue.
- Add a note to the Jones matter: spoke with the client, filing due Friday.
- Log my call with Jane Smith on the Smith matter: we discussed the settlement offer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clio server only.

## Tools (27)

### Read only (15)

- `clio_who_am_i`: Who am I. Fetch the Clio user this access token belongs to — name, email, subscription type, time zone and default\_calendar\_id (needed to create calendar entries). A cheap way to confirm the token and region are right.
- `clio_list_users`: List users. List the firm's Clio users (attorneys and staff) — use their ids for responsible attorneys, time entries and task assignees.
- `clio_list_matters`: List matters. Search and list matters (the firm's cases) with their client, practice area, responsible attorney and status. `query` wildcard-matches matter number or description and the client's name; custom\_field\_id + custom\_field\_value filter by one of the firm's custom fields (e.g. a court case number).
- `clio_get_matter`: Get one matter. Fetch a single matter by id, with its client, practice area, stage, attorneys and custom field values (field\_name + value; a picklist value is an option id, see clio\_list\_custom\_fields).
- `clio_list_contacts`: List contacts. Search and list contacts — clients, prospective clients, companies, opposing parties and co-counsel. `query` wildcard-matches name, email, phone, address and more; custom\_field\_id + custom\_field\_value filter by one of the firm's custom fields.
- `clio_get_contact`: Get one contact. Fetch a single contact by id with all email addresses, phone numbers, postal addresses, web sites and custom field values (field\_name + value; a picklist value is an option id, see clio\_list\_custom\_fields).
- `clio_list_activities`: List activities (time and expenses). List activities — time entries, expense entries and fixed fees — with hours, rate, total and billing status. Filter by matter, user, type, status or date range. `quantity` is in seconds; `quantity_in_hours` is hours.
- `clio_list_tasks`: List tasks. List tasks with status, priority, due date, matter and assignee. Filter by matter, assignee, status, priority or a due-date range — e.g. what is due this week.
- `clio_list_calendar_entries`: List calendar entries. List calendar entries (hearings, meetings, deadlines) in a time window, optionally for one matter or calendar. Set expanded=true to get each occurrence of recurring events.
- `clio_list_bills`: List bills. List bills (invoices) with state, totals, amount due and dates. Filter by client, matter, state, overdue, or issue/due date.
- `clio_get_bill`: Get one bill. Fetch a single bill by id with its state, totals, balance, client and matters.
- `clio_list_documents`: List documents. List documents (metadata only: name, file name, type, size, category, dates) for a matter, a contact or a folder, or search them by name.
- `clio_list_notes`: List notes. List notes on a matter or a contact, with subject, body, date and author. Clio requires type; narrow to one matter or contact with matter\_id or contact\_id.
- `clio_list_custom_fields`: List custom fields. List the firm's custom fields for matters or contacts — name, type, whether required, and the options of picklist fields (option id + text). Use the ids to filter clio\_list\_matters / clio\_list\_contacts and to read the values that clio\_get\_matter / clio\_get\_contact return.
- `clio_list_communications`: List communications. List logged communications — phone calls and emails recorded on matters — with subject, body, date, senders and receivers. Filter by matter, contact, user, type or date range, or search subject and body.

### Changes data (8)

- `clio_create_contact`: Create a contact. WRITE: Create a contact — a person (give first\_name and/or last\_name) or a company (give name) — optionally with an email address and phone number.
- `clio_create_matter`: Create a matter. WRITE: Open a new matter for an existing client contact. Requires the client's contact id and a description.
- `clio_create_time_entry`: Record a time entry. WRITE: Record billable (or non-billable) time on a matter. Give hours as a decimal (1.5 = 90 minutes); it is sent to Clio as seconds. If price (hourly rate) is omitted Clio applies the firm's rate hierarchy; if user\_id is omitted it records for the token's user. Clio: POST /activities.json with type TimeEntry.
- `clio_create_task`: Create a task. WRITE: Create a task and assign it to a firm user or a contact, optionally on a matter with a due date and priority.
- `clio_update_task`: Update a task. WRITE: Update a task — mark it complete, change its status, due date, priority, name or description, or reassign it. Only the fields given are changed.
- `clio_create_note`: Create a note. WRITE: Add a note to a matter (type Matter + matter\_id) or to a contact (type Contact + contact\_id).
- `clio_log_communication`: Log a phone call or email. WRITE: Record a phone call or an email on Clio's communication log, optionally on a matter, with who it was from and to. This only records it: Clio sends nothing. To bill the time, also use clio\_create\_time\_entry.
- `clio_create_calendar_entry`: Create a calendar entry. WRITE: Put an event on a Clio calendar — a hearing, meeting or deadline — optionally linked to a matter. calendar\_id is the calendar to put it on (the token user's own is default\_calendar\_id from clio\_who\_am\_i).

### Your UsefulAPI plan (4)

- `clio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clio_cancel_subscription`: Cancel the paid plan. Cancel every paid Clio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clio in Claude or ChatGPT?

List open matters with the responsible attorney. Check unbilled time and overdue bills. Find tasks, or create and update them. Record time on a matter. Add matter or contact notes, or log calls and emails. Open a new matter for a client. See [what you can do](https://usefulapi.io/clio/#uses) for the details.

### Is this an official Clio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clio. The server calls the Clio API with your own Clio access, so it sees only the data that your account can see.

### How do I connect Clio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clio by UsefulAPI** and the URL `https://clio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Clio** login page: sign in and approve the access. Then turn on **Clio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clio https://clio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clio/#connect).

### How do I connect Clio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clio by UsefulAPI** and the URL `https://clio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Clio** login page: sign in and approve the access. Then install **Clio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Clio account. You sign in to Clio and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Clio account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Clio at any time.

### Can the AI change my Clio data?

Yes, if you approve it. 8 of the 23 Clio tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clio_usage_status` is free). They do not change the limits of the Clio API, which still apply. Each subscription covers this Clio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clio MCP server page](https://usefulapi.io/clio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
