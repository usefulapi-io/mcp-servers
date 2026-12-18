# intelliHR MCP server

> Read intelliHR people, jobs, leave, skills and training; create and update people records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by intelliHR).

- Server URL: https://intellihr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/intellihr/

## Connect intelliHR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name intelliHR by UsefulAPI, URL https://intellihr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=intelliHR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fintellihr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http intellihr https://intellihr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install intellihr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'intelliHR by UsefulAPI' https://intellihr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add intellihr --url https://intellihr.usefulapi.io/mcp`, then `codex mcp login intellihr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name intelliHR by UsefulAPI, URL https://intellihr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name intelliHR by UsefulAPI, URL https://intellihr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://intellihr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **intelliHR tenant** and **intelliHR access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The tenant is the first part of your intelliHR address (acme for acme.intellihr.io). Create the key in intelliHR under **Settings → Public API Access Keys**. intelliHR keys have no scopes: a key acts as a full system administrator, so create one just for this connection and delete it in intelliHR when you stop using it. Your key is used only to call the intelliHR API on your behalf; it is never shown to anyone.

## Example requests

- Who is on extended leave right now?
- Which jobs end in the next 30 days?
- Show the open tasks for Jane Citizen.
- List everyone whose record changed in the last week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this intelliHR server only.

## Tools (26)

### Read only (19)

- `intellihr_list_people`: List people. List the people (employees) in intelliHR as at today: name, employee number, email, phone, addresses, emergency contact, employment status, their jobs (summary) and custom fields. Filter by name (matches any part of the name), email, employee number, job id, recently updated, or who is on extended leave. Health information is never returned.
- `intellihr_get_person`: Get person. One person's full record by id: names, date of birth, gender, employee number, contact details, addresses, emergency contact, employment status, jobs, work rights, user account and custom fields. Health information is never returned.
- `intellihr_list_person_documents`: List a person's documents. The documents stored on a person's record (file name, type, size, upload status and a download link). Contents are not read.
- `intellihr_list_person_skills`: List a person's skills. The skills assigned to a person (with their level and review details as intelliHR returns them). The whole list comes back at once.
- `intellihr_list_person_tasks`: List a person's tasks. Tasks (forms, reviews, check-ins, onboarding steps) for a person, by tab: DUE (default), ABOUT\_ME, ABOUT\_OTHERS, DONE or IGNORED.
- `intellihr_list_jobs`: List jobs. List jobs (roles people hold, past, current and future) as at today: person, position title, location, business unit and entity, supervisor, work type, FTE, remuneration schedule, start/end dates and status. Filter by person, job title, status (Current Job, Future Job, Ending Job, Past Job), work type, primary job, or upcoming/recent end dates.
- `intellihr_get_job`: Get job. One job by id with its person, position title, location, business unit, supervisor, pay grade, remuneration and dates.
- `intellihr_get_job_timeline`: Get job timeline. The upcoming changes and current information about a job (scheduled changes, end date).
- `intellihr_list_locations`: List locations. The organisation's locations (sites) with parent location, code, address, enabled flag and representatives.
- `intellihr_list_business_units`: List business units. The organisation's business units (departments, teams). Filter by name or identifier.
- `intellihr_list_business_entities`: List business entities. The organisation's business entities (legal employers).
- `intellihr_list_position_titles`: List position titles. The position titles (job names) defined in intelliHR. Filter by name.
- `intellihr_list_pay_grades`: List pay grades. The pay grades and their rates, optionally as at a date.
- `intellihr_list_users`: List users. The user accounts that can sign in to intelliHR: username, enabled flag, permission groups and the linked person.
- `intellihr_list_custom_field_definitions`: List custom field definitions. The custom fields defined in intelliHR (what each field on a person, job or location means and its type).
- `intellihr_list_reference_data`: List reference data. Look up one of intelliHR's reference lists: employment\_conditions, work\_classes, work\_types, work\_rights, recruitment\_sources, extended\_leave\_types, job\_change\_reasons, skill\_disciplines, training\_types, training\_providers, qualification\_types, qualification\_library\_items, onboarding\_templates, permission\_groups or representative\_types. Use it to find the ids and names other tools need.
- `intellihr_list_skills`: List skills. The skills catalogue, optionally only business-critical skills or one discipline.
- `intellihr_list_qualifications`: List qualifications. Qualification records held by people (licences, certificates) with status and dates. Filter by person, employee number or library item.
- `intellihr_list_trainings`: List trainings. Training records completed or booked by people, with provider, type and dates. Filter by training name, provider, type, employee number or email.

### Changes data (3)

- `intellihr_create_person`: Create person. WRITE: create a new person record in intelliHR (last name required). It creates the person only: no job, no user account and no welcome email is sent. A job is added separately in intelliHR. Check with list\_people first to avoid duplicates.
- `intellihr_update_person`: Update person. WRITE: change fields on an existing person (only the fields you pass change): names, date of birth, gender, employee number, title and emergency contact. Contact details, addresses and jobs are not changed by this tool.
- `intellihr_create_extended_leave`: Create extended leave. WRITE: record extended leave (parental, long service, unpaid, etc.) on an existing job. It changes the person's employment record and can trigger intelliHR workflows. The leave is created with the end date you give as expected; finalise it in intelliHR when the person returns. Find leave types with list\_reference\_data kind extended\_leave\_types.

### Your UsefulAPI plan (4)

- `intellihr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `intellihr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the intelliHR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `intellihr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for intelliHR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `intellihr_cancel_subscription`: Cancel the paid plan. Cancel every paid intelliHR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run intellihr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with intelliHR in Claude or ChatGPT?

See who is on extended leave right now. Find jobs that end soon. Review the tasks of a person by tab. Review skills, qualifications and training. Add a person or update a person's record. Record extended leave on a job. See [what you can do](https://usefulapi.io/intellihr/#uses) for the details.

### Is this an official intelliHR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by intelliHR. The server calls the intelliHR API with your own intelliHR access, so it sees only the data that your account can see.

### How do I connect intelliHR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **intelliHR by UsefulAPI** and the URL `https://intellihr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **intelliHR tenant** and **intelliHR access key**. Then turn on **intelliHR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http intellihr https://intellihr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/intellihr/#connect).

### How do I connect intelliHR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **intelliHR by UsefulAPI** and the URL `https://intellihr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **intelliHR tenant** and **intelliHR access key**. Then install **intelliHR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted intelliHR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **intelliHR tenant** and **intelliHR access key**. See [Before you connect](https://usefulapi.io/intellihr/#setup) for where to find them.

### Do I put my intelliHR key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **intelliHR tenant** and **intelliHR access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my intelliHR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the intelliHR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in intelliHR.

### Can the AI change my intelliHR data?

Yes, if you approve it. 3 of the 22 intelliHR tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`intellihr_usage_status` is free). They do not change the limits of the intelliHR API, which still apply. Each subscription covers this intelliHR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `intellihr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `intellihr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `intellihr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a intelliHR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `intellihr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [intelliHR MCP server page](https://usefulapi.io/intellihr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
