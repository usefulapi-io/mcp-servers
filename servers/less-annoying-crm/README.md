# Less Annoying CRM MCP server

> Read and write Less Annoying CRM contacts, notes, tasks, events, pipelines and groups. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Less Annoying CRM).

- Server URL: https://less-annoying-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/less-annoying-crm/

## Connect Less Annoying CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Less Annoying CRM by UsefulAPI, URL https://less-annoying-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Less%20Annoying%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fless-annoying-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http less-annoying-crm https://less-annoying-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install less-annoying-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Less Annoying CRM by UsefulAPI' https://less-annoying-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add less-annoying-crm --url https://less-annoying-crm.usefulapi.io/mcp`, then `codex mcp login less-annoying-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Less Annoying CRM by UsefulAPI, URL https://less-annoying-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Less Annoying CRM by UsefulAPI, URL https://less-annoying-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://less-annoying-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Less Annoying CRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Less Annoying CRM → **Settings → Programmer API**. The key's read/create/edit permissions apply, and API access requires a paid plan (or trial). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which tasks are due this week and haven't been completed yet?
- Show me all the deals currently in my sales pipeline by stage.
- Find Acme Ltd and show me their latest notes.
- Add a note to Jane Smith saying we sent the revised quote today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Less Annoying CRM server only.

## Tools (29)

### Read only (15)

- `lacrm_get_user`: Get the current user. Return the user who owns this API key — UserId, name, email and timezone. A cheap way to confirm the key works, and the UserId to use for AssignedTo. LACRM: GetUser.
- `lacrm_list_users`: List users. List the users on the account that you can see (admins see all), with their UserIds — needed to assign contacts, tasks or filter by owner. LACRM: GetUsers.
- `lacrm_search_contacts`: Search contacts and companies. Search or list visible contacts and companies, up to 15 per page. For more results, advance page while HasMoreResults is true. Use \_continue\_with when the response provides it. LACRM: GetContacts.
- `lacrm_get_contact`: Get a contact or company. Fetch one contact or company record with all its fields (emails, phones, addresses, custom fields, owner). LACRM: GetContact.
- `lacrm_list_notes`: List notes. List notes, newest first by default — across the whole CRM, or for one contact. Filter by date range and author. LACRM: GetNotes.
- `lacrm_list_tasks`: List tasks. List tasks due in a date range, optionally only incomplete/complete, for given users. If contact\_id is given, ALL of that contact's tasks are returned regardless of dates or status. LACRM: GetTasks.
- `lacrm_list_events`: List calendar events. List calendar events in a date range, filterable by user or calendar. If contact\_id is given, all events attached to that contact are returned and other filters are ignored. LACRM: GetEvents.
- `lacrm_list_pipelines`: List pipelines. List the account's pipelines (e.g. Sales Leads) with their statuses (StatusId, Name, IsActive) and optionally their custom fields. This is the setup, not the items — use lacrm\_list\_pipeline\_items for those. LACRM: GetPipelines.
- `lacrm_list_pipeline_items`: List pipeline items. List the items in one pipeline (deals, leads...), optionally only in given statuses or for given users. An empty status filter returns items in all ACTIVE statuses. LACRM: GetPipelineItems.
- `lacrm_get_contact_pipeline_items`: Get a contact's pipeline items. All pipeline items attached to one contact or company, grouped by pipeline. LACRM: GetPipelineItemsAttachedToContact.
- `lacrm_pipeline_report`: Pipeline report. The pipeline at a glance, computed here in ONE call from the pipeline setup, every pipeline item and the open tasks: per status (pipeline order, also empty and closed statuses) and per contact owner, the items, their value, items not updated for stale\_after\_days, items whose contact has no open task (no next step), average days open; plus the items to act on (stale or without an open task), most idle first, with the last note. Totals count active statuses only. Value: the custom field value\_field, else the pipeline's first Currency field (LACRM items have no built-in amount); items without it count in items\_without\_value. Reads at most 10,000 items per pipeline and 10,000 open tasks; complete is false when there were more. LACRM: GetPipelines, GetUsers, GetPipelineItems, GetTasks (Incomplete). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `lacrm_list_groups`: List groups. List the contact groups you can see (GroupId, Name, Sharing, Color), optionally with member counts. LACRM: GetGroups.
- `lacrm_list_contacts_in_group`: List contacts in a group. List the contacts that are members of one group. Identify the group by group\_id (preferred) or group\_name — not both. LACRM: GetContactsInGroup.
- `lacrm_get_contact_groups`: Get a contact's groups. List the groups one contact or company belongs to. LACRM: GetGroupsAttachedToContact.
- `lacrm_list_custom_fields`: List custom fields. List the account's field definitions (name, type, options) for contacts, companies or pipelines — use the Name values as keys in custom\_fields when creating/editing contacts. LACRM: GetCustomFields.

