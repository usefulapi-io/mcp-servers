# Kommo MCP server

> List leads, contacts, companies and tasks; create and update leads in Kommo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kommo).

- Server URL: https://kommo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kommo/

## Connect Kommo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kommo by UsefulAPI, URL https://kommo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kommo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkommo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kommo https://kommo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kommo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kommo by UsefulAPI' https://kommo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kommo --url https://kommo.usefulapi.io/mcp`, then `codex mcp login kommo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kommo by UsefulAPI, URL https://kommo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kommo by UsefulAPI, URL https://kommo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kommo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kommo account subdomain** and **Kommo long-lived token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Kommo → **Settings → Integrations**: open a private integration, then **Keys and scopes** → **Generate long-lived token**. Only an account administrator can create it. The contact, company and task writes also need edit rights for Contacts, Companies and Tasks on that integration; reading chat messages needs **External chat history** and sending them **Sending to external chats** (the integration's **Allow access** settings; a new token after a change). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which open deals are in our sales pipeline, and what is the total value by stage?
- Show the contacts and companies that were updated this week.
- List my open tasks for today.
- Move the lead 'Acme renewal' to the Won stage and set its value to 4500.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kommo server only.

## Tools (90)

### Read only (33)

- `kommo_get_account`: Get account. Get the Kommo account: id, subdomain, country, currency and the current user id. Good first call to confirm the connection.
- `kommo_list_pipelines`: List pipelines. List the lead pipelines with their stages (status ids, names, sort order). Use it to find the pipeline\_id and status\_id values for lead filters and writes. Returns 25 pipelines per call by default: pass offset = next\_offset to get the rest. GET /api/v4/leads/pipelines (paged in our code: Kommo returns the whole list in one response).
- `kommo_list_users`: List users. List the users of the account with their ids, names, emails, groups, roles and rights. Use it to find responsible\_user\_id values. active\_only drops users that are switched off (on this page).
- `kommo_list_custom_fields`: List custom fields. List the custom fields of leads, contacts or companies (ids, names, types, enum options). Use it to find field ids before writing values.
- `kommo_list_leads`: List leads. List or search deals (leads) with price, stage, pipeline, responsible user, timestamps, tags and custom field values. Filter by text (name, phone, email), pipeline, stage (142 = won, 143 = lost), owner, author, value, and the create, update, close or next-task windows. Dates: Unix seconds, YYYY-MM-DD (account timezone) or RFC 3339. Rows are compact by default (no \_links; each custom field as field\_id, field\_name and its values, with enum\_code where Kommo labels a value); detail "full" returns the Kommo rows (field codes, types, enum ids). Compact rows list each lead's contacts with their name, phones and emails (one extra contacts read per page), so no kommo\_get\_contact call is needed for them; pass contacts false to leave the contacts out. One request per call.
- `kommo_get_lead`: Get lead. Get one lead by id, with optional embedded data (contacts, loss\_reason, source).
- `kommo_list_contacts`: List contacts. List contacts (people) with their names, custom fields (email, phone) and responsible user, or get up to 25 contacts by id in ONE request (ids, e.g. the contact ids of a page of leads). One request per call.
- `kommo_get_contact`: Get contact. Get one contact by id, with optional embedded data (leads, companies). Not needed for the contacts on lead rows: kommo\_list\_leads with "contacts" already gives their names, phones and emails. For several contacts, use kommo\_list\_contacts with ids (up to 25 in one request).
- `kommo_list_companies`: List companies. List companies (organisations) with their names, custom fields and responsible user. One request per call.
- `kommo_get_company`: Get company. Get one company by id, with optional embedded data (contacts, leads).
- `kommo_list_tasks`: List tasks. List follow-up tasks, optionally only open ones, for one user, one linked entity, a task type or a due window. Dates: Unix seconds, YYYY-MM-DD (account timezone) or RFC 3339. One request per call.
- `kommo_list_notes`: List notes. List the notes (text notes, calls, service messages) of one lead, contact or company, with is\_pinned. Filter by note type; newest first by default. One request per call.
- `kommo_list_conversations`: List conversations. List conversations (chats with contacts): status, contact, linked lead and origin channel. Filter by conversation, contact, lead or open only. One page per call.
- `kommo_get_conversation`: Get conversation. Get one conversation by id: is\_in\_work (true = open, false = closed), contact, linked lead and origin channel.
- `kommo_get_account_context`: Get account context. Get what most other calls need: account id, name, subdomain, currency, country, timezone, the current time and weekday there, the connected user, user groups and task types (ids for kommo\_create\_task). 2 requests: GET /api/v4/account?with=users\_groups,task\_types,datetime\_settings and GET /api/v4/users/{current\_user\_id}.
- `kommo_get_lead_context`: Get lead context. Get one lead with everything around it: the lead (fields, tags, products, loss reason, source), its contacts and company, open tasks, the 10 newest notes and its chat conversations. Up to 6 requests, one after another (lead, contacts, company, tasks, notes, conversations). A part that fails is reported in notes.
- `kommo_list_events`: List events. List changes in the account, newest first: what changed, on which record, who changed it, when, and the value before and after. Filter by record type and ids (up to 10), event types, authors and a time window (Unix seconds, YYYY-MM-DD in the account timezone, or RFC 3339). Kommo keeps events for a limited time.
- `kommo_get_lead_timeline`: Get lead timeline. Get the history of one lead, newest first, one page at a time: stage and owner changes, field changes, links, tags, notes (with their text), chat messages, calls and tasks. 2 requests: GET /api/v4/events for the lead, then GET /api/v4/leads/notes for the text of the notes on the page.
- `kommo_get_pipeline_brief`: Get pipeline brief. Summarise one pipeline from its leads: count and total value per stage, open, won and lost totals, and the 10 open leads with the oldest last change (days\_idle). A new task on a lead counts as a change; a new note does not. Reads up to 2,000 leads (8 pages of 250, one after another); complete is false when there are more. GET /api/v4/leads/pipelines/{id} and GET /api/v4/leads. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `kommo_list_stagnant_leads`: List stagnant leads. List open leads with no change for at least `days` days, oldest change first, with days\_idle. A new task on a lead counts as a change; a new note does not. Reads up to 4 pages of 250 leads (one after another) and skips won and lost leads. GET /api/v4/leads. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `kommo_read_messages`: Read messages. Read the messages of one conversation (talk\_id from kommo\_list\_conversations), one page at a time: direction, author, text, time, delivery status and attachments. Kommo plans Trial, Pro and Enterprise only.
- `kommo_list_unanswered_conversations`: List unanswered conversations. List open conversations that wait for a reply: the client wrote last. Oldest first, with the client's last message and minutes waiting. Reads up to 250 open conversations, then checks the messages of the last 7 days of the 10 with the oldest update (1 request each, one after another). client\_wrote\_last is null when the direction is unclear. more\_open = true: more open conversations exist than were read. GET /api/v4/talks, then GET /api/v4/talks/{id}/messages. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `kommo_list_chat_templates`: List chat templates. List the reply templates of chats: text, buttons, and for WhatsApp templates the category, language and moderation state (reviews).
- `kommo_list_catalogs`: List CRM catalogs. List the account's custom CRM lists and product catalog, including catalog IDs, names and types.
- `kommo_search_products`: Search products. Search the product catalog by name or SKU, one page at a time: each product with SKU, price and description. Use the ids with kommo\_set\_lead\_products.
- `kommo_list_tags`: List tags. List the tags of leads, contacts or companies, optionally by part of the name.
- `kommo_list_incoming_leads`: List incoming leads. List incoming leads not yet accepted (the Incoming leads stage): uid, category (chats, forms, sip, mail), pipeline, lead and contact, and the request details (channel, form fields, caller).
- `kommo_list_files`: List files. List files of Kommo Drive (the Media section: attachments of chats, notes and records), by name: uuid, version\_uuid, name, type, extension and size. Use the uuids with kommo\_attach\_files or kommo\_send\_message. GET {drive}/v1.0/files.
- `kommo_list_record_files`: List record files. List the Kommo Drive files attached to one lead, contact or company (file uuids).
- `kommo_list_salesbots`: List Salesbots. List the Salesbot bots of the account with their ids and names.
- `kommo_list_webhooks`: List webhooks. List the webhook subscriptions of the account: destination address, events and whether it is disabled.
- `kommo_list_field_groups`: List field groups. List the field groups (tabs of the record card) of leads, contacts or companies, with the custom fields in each.
- `kommo_list_loss_reasons`: List loss reasons. List all loss reasons of leads with their ids (loss\_reason\_id of kommo\_update\_leads). GET /api/v4/leads/loss\_reasons (one list, no pages).

