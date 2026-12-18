# HappyFox MCP server

> Triage HappyFox tickets, contacts and KB articles, run reports, and reply or add private notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HappyFox).

- Server URL: https://happyfox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/happyfox/

## Connect HappyFox to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HappyFox by UsefulAPI, URL https://happyfox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HappyFox%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhappyfox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http happyfox https://happyfox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install happyfox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HappyFox by UsefulAPI' https://happyfox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add happyfox --url https://happyfox.usefulapi.io/mcp`, then `codex mcp login happyfox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HappyFox by UsefulAPI, URL https://happyfox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HappyFox by UsefulAPI, URL https://happyfox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://happyfox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Help-desk subdomain**, **Region**, **API key** and **Auth code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your subdomain is the first part of your help-desk address, e.g. `acme` for `acme.happyfox.com` (EU accounts use `.happyfox.net`). Create the key in HappyFox under **Manage → Integrations → API → Create API key** (older accounts: **Apps → Goodies → API**), then use its **see auth code** action to copy the auth code.

## Example requests

- Which tickets are still open and what priority is each?
- Show me the full conversation on ticket 1042.
- Which saved reports do I have, and what are their summary counts?
- Add a private note to my latest ticket saying I'm waiting on the vendor.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HappyFox server only.

## Tools (27)

### Read only (16)

- `happyfox_list_tickets`: List or search tickets. List tickets, newest activity first, with optional filters and HappyFox's search syntax. Paginated (page\_info + data). Search `q` examples: `status:"New","In Progress"`, `priority:"High"`, `assignee:none`, `tag:"billing"`, `contact:"jane@example.com"`, `unresponded:true`, `breached:true`, `duedate:overdue`, `created-after:"2026/01/31"`, `last-modified-on-or-after:"2026/09/01"`, `"Custom Field":"value"`. Separate several filters with a space.
- `happyfox_get_ticket`: Get one ticket. Fetch a ticket with its full conversation: status, priority, category, contact, assignee, custom fields, SLA breaches and every update (messages, private notes, property changes, attachment links that expire in 5 minutes).
- `happyfox_list_contacts`: List or search contacts. List contacts (customers), paginated, or search them. Search `q` fields: name, email, phone (digits only, no +), updated\_since, created\_since — e.g. `name:adam email:adam@example.com` (space-separated, all must match).
- `happyfox_get_contact`: Get one contact. Fetch a contact by id or by email address — phones, contact groups, ticket counts and custom fields. HappyFox: GET /api/1.1/json/user/\<id or email\>/.
- `happyfox_list_contact_groups`: List contact groups. List contact groups (typically customer companies) with their tagged email domains.
- `happyfox_get_contact_group`: Get one contact group. Fetch a contact group and its member contacts.
- `happyfox_list_categories`: List categories. List ticket categories (queues) with their ids — needed to create a ticket or filter tickets.
- `happyfox_list_staff`: List agents. List agents (staff) with their ids, roles, categories and active flag — the `staff` id every reply/note needs, and assignee ids.
- `happyfox_list_statuses`: List statuses. List ticket statuses with ids and behaviour (pending / completed) — ids used to change a ticket's status.
- `happyfox_list_priorities`: List priorities. List ticket priorities with ids — ids used to set a ticket's priority.
- `happyfox_list_ticket_custom_fields`: List ticket custom fields. List ticket custom fields: id, type, choices (with choice ids), required flags and categories. Use the ids as t-cf-\<id\>.
- `happyfox_list_contact_custom_fields`: List contact custom fields. List contact custom fields: id, type, choices and required flag. Use the ids as c-cf-\<id\>.
- `happyfox_list_reports`: List reports. List the saved reports (id, name, description) from the Reports module.
- `happyfox_get_report_summary`: Get a report summary. Summary counts for a saved report: ticket, completed, assigned, pending and unassigned counts.
- `happyfox_get_report_tabular_data`: Get a report's ticket rows. The tabular view of a saved report — one row per ticket (display\_id, subject, status, assignee, due date), paginated.
- `happyfox_list_kb_articles`: Export knowledge-base articles. Export the knowledge base: external (customer-facing) articles by default, or internal (agent-only) articles.

### Changes data (7)

- `happyfox_create_ticket`: Create a ticket. Open a new ticket on behalf of a contact (created if the email is new). Needs a category id (a public category), a subject and a message in `text` or `html`.
- `happyfox_add_staff_reply`: Reply to a ticket as an agent. Add an agent reply to a ticket and/or change its status, priority, assignee, due date or tags. The contact is emailed ONLY if update\_customer is true (HappyFox default: false). With no message it just updates properties. Moving to a completed status may require the category's compulsory custom fields.
- `happyfox_add_private_note`: Add a private note to a ticket. Add an internal note (never sent to the contact), optionally alerting agents and changing status, priority, assignee, due date or tags.
- `happyfox_update_ticket_tags`: Add or remove ticket tags. Add and/or remove tags on a ticket without touching anything else.
- `happyfox_update_ticket_custom_fields`: Edit a ticket's custom fields. Set ticket custom-field values (t-cf-\<id\>, ids from happyfox\_list\_ticket\_custom\_fields).
- `happyfox_create_contact`: Create a contact. Create a contact. HappyFox treats this as create-or-edit keyed on email: if the email already exists that contact is updated, and any contact custom field NOT passed is reset — use happyfox\_update\_contact to edit an existing contact.
- `happyfox_update_contact`: Edit a contact. Edit an existing contact's name, email or contact custom fields (c-cf-\<id\>). Phone numbers are edited via happyfox\_create\_contact with the phone id.

### Your UsefulAPI plan (4)

- `happyfox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `happyfox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HappyFox tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `happyfox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HappyFox (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `happyfox_cancel_subscription`: Cancel the paid plan. Cancel every paid HappyFox subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run happyfox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HappyFox in Claude or ChatGPT?

Find open tickets by status, priority or assignee. Read a ticket with its full conversation. Check saved reports. Look up a customer and their company. Reply, add a private note or update a ticket. See [what you can do](https://usefulapi.io/happyfox/#uses) for the details.

### Is this an official HappyFox product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HappyFox. The server calls the HappyFox API with your own HappyFox access, so it sees only the data that your account can see.

### How do I connect HappyFox to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HappyFox by UsefulAPI** and the URL `https://happyfox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Help-desk subdomain**, **Region**, **API key** and **Auth code**. Then turn on **HappyFox by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http happyfox https://happyfox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/happyfox/#connect).

### How do I connect HappyFox to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HappyFox by UsefulAPI** and the URL `https://happyfox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Help-desk subdomain**, **Region**, **API key** and **Auth code**. Then install **HappyFox by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HappyFox MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Help-desk subdomain**, **Region**, **API key** and **Auth code**. See [Before you connect](https://usefulapi.io/happyfox/#setup) for where to find them.

### Do I put my HappyFox key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Help-desk subdomain**, **Region**, **API key** and **Auth code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HappyFox credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HappyFox API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HappyFox.

### Can the AI change my HappyFox data?

Yes, if you approve it. 7 of the 23 HappyFox tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`happyfox_usage_status` is free). They do not change the limits of the HappyFox API, which still apply. Each subscription covers this HappyFox server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `happyfox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `happyfox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `happyfox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HappyFox tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `happyfox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HappyFox MCP server page](https://usefulapi.io/happyfox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
