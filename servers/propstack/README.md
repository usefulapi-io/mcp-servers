# Propstack MCP server

> Read Propstack contacts, properties, projects, deals, tasks, events; create and update CRM records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Propstack).

- Server URL: https://propstack.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/propstack/

## Connect Propstack to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Propstack by UsefulAPI, URL https://propstack.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Propstack%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpropstack.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http propstack https://propstack.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install propstack@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Propstack by UsefulAPI' https://propstack.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add propstack --url https://propstack.usefulapi.io/mcp`, then `codex mcp login propstack`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Propstack by UsefulAPI, URL https://propstack.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Propstack by UsefulAPI, URL https://propstack.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://propstack.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Propstack API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An admin creates it in Propstack under **Verwaltung → API-Schlüssel** (crm.propstack.de/app/admin/api_keys) and sets its permissions there; give it only the access you need. The key is used only to call the Propstack API on your behalf and is never shown to anyone. Contact data is personal data: connect only if your AI client and its provider are covered by your data-protection agreements.

## Example requests

- Which properties do we currently have for sale, with their prices?
- Show my viewings scheduled for next week.
- Which deals are in the negotiation stage of the sales pipeline?
- Create a to-do for tomorrow: call Jane Smith about the flat on Oak Street.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Propstack server only.

## Tools (22)

### Read only (12)

- `propstack_list_contacts`: List or search contacts. List or search CRM contacts (Kontakte). Returns business fields only (name, company, email, phone numbers, status, source, tags, owner, dates), never birth data, identity or tax numbers, income or portal tokens. Search by free text (name, email, address, phone), exact email, exact phone number, or filter by status, source, tag, owner and dates. Archived contacts are excluded unless archived is set.
- `propstack_get_contact`: Get contact. One contact by id with address, salutation, language, notes, GDPR status, owner, status, source, tags, sub-contacts and owned properties. Birth data, identity and tax numbers, income and the portal token are never returned.
- `propstack_list_properties`: List or search properties. List or search properties (Objekte / units): address, type, marketing type (buy/rent), rooms, areas, prices, status. Images and owners are not returned. Filter by free text, status, tag, project, marketing type, object type, price and area ranges.
- `propstack_get_property`: Get property. One property (Objekt) by id: address, type, rooms, areas, prices, status and the description, location and furnishing texts (clipped). No images or owner.
- `propstack_list_projects`: List projects. List projects (Projekte: a project groups several property units): title, project id, status, address, owner. Not paged; at most 200 are returned.
- `propstack_list_deals`: List deals. List deals (a deal links a contact to a property and sits in a pipeline stage). Filter by pipeline, stage, category (qualified/unqualified/lost), contact, property, project or owner. Use propstack\_list\_deal\_pipelines for stage ids.
- `propstack_list_deal_pipelines`: List deal pipelines. List the deal pipelines with their stages (id, name, position, win chance). Use the stage ids to filter deals or to move a deal.
- `propstack_list_activities`: List activities. List the activity timeline (notes, tasks, appointments, e-mails, SMS, letters, rejections, inquiries) with title, linked contacts and properties, state and dates. Message and note bodies are not returned. Filter by type, contact, property, project, owner, category or date.
- `propstack_get_task`: Get task. One task by id (a note, to-do or appointment): title, body text (clipped), type, linked contacts, properties and projects (id and name only), due date or start/end.
- `propstack_list_events`: List calendar events. List calendar appointments (Termine, e.g. viewings) in a time window, with title, place, start/end, state and the linked contact, property and project (id and name only). Paged: follow next\_page.
- `propstack_list_users`: List users. List the users (staff, Nutzer) of the Propstack account: id, name, work email, position, phone, team. Use the ids as owner/broker filters.
- `propstack_get_reference_data`: Get reference data. Look up the ids used by other tools: property\_statuses, activity\_types (note/task/appointment types, needed as note\_type\_id), contact\_sources, reservation\_reasons (rejection reasons), contact\_tags or property\_tags.

### Changes data (6)

- `propstack_create_contact`: Create contact. WRITE: create a CRM contact. Propstack matches on the email address: if a contact with the same email already exists it is UPDATED with the given fields instead of creating a duplicate. Consent flags (newsletter, contact permission, GDPR status) cannot be set here. Returns the contact id.
- `propstack_update_contact`: Update contact. WRITE: change the given fields of an existing contact; fields not given stay as they are. Returns the updated contact (business fields).
- `propstack_create_task`: Create note, to-do or appointment. WRITE: create a note, a to-do (with due date) or an appointment (with start and end) in Propstack, linked to contacts, properties or projects. note\_type\_id is the activity type id (see propstack\_get\_reference\_data activity\_types). No e-mail or SMS is sent to the contact; the only mail is the reminder to the assignee when remind\_at is set. Returns the new task id.
- `propstack_update_task`: Update task. WRITE: change the given fields of an existing note, to-do or appointment (for example mark a to-do done, move its due date, or reschedule). Fields not given stay as they are.
- `propstack_create_deal`: Create deal. WRITE: create a deal linking a contact to a property in a pipeline stage (see propstack\_list\_deal\_pipelines for stage ids). Returns the new deal.
- `propstack_update_deal`: Update deal. WRITE: change the given fields of a deal, typically move it to another pipeline stage or update its note or price. Fields not given stay as they are.

### Your UsefulAPI plan (4)

- `propstack_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `propstack_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Propstack tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `propstack_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Propstack (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `propstack_cancel_subscription`: Cancel the paid plan. Cancel every paid Propstack subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run propstack\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Propstack in Claude or ChatGPT?

List properties for sale or rent. See viewings and appointments in a time window. Review deals by pipeline stage. Look up, add or update a contact. Create or update a note, to-do or appointment. Create a deal or move it to another stage. See [what you can do](https://usefulapi.io/propstack/#uses) for the details.

### Is this an official Propstack product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Propstack. The server calls the Propstack API with your own Propstack access, so it sees only the data that your account can see.

### How do I connect Propstack to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Propstack by UsefulAPI** and the URL `https://propstack.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Propstack API key**. Then turn on **Propstack by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http propstack https://propstack.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/propstack/#connect).

### How do I connect Propstack to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Propstack by UsefulAPI** and the URL `https://propstack.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Propstack API key**. Then install **Propstack by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Propstack MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Propstack API key**. See [Before you connect](https://usefulapi.io/propstack/#setup) for where to find it.

### Do I put my Propstack key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Propstack API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Propstack credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Propstack API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Propstack.

### Can the AI change my Propstack data?

Yes, if you approve it. 6 of the 18 Propstack tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`propstack_usage_status` is free). They do not change the limits of the Propstack API, which still apply. Each subscription covers this Propstack server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `propstack_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `propstack_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `propstack_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Propstack tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `propstack_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Propstack MCP server page](https://usefulapi.io/propstack/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
