# Freshsales MCP server

> Manage Freshsales contacts, accounts, deals, tasks and appointments; add notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Freshsales).

- Server URL: https://freshsales.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freshsales/

## Connect Freshsales to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Freshsales by UsefulAPI, URL https://freshsales.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Freshsales%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreshsales.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freshsales https://freshsales.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freshsales@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Freshsales by UsefulAPI' https://freshsales.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freshsales --url https://freshsales.usefulapi.io/mcp`, then `codex mcp login freshsales`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Freshsales by UsefulAPI, URL https://freshsales.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Freshsales by UsefulAPI, URL https://freshsales.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freshsales.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freshsales domain** and **Freshsales API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both are under your profile picture -\> **Profile Settings -\> API Settings**: the API key, and the **bundle alias** below it (for example acme.myfreshworks.com; accounts on freshworks.com or freshsales.io enter that host). The key acts with that user's permissions. Freshsales allows 1,000 API requests per hour per account, shared with your other integrations. Your key is used only to call the Freshsales API on your behalf; it is never shown to anyone.

## Example requests

- Which deals are in my open-deals view, and which close this month?
- Find the contact with the email jane@example.com and show her notes and open tasks.
- Add a note to the Acme account: renewal call went well, send the quote Friday.
- Create a task for tomorrow 9am to follow up with the contact Tom Reed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Freshsales server only.

## Tools (40)

### Read only (24)

- `freshsales_list_contact_views`: List contact views. List the saved contact views (filters) of the account, e.g. 'My Contacts', 'New Contacts', 'All Contacts'. A view id is needed by freshsales\_list\_contacts; ids differ per account.
- `freshsales_list_contacts`: List contacts. List the contacts in a view (get view\_id from freshsales\_list\_contact\_views), 25 per page with name, email, phone numbers, job title, lead score, open deals amount and last contacted. Pages: use next\_page.
- `freshsales_get_contact`: Get contact. One contact by id with all its fields, optionally with related records embedded via include (notes, tasks, appointments, deals, sales\_accounts, owner, sales\_activities...). Freshsales sends all included notes at once; notes\_offset skips the first ones (a long note list is cut and \_continue\_with gives the next notes\_offset). For a long note list, include notes alone: other large includes leave less room for notes.
- `freshsales_search`: Search records. Search by name/email text across one record type: contact, lead (accounts with the Leads module), sales\_account (company), deal or user. Returns id, type, name and email for the matches (up to per\_page, default 10). Phone numbers are not a documented search field. Use the id with the get tools.
- `freshsales_lookup`: Look up by exact field. Exact-match lookup of contacts, leads, companies or deals by one field, e.g. a contact by email address. field is 'email' (contacts, leads), 'name', 'company\_name' (leads), or a custom field name (cf\_...). Returns the full records.
- `freshsales_export_contacts`: Export contacts. Read every contact of a view in ascending id order, up to 100 per call (fewer when the records are large), for a backup or a full export. Use the 'All Contacts' view id from freshsales\_list\_contact\_views. Pass the reply's last\_fetched\_id to get the next part until has\_next\_page is false. Each call uses one request of the account's 1000 per hour.
- `freshsales_list_lead_views`: List lead views. List the saved lead views of an account that has the Leads module, e.g. 'My Leads', 'New Leads', 'Unassigned Leads'. A view id is needed by freshsales\_list\_leads.
- `freshsales_list_leads`: List leads. List the leads in a view (get view\_id from freshsales\_list\_lead\_views), 25 per page. Pages: use next\_page.
- `freshsales_get_lead`: Get lead. One lead by id with all its fields (name, email, phone numbers, company, lead stage, custom fields), optionally with related records via include (owner, source, lead\_stage, notes, tasks, appointments...).
- `freshsales_list_account_views`: List account views. List the saved account (company) views of the account, e.g. 'My Accounts'. A view id is needed by freshsales\_list\_accounts.
- `freshsales_list_accounts`: List accounts. List the accounts (companies) in a view (view\_id from freshsales\_list\_account\_views), 25 per page, with name, location, open deals amount and last contacted.
- `freshsales_get_account`: Get account. One account (company) by id with its fields, optionally with related records embedded (contacts, deals, tasks, appointments, owner...).
- `freshsales_list_deal_views`: List deal views. List the saved deal views of the account, e.g. 'Open Deals'. A view id is needed by freshsales\_list\_deals.
- `freshsales_list_deals`: List deals. List the deals in a view (view\_id from freshsales\_list\_deal\_views), 25 per page, with name, amount, expected close, probability and age.
- `freshsales_get_deal`: Get deal. One deal by id with amount, expected close, probability and ids of its stage, pipeline and owner, optionally with related records embedded (contacts, sales\_account, deal\_stage, owner, notes via sales\_activities...).
- `freshsales_list_tasks`: List tasks. List tasks by status filter: open, due\_today, due\_tomorrow, overdue or completed (one filter per call). Returns title, due date, owner and status.
- `freshsales_get_task`: Get task. One task by id.
- `freshsales_list_appointments`: List appointments. List appointments that are open (upcoming) or complete (one filter per call), with title, time, location and creator.
- `freshsales_get_appointment`: Get appointment. One appointment by id with its attendees.
- `freshsales_list_sales_activities`: List sales activities. List logged sales activities (calls, meetings, emails...) of the account. Requires the user's sales-activity permissions and the corresponding account feature. If HTTP 403 is returned, check those permissions before retrying. For one known contact or deal, its get tool also supports include=\["sales\_activities"\], subject to the user's access rights.
- `freshsales_list_owners`: List owners (users). List the users of the account (id and name). Use the id as owner\_id when creating or updating records.
- `freshsales_list_deal_pipelines`: List deal pipelines. List the deal pipelines (id, name).
- `freshsales_list_deal_stages`: List deal stages. List deal stages (id, name, deal\_pipeline\_id): those of the default pipeline, or of the pipeline given by pipeline\_id. Use the id as deal\_stage\_id.
- `freshsales_list_options`: List option values. List the configured choices (id and name) for a field: lead\_sources, contact\_statuses, lifecycle\_stages, deal\_types, deal\_reasons, deal\_products, deal\_payment\_statuses, territories, currencies, industry\_types, business\_types, campaigns, sales\_activity\_types, sales\_activity\_outcomes. Use the ids in the \*\_id fields of the write tools.

