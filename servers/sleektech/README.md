# SleekTech MCP server

> Read properties, tenancies, certificates and jobs; add notes and save maintenance jobs in SleekTech. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SleekTech).

- Server URL: https://sleektech.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sleektech/

## Connect SleekTech to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SleekTech by UsefulAPI, URL https://sleektech.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SleekTech%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsleektech.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sleektech https://sleektech.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sleektech@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SleekTech by UsefulAPI' https://sleektech.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sleektech --url https://sleektech.usefulapi.io/mcp`, then `codex mcp login sleektech`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SleekTech by UsefulAPI, URL https://sleektech.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SleekTech by UsefulAPI, URL https://sleektech.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sleektech.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SleekTech Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SleekTech → **Settings → Web → API Keys**: name the key, choose **Open API** as the provider and click **Issue key**. Only admins can issue a key, and SleekTech shows it once. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our properties have a gas safety certificate expiring in the next 60 days?
- List the open maintenance jobs for the Elm Road flats and their supplier.
- Show each landlord's latest owner statement.
- Add a high-priority task for the lettings team to call the tenant at 14 Oak Street tomorrow.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SleekTech server only.

## Tools (24)

### Read only (18)

- `sleektech_list_properties`: List properties. List properties as a paged list with landlord, status, type, current tenant, monthly rent and arrears. Filter by landlord, status or parent property.
- `sleektech_list_tenancies`: List tenancies. List every tenancy across the portfolio (past, present and future) as a paged list. Filter by property, status or date range.
- `sleektech_get_property_tenancy`: Get the current tenancy of a property. Get the current tenancy for one property: dates, rent, status and deposit fields.
- `sleektech_list_tenancy_people`: List tenancy people. List the people on every tenancy in one paged call, with their contact details. Filter by property, tenancy ids or current tenancies only.
- `sleektech_list_landlords`: List landlords. List landlords ordered by company name. Set view\_all to include archived landlords.
- `sleektech_list_suppliers`: List suppliers. List active suppliers with id, name and classification.
- `sleektech_list_staff`: List staff. List your active staff with id and name. Use these ids for assignedToId on notes.
- `sleektech_list_maintenance_jobs`: List maintenance jobs. List maintenance jobs across the portfolio as a paged list. Filter by property, landlord, status, open state or date range.
- `sleektech_get_maintenance_lookups`: Get maintenance lookups. List the values accepted by maintenance writes: 'categories' (with sub-categories), 'statuses' or 'priorities'.
- `sleektech_list_certificates`: List certificates. List certificates across the portfolio as a paged list. Filter by expiry or issue date, property or certificate type. Use it to find certificates that expire soon.
- `sleektech_get_property_certificates`: Get the certificates of a property. List the active certificates for one property: id, type code and description, and dates.
- `sleektech_list_certificate_types`: List certificate types. List the certificate types you can record against a property.
- `sleektech_list_notes`: List notes. List notes, tasks and reminders, newest first. Filter by record, assignee, open state or due date.
- `sleektech_list_changes`: List changes since a position. List the records created, updated or deleted since your last read. Each event names a type and an entity id; read that record again for its current state.
- `sleektech_list_statements`: List owner statements. List owner statements across the portfolio as a paged list. Filter by landlord or date range.
- `sleektech_list_tenant_invoices`: List tenant invoices. List tenant invoices and credit notes (raw documents) as a paged list, for a date range.
- `sleektech_list_tenant_payments`: List tenant payments. List tenant payments and refunds as a paged list; each row is one payment applied to one invoice.
- `sleektech_list_supplier_invoices`: List supplier invoices. List supplier invoices and credit notes (raw documents) as a paged list, for a date range.

### Changes data (2)

- `sleektech_save_maintenance_job`: Create or update a maintenance job. Create a maintenance job for a property, or update it when external\_id matches an existing job (upsert). Category and supplier are matched by name; an unmatched name creates a new record. Use sleektech\_get\_maintenance\_lookups first. Nothing is deleted.
- `sleektech_add_note`: Add a note, task or reminder. Add a note, task or reminder to one record: a property, tenancy, landlord, job, supplier, certificate or expense. Give exactly one record id and the message. Set remind\_at to email the assignee.

### Your UsefulAPI plan (4)

- `sleektech_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sleektech_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SleekTech tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sleektech_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SleekTech (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sleektech_cancel_subscription`: Cancel the paid plan. Cancel every paid SleekTech subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sleektech\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SleekTech in Claude or ChatGPT?

Find certificates that expire soon. Review maintenance jobs by property or status. Log a maintenance job for a property. Add a task or reminder for the lettings team. Check owner statements and tenant payments. Track records changed since your last read. See [what you can do](https://usefulapi.io/sleektech/#uses) for the details.

### Is this an official SleekTech product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SleekTech. The server calls the SleekTech API with your own SleekTech access, so it sees only the data that your account can see.

### How do I connect SleekTech to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SleekTech by UsefulAPI** and the URL `https://sleektech.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SleekTech Open API key**. Then turn on **SleekTech by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sleektech https://sleektech.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sleektech/#connect).

### How do I connect SleekTech to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SleekTech by UsefulAPI** and the URL `https://sleektech.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SleekTech Open API key**. Then install **SleekTech by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SleekTech MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SleekTech Open API key**. See [Before you connect](https://usefulapi.io/sleektech/#setup) for where to find it.

### Do I put my SleekTech key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SleekTech Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SleekTech credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SleekTech API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SleekTech.

### Can the AI change my SleekTech data?

Yes, if you approve it. 2 of the 20 SleekTech tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sleektech_usage_status` is free). They do not change the limits of the SleekTech API, which still apply. Each subscription covers this SleekTech server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sleektech_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sleektech_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sleektech_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SleekTech tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sleektech_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SleekTech MCP server page](https://usefulapi.io/sleektech/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
