# SafetyChain MCP server

> Read SafetyChain food safety records, CAPAs, forms, suppliers, items, locations and equipment. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SafetyChain).

- Server URL: https://safetychain.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/safetychain/

## Connect SafetyChain to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SafetyChain by UsefulAPI, URL https://safetychain.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SafetyChain%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsafetychain.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http safetychain https://safetychain.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install safetychain@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SafetyChain by UsefulAPI' https://safetychain.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add safetychain --url https://safetychain.usefulapi.io/mcp`, then `codex mcp login safetychain`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SafetyChain by UsefulAPI, URL https://safetychain.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SafetyChain by UsefulAPI, URL https://safetychain.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://safetychain.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tenant**, **Integration user's username**, **Integration user's password** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a dedicated user for this connection in SafetyChain: **System Management → Roles** (a role with the Access to Integration API Scope permission), then add a user with that role and tick Disable Password Expiration Policy. The tenant is the part before .safetychain.com in your address (acme.safetychain.com → acme). That permission lets the user read all records and resources, so every record the integration user can see is visible to your AI assistant. The password is used only to sign in to the SafetyChain API on your behalf (SafetyChain issues 5-minute access tokens) and is never shown to anyone. If you change the password you must reconnect, and SafetyChain locks an account after 10 failed sign-ins.

## Example requests

- Which CAPAs are still open at our Dallas plant, and which are overdue?
- Show the non-compliant records submitted in the last 7 days.
- List our enabled suppliers and the forms we use.
- What did operators enter for record number 89315?
- How many records were submitted yesterday, per form and location?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this SafetyChain server only.

## Tools (33)

### Read only (29)

- `safetychain_list_customers`: List customers. List customers of the SafetyChain tenant, with ids, names, enabled flags and created/modified dates. Filter by name. The API does not page: all matches come back (cut at limit).
- `safetychain_get_customer`: Get customer. Get one customer by id (an id from safetychain\_list\_customers).
- `safetychain_list_locations`: List locations. List locations (plants, sites, areas) of the SafetyChain tenant, with ids, names, enabled flags and created/modified dates. Filter by name. The API does not page: all matches come back (cut at limit).
- `safetychain_get_location`: Get location. Get one location by id (an id from safetychain\_list\_locations).
- `safetychain_list_suppliers`: List suppliers. List suppliers of the SafetyChain tenant, with ids, names, enabled flags and created/modified dates. Filter by name. The API does not page: all matches come back (cut at limit).
- `safetychain_get_supplier`: Get supplier. Get one supplier by id (an id from safetychain\_list\_suppliers).
- `safetychain_list_items`: List items. List items (products, ingredients, materials) of the SafetyChain tenant, with ids, names, enabled flags and created/modified dates. Filter by name. The API does not page: all matches come back (cut at limit).
- `safetychain_get_item`: Get item. Get one item by id (an id from safetychain\_list\_items).
- `safetychain_list_equipment`: List equipment. List equipment of the SafetyChain tenant, with ids, names, enabled flags and created/modified dates. Filter by name. The API does not page: all matches come back (cut at limit).
- `safetychain_get_equipment`: Get equipment. Get one equipment by id (an id from safetychain\_list\_equipment).
- `safetychain_list_resources`: List resources. List resources of every type (customers, equipment, items, suppliers, lists) of the SafetyChain tenant, with ids, names, enabled flags and created/modified dates. Filter by name. The API does not page: all matches come back (cut at limit).
- `safetychain_get_resource`: Get resource. Get one resource by id (an id from safetychain\_list\_resources).
- `safetychain_list_forms`: List forms. List forms (the checklists and data-entry forms operators fill in) of the SafetyChain tenant, with ids, names, enabled flags and created/modified dates. Filter by name. The API does not page: all matches come back (cut at limit).
- `safetychain_get_form`: Get form. Get one form by id (an id from safetychain\_list\_forms).
- `safetychain_list_categories`: List categories. List categories used to group resources of the SafetyChain tenant, with ids, names, enabled flags and created/modified dates. Filter by name. The API does not page: all matches come back (cut at limit).
- `safetychain_get_category`: Get category. Get one category by id (an id from safetychain\_list\_categories).
- `safetychain_search_capas`: Search CAPAs. Search corrective and preventive actions (CAPA, SCAR, CCAR). Filters combine with AND. Returns id, name, severity, owner workgroup, status, event and due dates, task counts, location and template type, 50 per page. Use the Id (a GUID) with safetychain\_get\_capa and the other CAPA tools. POST /clientapis/capamanagement/v1.0/capas (a read: it only searches).
- `safetychain_get_capa`: Get CAPA. Get one CAPA's details: status, severity, event and due dates, summary, creator, resource, source, category, owner workgroup, template and steps. The id is the GUID `Id` from safetychain\_search\_capas.
- `safetychain_get_capa_tasks`: Get CAPA tasks. List a CAPA's tasks (step, form, location, resource, workgroup, assignee, due date, status). The id is the GUID `Id` from safetychain\_search\_capas.
- `safetychain_get_capa_attachments`: Get CAPA attachments. List a CAPA's attachments (name, extension, link, creator, date). The id is the GUID `Id` from safetychain\_search\_capas.
- `safetychain_get_capa_history`: Get CAPA history. List a CAPA's history entries. The id is the GUID `Id` from safetychain\_search\_capas.
- `safetychain_get_capa_linked_records`: Get CAPA linked records. List a CAPA's linked records. The id is the GUID `Id` from safetychain\_search\_capas.
- `safetychain_get_capa_linked_capas`: Get CAPA linked capas. List a CAPA's linked CAPAs. The id is the GUID `Id` from safetychain\_search\_capas.
- `safetychain_get_capa_activity`: Get CAPA activity. List a CAPA's activity (comments and events). The id is the GUID `Id` from safetychain\_search\_capas.
- `safetychain_get_record`: Get record. Get one submitted record in full by its record id (the GUID `recordId` from safetychain\_search\_records): form, who submitted it and when, location, resource, field values, verifications.
- `safetychain_record_exists`: Check a record exists. Check whether a record exists for a record id (GUID).
- `safetychain_search_records`: Search records. Search submitted records (the headers: record number, compliance, submitted date, location, form and version, resource, who submitted, signed, verifications, ids). Filter by date range, form, location, resource, identifier and compliance. Always narrow by a date range or a name: the tenant can hold millions of records. Pages are not snapshotted: for a stable multi-page read use a closed date range (start and end in the past). Use safetychain\_get\_record\_fields for the field values. POST /clientapis/v2.0/getRecords (a read: it only searches).
- `safetychain_get_record_fields`: Get record field values. Get the field-level values of records (one entry per record with its fields: name, short name, type, value, unit, compliance, min, max, target, comments, section). Same filters as safetychain\_search\_records; narrow strongly (a record number or one form and a short date range), each record carries many fields. POST /clientapis/v2.0/getRecordsWithFields (a read).
- `safetychain_get_record_summary`: Summarize records. Fast summary of the records matching the filters: first and last date, and how many forms, resources, locations and users are involved. Use it to size a request before safetychain\_search\_records. POST /clientapis/v2.0/getRecordSummary (a read).

