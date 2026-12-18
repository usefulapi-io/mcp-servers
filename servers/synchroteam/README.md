# Synchroteam MCP server

> Read Synchroteam jobs, customers, sites, equipment and parts; create, schedule and complete jobs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Synchroteam).

- Server URL: https://synchroteam.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/synchroteam/

## Connect Synchroteam to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Synchroteam by UsefulAPI, URL https://synchroteam.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Synchroteam%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsynchroteam.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http synchroteam https://synchroteam.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install synchroteam@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Synchroteam by UsefulAPI' https://synchroteam.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add synchroteam --url https://synchroteam.usefulapi.io/mcp`, then `codex mcp login synchroteam`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Synchroteam by UsefulAPI, URL https://synchroteam.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Synchroteam by UsefulAPI, URL https://synchroteam.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://synchroteam.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Synchroteam domain** and **Synchroteam API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The domain is the first part of your Synchroteam address (**mycompany** for mycompany.synchroteam.com). Find the key in Synchroteam under **Configuration → Authentication Key**. The key is account-wide and acts with administrator rights. It is used only to call the Synchroteam API on your behalf and is never shown to anyone.

## Example requests

- Which jobs are scheduled for tomorrow and who is doing them?
- Find customer Acme Ltd and show their sites and equipment.
- Which invoices did we issue recently and what are their totals?
- Create a new job for Acme Ltd to fix the air conditioner.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Synchroteam server only.

## Tools (37)

### Read only (25)

- `synchroteam_list_customers`: List customers. List or search customers (name wildcard, e-mail, active flag, change time). Returns name, address, contact, custom fields, tags.
- `synchroteam_get_customer`: Get customer. One customer by id, myId, exact name or e-mail, with address, contact, custom fields and tags.
- `synchroteam_list_sites`: List sites. List or search sites (a customer's locations): by name, customer, active flag, change time.
- `synchroteam_get_site`: Get site. One site by id, myId or exact name: address, contact, customer, custom fields, tags.
- `synchroteam_list_equipment`: List equipment. List or search pieces of equipment (assets) by name, customer, site, active flag, change time.
- `synchroteam_get_equipment`: Get equipment. One piece of equipment by id, myId or exact name, with its customer and site.
- `synchroteam_list_jobs`: List jobs. List jobs (simplified: no report, parts or time entries) filtered by status, schedule window, technician, team, customer, site, equipment, job type or project. Use synchroteam\_get\_job for the full record.
- `synchroteam_get_job`: Get job. One job by num (the job number shown in the app), id or myId: status, customer/site/equipment, technician(s), schedule, actual times, time entries, parts used, report and custom fields.
- `synchroteam_get_job_photos`: Get job photos. Photo links of a job (url, file name, comment, report iteration). Image bytes are never returned.
- `synchroteam_list_job_types`: List job types. List job types (name, default duration, priority, skills, default report). Use their id or name when creating a job.
- `synchroteam_list_users`: List users (technicians and staff). List users: login, name, profile (technician, manager, administrator), teams, skills, last known location. Passwords are never returned.
- `synchroteam_get_user`: Get user. One user by login or id.
- `synchroteam_list_teams`: List teams. List teams with member counts and tags.
- `synchroteam_list_parts`: List parts and services. List the parts and services catalog (reference, name, price, category, tax, tracked/serialized flags, type).
- `synchroteam_get_part`: Get part. One part or service by id or reference.
- `synchroteam_list_depots`: List stock depots. List stock depots (warehouses and technician vans). The part quantities of one depot come from synchroteam\_get\_depot.
- `synchroteam_get_depot`: Get depot stock. One stock depot by id, with the quantity of each part it holds.
- `synchroteam_list_part_requests`: List part requests. List technicians' part requests (urgent, sent, completed, deleted flags).
- `synchroteam_list_invoices`: List invoices. List invoices (read only): number, status, customer, job, lines, totals. Filter by status, customer, site, job or time.
- `synchroteam_get_invoice`: Get invoice. One invoice by id, reference or number, with its lines.
- `synchroteam_list_quotations`: List quotations. List quotations (read only): number, status, customer, job, lines, totals.
- `synchroteam_get_quotation`: Get quotation. One quotation by id, reference or number, with its lines.
- `synchroteam_list_contracts`: List contracts. List service contracts by name, customer, site, period or active flag.
- `synchroteam_list_projects`: List projects. List projects (groups of jobs) by customer, site, equipment or project type.
- `synchroteam_list_activities`: List technician activities. List time entries and unavailabilities (travel, at work, clock, unavailable) of technicians. start\_date and end\_date go together and return anything overlapping that range.

### Changes data (8)

- `synchroteam_create_customer`: Create customer. WRITE: create a new customer (name and an address are required). If you pass myId and a customer with that myId already exists, nothing is created and an error is returned (use synchroteam\_update\_customer).
- `synchroteam_update_customer`: Update customer. WRITE: change fields of an existing customer by its numeric id. Only the fields you pass are changed; nothing is cleared. The customer id must exist (an unknown id fails).
- `synchroteam_create_site`: Create site. WRITE: create a new site (a location of a customer). Needs a name, an address and the customer (id or myId). If myId already exists nothing is created and an error is returned.
- `synchroteam_create_equipment`: Create equipment. WRITE: create a new piece of equipment under a site or a customer (give exactly one of site or customer; both is refused). If myId already exists nothing is created and an error is returned.
- `synchroteam_create_job`: Create job. WRITE: create a new job for a customer (status created, not yet scheduled; use synchroteam\_schedule\_job to assign a technician and time). The customer is required (id, myId or exact name); site, equipment and job type are optional. If myId already exists nothing is created and an error is returned. Synchroteam may send the account's 'job created' notifications (email/SMS/webhook, possibly to the customer), as configured.
- `synchroteam_schedule_job`: Schedule job. WRITE: schedule a job for a technician between two times (also re-schedules a scheduled or paused job). Synchroteam may notify technicians and/or customers (email/SMS/webhook) as configured in the account's notification settings (SMS uses the account's paid credits). Identify the job by exactly one of id, my\_id or num.
- `synchroteam_start_job`: Start job. WRITE: mark a job as started (status started, actual start now). If the job's technician already has another started job, Synchroteam pauses that one. Starting may trigger the account's 'job started' notifications (email/SMS/webhook to managers, technicians or the customer). Identify the job by exactly one of id, my\_id or num.
- `synchroteam_complete_job`: Complete job. WRITE: mark a job as completed, optionally with the real start and end times (give actual\_start and actual\_end together: Synchroteam may refuse the call with only one of them). Completing may trigger the account's 'job completed' notifications (email/SMS/webhook to managers, technicians or the customer), as configured in Synchroteam. Identify the job by exactly one of id, my\_id or num.