### Changes data (10)

- `lacrm_create_contact`: Create a contact or company. Create a new contact (person) or company record. For a person, company\_name links them to that company (creating it if needed). Company names must be unique. If assigned\_to is omitted, the record is assigned to the API key's own user (one extra GetUser call). Returns { ContactId }. LACRM: CreateContact.
- `lacrm_edit_contact`: Edit a contact or company. Update fields on an existing contact or company. Only the fields you pass change; omitted fields are left alone. Multi-value fields (email, phone, address, website) are REPLACED by the list you pass. Set is\_company=true when renaming a company. LACRM: EditContact.
- `lacrm_create_note`: Add a note to a contact. Attach a plain-text note to a contact or company's history (newlines kept, HTML/markdown escaped). Returns { NoteId }. LACRM: CreateNote.
- `lacrm_create_task`: Create a task. Create a to-do on a user's task list (date only, no time — use lacrm\_create\_event for timed things). Optionally attach it to a contact. Returns { TaskId }. LACRM: CreateTask.
- `lacrm_edit_task`: Edit or complete a task. Update a task — including marking it complete (is\_complete=true) or re-opening it (false). Only passed fields change. LACRM: EditTask.
- `lacrm_create_event`: Schedule a calendar event. Create a timed (or all-day) event on your calendar, optionally with contacts/users as attendees. The timezone of start\_date becomes the event's timezone. Returns { EventId }. LACRM: CreateEvent.
- `lacrm_create_pipeline_item`: Add a contact to a pipeline. Create a pipeline item (deal, lead...) on a contact in a given pipeline and status, with an optional note. Returns { PipelineItemId }. LACRM: CreatePipelineItem.
- `lacrm_update_pipeline_item`: Move or annotate a pipeline item. Move a pipeline item to another status (e.g. Prospect → Won) and/or add a note to its history. LACRM: EditPipelineItem.
- `lacrm_add_contact_to_group`: Add a contact to a group. Add a contact or company to a group (creates a group membership). Identify the group by group\_id (preferred) or group\_name — not both. LACRM: CreateGroupMembership.
- `lacrm_bulk_add_contacts_to_group`: Add many contacts to a group. Add 2 to 25 contacts or companies to one group in one call (a Pro+ action). Give group\_id from lacrm\_list\_groups and the ContactIds from lacrm\_search\_contacts. For one contact use lacrm\_add\_contact\_to\_group. The reply lists the contacts added, refused and not attempted. LACRM: CreateGroupMembership per contact. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).

### Your UsefulAPI plan (4)

- `lacrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lacrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Less Annoying CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lacrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Less Annoying CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lacrm_cancel_subscription`: Cancel the paid plan. Cancel every paid Less Annoying CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lacrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Less Annoying CRM in Claude or ChatGPT?

Find a contact or company with its latest notes. See the tasks due in a date range. Review the deals in a pipeline by status. Add a note, task or event to a contact. Add or edit a contact, move a deal or complete a task. Add a contact to a pipeline or a group. See [what you can do](https://usefulapi.io/less-annoying-crm/#uses) for the details.

### Is this an official Less Annoying CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Less Annoying CRM. The server calls the Less Annoying CRM API with your own Less Annoying CRM access, so it sees only the data that your account can see.

### How do I connect Less Annoying CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Less Annoying CRM by UsefulAPI** and the URL `https://less-annoying-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Less Annoying CRM API key**. Then turn on **Less Annoying CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http less-annoying-crm https://less-annoying-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/less-annoying-crm/#connect).

### How do I connect Less Annoying CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Less Annoying CRM by UsefulAPI** and the URL `https://less-annoying-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Less Annoying CRM API key**. Then install **Less Annoying CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Less Annoying CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Less Annoying CRM API key**. See [Before you connect](https://usefulapi.io/less-annoying-crm/#setup) for where to find it.

### Do I put my Less Annoying CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Less Annoying CRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Less Annoying CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Less Annoying CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Less Annoying CRM.

### Can the AI change my Less Annoying CRM data?

Yes, if you approve it. 10 of the 25 Less Annoying CRM tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lacrm_usage_status` is free). They do not change the limits of the Less Annoying CRM API, which still apply. Each subscription covers this Less Annoying CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lacrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lacrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lacrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Less Annoying CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lacrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Less Annoying CRM MCP server page](https://usefulapi.io/less-annoying-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