### Your UsefulAPI plan (4)

- `safetychain_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `safetychain_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SafetyChain tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `safetychain_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SafetyChain (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `safetychain_cancel_subscription`: Cancel the paid plan. Cancel every paid SafetyChain subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run safetychain\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SafetyChain in Claude or ChatGPT?

Find non-compliant records. Review open CAPAs and their tasks. Trace what operators entered for a lot. Size a period's record activity. Look up suppliers, items and forms. Follow a CAPA's history and linked records. See [what you can do](https://usefulapi.io/safetychain/#uses) for the details.

### Is this an official SafetyChain product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SafetyChain. The server calls the SafetyChain API with your own SafetyChain access, so it sees only the data that your account can see.

### How do I connect SafetyChain to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SafetyChain by UsefulAPI** and the URL `https://safetychain.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tenant**, **Integration user's username**, **Integration user's password** and **Environment**. Then turn on **SafetyChain by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http safetychain https://safetychain.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/safetychain/#connect).

### How do I connect SafetyChain to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SafetyChain by UsefulAPI** and the URL `https://safetychain.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tenant**, **Integration user's username**, **Integration user's password** and **Environment**. Then install **SafetyChain by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SafetyChain MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tenant**, **Integration user's username**, **Integration user's password** and **Environment**. See [Before you connect](https://usefulapi.io/safetychain/#setup) for where to find them.

### Do I put my SafetyChain key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tenant**, **Integration user's username**, **Integration user's password** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SafetyChain credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SafetyChain API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SafetyChain.

### Can the AI change my SafetyChain data?

All 29 SafetyChain tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`safetychain_usage_status` is free). They do not change the limits of the SafetyChain API, which still apply. Each subscription covers this SafetyChain server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `safetychain_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `safetychain_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `safetychain_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SafetyChain tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `safetychain_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SafetyChain MCP server page](https://usefulapi.io/safetychain/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