### Your UsefulAPI plan (4)

- `synchroteam_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `synchroteam_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Synchroteam tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `synchroteam_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Synchroteam (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `synchroteam_cancel_subscription`: Cancel the paid plan. Cancel every paid Synchroteam subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run synchroteam\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Synchroteam in Claude or ChatGPT?

See scheduled jobs and who does them. Look up a customer with their sites and equipment. Check parts stock in depots and vans. Review invoices and quotations. Create, schedule, start or complete a job. Create customers, sites or equipment, or update a customer. See [what you can do](https://usefulapi.io/synchroteam/#uses) for the details.

### Is this an official Synchroteam product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Synchroteam. The server calls the Synchroteam API with your own Synchroteam access, so it sees only the data that your account can see.

### How do I connect Synchroteam to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Synchroteam by UsefulAPI** and the URL `https://synchroteam.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Synchroteam domain** and **Synchroteam API key**. Then turn on **Synchroteam by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http synchroteam https://synchroteam.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/synchroteam/#connect).

### How do I connect Synchroteam to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Synchroteam by UsefulAPI** and the URL `https://synchroteam.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Synchroteam domain** and **Synchroteam API key**. Then install **Synchroteam by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Synchroteam MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Synchroteam domain** and **Synchroteam API key**. See [Before you connect](https://usefulapi.io/synchroteam/#setup) for where to find them.

### Do I put my Synchroteam key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Synchroteam domain** and **Synchroteam API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Synchroteam credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Synchroteam API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Synchroteam.

### Can the AI change my Synchroteam data?

Yes, if you approve it. 8 of the 33 Synchroteam tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`synchroteam_usage_status` is free). They do not change the limits of the Synchroteam API, which still apply. Each subscription covers this Synchroteam server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `synchroteam_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `synchroteam_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `synchroteam_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Synchroteam tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `synchroteam_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Synchroteam MCP server page](https://usefulapi.io/synchroteam/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