### Changes data (12)

- `freshsales_delete_contact`: Delete contact. DESTRUCTIVE: delete ONE contact by id, only when its field match\_field has exactly the value match\_value (e.g. a cf\_ custom field or email). The tool first reads the contact with its deals, tasks, appointments and notes. A contact with linked deals is refused unless allow\_linked\_deals is true. Without confirm=true nothing is deleted: the reply is a preview of the match and the linked records. With confirm=true the contact is deleted (DELETE /contacts/{id}) and read again to verify. Export or back up first (freshsales\_export\_contacts).
- `freshsales_create_contact`: Create contact. WRITE: create a contact. Freshsales requires an email or a mobile number. It may create a duplicate of an existing contact: search first (freshsales\_lookup by email).
- `freshsales_update_contact`: Update contact. WRITE: change fields of an existing contact; only the fields you pass are changed (passing sales\_accounts replaces the associated companies).
- `freshsales_create_account`: Create account. WRITE: create an account (company). name is required. It may duplicate an existing company: search first (freshsales\_search).
- `freshsales_update_account`: Update account. WRITE: change fields of an existing account (company); only the fields you pass are changed.
- `freshsales_create_deal`: Create deal. WRITE: create a deal. name, amount and sales\_account\_id are required; contact\_ids attach existing contacts. Stage and pipeline default to the first of the default pipeline.
- `freshsales_update_deal`: Update deal. WRITE: change fields of an existing deal, e.g. move it to another stage (deal\_stage\_id), change amount or expected close; only the fields you pass are changed.
- `freshsales_create_note`: Add note. WRITE: add a note to a contact, account or deal. Visible to your team on the record.
- `freshsales_update_note`: Update note. WRITE: replace the text of an existing note.
- `freshsales_create_task`: Create task. WRITE: create a task (to-do) attached to a contact, account or deal. title, due\_date, owner\_id and the target are required.
- `freshsales_update_task`: Update task. WRITE: change a task: title, details, due date, owner, or mark it completed (status 1) or open (status 0).
- `freshsales_create_appointment`: Create appointment. WRITE: create an appointment (meeting) with a start and end, optionally attached to a contact, account or deal and with attendees. Attendees may be notified by Freshsales.

### Your UsefulAPI plan (4)

- `freshsales_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freshsales_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Freshsales tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freshsales_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Freshsales (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freshsales_cancel_subscription`: Cancel the paid plan. Cancel every paid Freshsales subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freshsales\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Freshsales in Claude or ChatGPT?

Find a contact, company or deal. Review deals in a saved view. Check overdue tasks and upcoming appointments. Add or update a contact, or add a company. Create or update a deal. Add notes and appointments, or create or complete tasks. See [what you can do](https://usefulapi.io/freshsales/#uses) for the details.

### Is this an official Freshsales product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Freshsales. The server calls the Freshsales API with your own Freshsales access, so it sees only the data that your account can see.

### How do I connect Freshsales to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Freshsales by UsefulAPI** and the URL `https://freshsales.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Freshsales domain** and **Freshsales API key**. Then turn on **Freshsales by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freshsales https://freshsales.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freshsales/#connect).

### How do I connect Freshsales to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Freshsales by UsefulAPI** and the URL `https://freshsales.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Freshsales domain** and **Freshsales API key**. Then install **Freshsales by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Freshsales MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Freshsales domain** and **Freshsales API key**. See [Before you connect](https://usefulapi.io/freshsales/#setup) for where to find them.

### Do I put my Freshsales key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freshsales domain** and **Freshsales API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Freshsales credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Freshsales API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Freshsales.

### Can the AI change my Freshsales data?

Yes, if you approve it. 12 of the 36 Freshsales tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freshsales_usage_status` is free). They do not change the limits of the Freshsales API, which still apply. Each subscription covers this Freshsales server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freshsales_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freshsales_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freshsales_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Freshsales tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freshsales_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Freshsales MCP server page](https://usefulapi.io/freshsales/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