### Changes data (53)

- `kommo_create_lead`: Create lead. Create one lead (deal) in a pipeline stage. Creates a new record on every call: it does not check for duplicates.
- `kommo_update_lead`: Update lead. Change one lead: name, value, pipeline, stage or owner. Only the given fields change. Repeating the same call gives the same result.
- `kommo_close_conversation`: Close conversation. WRITE: closes one conversation. Ask the user before closing. By default it closes at once without the NPS survey; run\_nps true lets Kommo's NPS bot ask the client first (if NPS is on in the account). Kommo may apply the close after its reply: check is\_in\_work in the result. POST /api/v4/talks/{id}/close, then GET /api/v4/talks/{id}.
- `kommo_create_contact`: Create contact. WRITE: creates one contact. Ask the user before creating. Creates a new contact on every call: it does not check for duplicates. Give name, or first\_name and last\_name.
- `kommo_update_contact`: Update contact. WRITE: changes one contact: name, owner, phones, emails or custom field values. Only the given fields change; a phones or emails list replaces all phones or emails. Ask the user before changing. PATCH /api/v4/contacts (one contact in the array).
- `kommo_create_company`: Create company. WRITE: creates one company. Ask the user before creating. Creates a new company on every call: it does not check for duplicates.
- `kommo_update_company`: Update company. WRITE: changes one company: name, owner, phones, emails or custom field values. Only the given fields change; a phones or emails list replaces all phones or emails. Ask the user before changing. PATCH /api/v4/companies (one company in the array).
- `kommo_create_task`: Create task. WRITE: creates one follow-up task. Ask the user before creating. Creates a new task on every call: it does not check for duplicates. Link it to a lead, contact or company with entity\_type and entity\_id together.
- `kommo_update_task`: Update task. WRITE: changes one task: text, due time, type, owner, or completes it with a result text. Only the given fields change. Ask the user before completing or changing a task. Booking tasks cannot be changed (HTTP 403).
- `kommo_create_custom_field`: Create custom field. WRITE (administrator token). Create one custom field on leads, contacts or companies: name, type, optional code, sort, group, API-only flag, options for select/multiselect/radiobutton, required or hidden stages for lead fields, currency for monetary, reminder for birthday. Creates a new field on every call: check kommo\_list\_custom\_fields first.
- `kommo_update_custom_field`: Update custom field. WRITE (administrator token). Change one custom field: name, sort, group, API-only flag, required or hidden stages (lead fields; each list replaces the current one), currency, birthday reminder, and add new options with enums\_add. The tool reads the field, sends its current options plus the new ones (Kommo deletes options left out), then reads it back and reports any option that went missing. Do not run two enums\_add calls on the same field at the same time. It cannot delete fields or options.
- `kommo_create_pipeline_stage`: Create pipeline stage. WRITE (administrator token). Add one stage to a lead pipeline: name, position (sort), color and optional descriptions per user level. Creates a new stage on every call: check kommo\_list\_pipelines first.
- `kommo_update_pipeline_stage`: Update pipeline stage. WRITE (administrator token). Change one pipeline stage: name, position (sort), color or descriptions (the list replaces the current descriptions). It cannot delete stages.
- `kommo_send_message`: Send message. WRITE: sends a message to the client in an open conversation, in its channel (WhatsApp, Instagram, ...). The client sees it at once: show the exact text to the user and ask before sending. Optional one file from Kommo Drive (kommo\_list\_files). Kommo counts sends per month (Trial 100, Pro and Enterprise 500).
- `kommo_create_chat_template`: Create chat template. WRITE (administrator token): creates one reply template of chats, plain or for WhatsApp (category, language, footer, header, examples). Ask the user first. A WhatsApp template must then go to Meta moderation with kommo\_submit\_template\_review.
- `kommo_submit_template_review`: Submit template review. WRITE: sends a WhatsApp template (from kommo\_list\_chat\_templates) to Meta moderation. Ask the user first: Meta reviews it and the template cannot be edited while in review.
- `kommo_add_notes`: Add notes. WRITE: adds text notes to records of one type (1-250 notes in one request). Ask the user first. Creates new notes on every call.
- `kommo_update_note`: Update note. WRITE: replaces the text of one text note (note\_type common; ids from kommo\_list\_notes). Calls, messages and service notes cannot be changed. Ask the user first.
- `kommo_pin_note`: Pin note. WRITE: pins a note at the top of the record feed, or unpins it (pinned false).
- `kommo_create_leads`: Create leads. WRITE: creates 1-250 leads in one request, each with name, value, pipeline and stage, owner, custom fields, tags, and links to existing contacts and a company. With new\_contact or new\_company Kommo creates those too: then 1-50 leads, and no lead of that call may use contact\_ids or company\_id. If duplicate control is on in the account, Kommo may merge such a lead or contact into an existing one (merged: true in the result). Ask the user first. No other duplicate check. Keep one call under 10,000 values in all (records x fields x values): split a larger batch. POST /api/v4/leads, or POST /api/v4/leads/complex with new contacts or companies.
- `kommo_update_leads`: Update leads. WRITE: changes 1-250 leads in one request: name, value, stage (with the pipeline), loss reason (kommo\_list\_loss\_reasons; for lost leads, stage 143), owner, custom fields, and tags to add or remove (other tags stay). Only the given fields change. Ask the user first. PATCH /api/v4/leads. Keep one call under 10,000 values in all (records x fields x values): split a larger batch.
- `kommo_create_contacts`: Create contacts. WRITE: creates 1-250 contacts in one request: name, phones, emails, owner, custom fields, tags. Ask the user first. No duplicate check: search with kommo\_list\_contacts first. POST /api/v4/contacts. Keep one call under 10,000 values in all (records x fields x values): split a larger batch.
- `kommo_update_contacts`: Update contacts. WRITE: changes 1-250 contacts in one request: name, phones and emails (each list replaces all phones or emails of the contact), owner, custom fields, tags to add or remove. Only the given fields change. Ask the user first. PATCH /api/v4/contacts. Keep one call under 10,000 values in all (records x fields x values): split a larger batch.
- `kommo_create_companies`: Create companies. WRITE: creates 1-250 companies in one request: name, phones, emails, owner, custom fields, tags. Ask the user first. No duplicate check: search with kommo\_list\_companies first. POST /api/v4/companies. Keep one call under 10,000 values in all (records x fields x values): split a larger batch.
- `kommo_update_companies`: Update companies. WRITE: changes 1-250 companies in one request: name, phones and emails (each list replaces all phones or emails of the company), owner, custom fields, tags to add or remove. Only the given fields change. Ask the user first. PATCH /api/v4/companies. Keep one call under 10,000 values in all (records x fields x values): split a larger batch.
- `kommo_create_tasks`: Create tasks. WRITE: creates 1-250 tasks in one request: text, due time, type, owner, and optionally a linked lead, contact or company. Ask the user first. No duplicate check.
- `kommo_update_tasks`: Update tasks. WRITE: changes 1-250 tasks in one request: text, due time, type, owner, or completes a task with a result text (is\_completed with result\_text). Only the given fields change. Booking tasks cannot be changed. Ask the user first.
- `kommo_link_records`: Link records. WRITE: links 1-250 pairs of records: leads with contacts or companies, or contacts with companies. make\_main makes each linked contact the main contact of its lead (Kommo sets it only on a new link, so the tool first unlinks that contact, then links it again; if the second step fails it links the contact back and says so). Ask the user first.
- `kommo_unlink_records`: Unlink records. WRITE: removes 1-250 links between records (the records stay). Ask the user first.
- `kommo_create_product`: Create product. WRITE: adds one product to the catalog: name, SKU, price, description. Ask the user first. No duplicate check: search first.
- `kommo_update_product`: Update product. WRITE: changes one product of the catalog: name, SKU, price, description. Only the given fields change. Ask the user first.
- `kommo_set_lead_products`: Set lead products. WRITE: adds catalog products to a lead with a quantity, or changes the quantity of a product the lead already has. Ask the user first. POST /api/v4/leads/{id}/link (to\_entity\_type catalog\_elements).
- `kommo_remove_lead_products`: Remove lead products. WRITE: takes products off a lead (the products stay in the catalog). Ask the user first.
- `kommo_update_tags`: Update tags. WRITE: adds and removes tags on 1-250 leads, contacts or companies in one request; other tags of the records stay. A new tag name creates the tag. Ask the user first.
- `kommo_accept_incoming_lead`: Accept incoming lead. WRITE: accepts one incoming lead: it moves from Incoming leads to a stage of its pipeline (default: the first stage). Ask the user first.
- `kommo_decline_incoming_leads`: Decline incoming leads. WRITE: declines 1-10 incoming leads (e.g. spam); Kommo deletes their leads. Ask the user first. One request per uid, one after another: DELETE /api/v4/leads/unsorted/{uid}/decline.
- `kommo_link_incoming_lead`: Link incoming lead. WRITE: adds an incoming chat request to an existing lead instead of creating a new one (category chats only; Kommo refuses forms). Ask the user first.
- `kommo_log_call`: Log call. WRITE: records a call made outside Kommo. Kommo finds the contact by phone and adds a call note to it and its lead. Ask the user first.
- `kommo_attach_files`: Attach files. WRITE: attaches Kommo Drive files to a lead, contact or company. Ask the user first.
- `kommo_detach_files`: Detach files. WRITE: detaches files from a lead, contact or company; the files stay in Kommo Drive. Ask the user first.
- `kommo_run_salesbots`: Run Salesbots. WRITE: starts 1-100 Salesbot runs, each one bot on one lead or contact. A bot can message the client: ask the user first. POST /api/v4/bots/run (Kommo answers 202: accepted, not yet run).
- `kommo_stop_salesbot`: Stop Salesbot. WRITE: stops a running Salesbot on one lead. Kommo accepts the stop and applies it soon after (HTTP 202). Ask the user first.
- `kommo_subscribe_webhook`: Subscribe webhook. WRITE (administrator token): subscribes an https address to Kommo events. Kommo then sends record data to that address: ask the user first. Repeating it with the same address replaces its events.
- `kommo_unsubscribe_webhook`: Unsubscribe webhook. WRITE (administrator token): removes the webhook subscription of one address. Ask the user first.
- `kommo_create_pipeline`: Create pipeline. WRITE (administrator token): creates a lead pipeline with its open stages in order. Kommo adds the incoming, won (142) and lost (143) stages itself. Ask the user first.
- `kommo_update_pipeline`: Update pipeline. WRITE (administrator token): renames a pipeline, makes it the main one, moves it, or switches its Incoming leads stage on or off. Ask the user first.
- `kommo_delete_pipeline`: Delete pipeline. DELETE (administrator token): deletes a pipeline with its stages, for good. Kommo refuses a pipeline that still has leads, and the last pipeline. Ask the user first.
- `kommo_delete_pipeline_stage`: Delete pipeline stage. DELETE (administrator token): deletes an open stage of a pipeline, for good. Kommo moves the leads of the stage to another stage. Ask the user first.
- `kommo_delete_custom_field`: Delete custom field. DELETE (administrator token): deletes a custom field and its values in every record, for good. Ask the user first.
- `kommo_save_field_group`: Save field group. WRITE (administrator token): creates a field group (a tab of the card), or with group\_id renames one, moves it, or sets the fields in it (field\_ids replaces its field list). Ask the user first. POST or PATCH /api/v4/{entity}/custom\_fields/groups.
- `kommo_delete_field_group`: Delete field group. DELETE (administrator token): deletes a field group; its fields stay. Ask the user first.
- `kommo_save_loss_reason`: Save loss reason. WRITE (administrator token): creates a loss reason, or renames one (with loss\_reason\_id). Ask the user first.
- `kommo_delete_loss_reason`: Delete loss reason. DELETE (administrator token): deletes a loss reason, for good. Ask the user first.

### Your UsefulAPI plan (4)

- `kommo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kommo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kommo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kommo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kommo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kommo_cancel_subscription`: Cancel the paid plan. Cancel every paid Kommo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kommo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kommo in Claude or ChatGPT?

Review the sales pipeline by stage. Look up contacts and companies with their deals. Check open tasks and the notes on a record. Create a lead or move a deal to a new stage. See [what you can do](https://usefulapi.io/kommo/#uses) for the details.

### Is this an official Kommo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kommo. The server calls the Kommo API with your own Kommo access, so it sees only the data that your account can see.

### How do I connect Kommo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kommo by UsefulAPI** and the URL `https://kommo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kommo account subdomain** and **Kommo long-lived token**. Then turn on **Kommo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kommo https://kommo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kommo/#connect).

### How do I connect Kommo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kommo by UsefulAPI** and the URL `https://kommo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kommo account subdomain** and **Kommo long-lived token**. Then install **Kommo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kommo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kommo account subdomain** and **Kommo long-lived token**. See [Before you connect](https://usefulapi.io/kommo/#setup) for where to find them.

### Do I put my Kommo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kommo account subdomain** and **Kommo long-lived token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kommo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kommo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kommo.

### Can the AI change my Kommo data?

Yes, if you approve it. 53 of the 86 Kommo tools can create or change data. The other 33 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kommo_usage_status` is free). They do not change the limits of the Kommo API, which still apply. Each subscription covers this Kommo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kommo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kommo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kommo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kommo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kommo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kommo MCP server page](https://usefulapi.io/kommo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
