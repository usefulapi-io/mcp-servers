# Semble MCP server

> Read Semble patients, bookings, invoices and products; create patients and tasks, label patients. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Semble).

- Server URL: https://semble.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/semble/

## Connect Semble to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Semble by UsefulAPI, URL https://semble.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Semble%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsemble.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http semble https://semble.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install semble@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Semble by UsefulAPI' https://semble.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add semble --url https://semble.usefulapi.io/mcp`, then `codex mcp login semble`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Semble by UsefulAPI, URL https://semble.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Semble by UsefulAPI, URL https://semble.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://semble.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Semble API token** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Semble open **Settings** and generate an API token (see [Semble API authentication](https://docs.semble.io/docs/authentication/)). Give it only the permissions you want to share. Choose **Sandbox** only for a token created in the Semble sandbox. Your token is stored encrypted and used only to call the Semble API on your behalf; it is never shown to anyone.

## Example requests

- Which appointments does my practice have booked tomorrow?
- Find the patient Jane Doe and show her recent bookings.
- List the outstanding invoices from the last month.
- Create a recall task for Dr Patel about patient 1234, due next Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Semble server only.

## Tools (23)

### Read only (15)

- `semble_get_practice`: Get the practice. The practice the API token belongs to: name, timezone, locations, appointment types and medical specialties. A good first call to check the connection.
- `semble_list_patients`: List or search patients. Patients of the practice (personal and health data). `search` matches name, email, phone or date of birth. Returns id, name, date of birth, contact details and status, plus pageInfo.hasMore for the next page.
- `semble_get_patient`: Get a patient. One patient by id (personal data): demographics, phones, address, numbers, custom attributes, labels, comments and status. Appointments, invoices and tasks have their own tools.
- `semble_list_patient_bookings`: List a patient's bookings. The bookings (appointments) of one patient between two dates, with doctor, location, appointment type and status. Both dates are required (YYYY-MM-DD).
- `semble_list_bookings`: List bookings. Bookings (appointments) of the whole practice. With a date range, a booking is included if it starts or ends inside it. Returns patient, doctor, location, appointment type, status and journey (arrived, consultation, departed, dna).
- `semble_get_booking`: Get a booking. One booking by id, with patient, doctor, location, appointment type, status and journey.
- `semble_list_users`: List users (staff). Staff users of the practice (clinicians and admin): name, email, role, qualifications and specialties. Use the ids for bookings and tasks.
- `semble_get_user`: Get a user (staff). One staff user by id.
- `semble_list_products`: List products and services. The practice's price list: appointment types, services and stock items, with price, cost, duration and stock level. `search` matches the item code or name.
- `semble_get_product`: Get a product or service. One product, service or appointment type by id.
- `semble_list_invoices`: List invoices. Invoices whose invoice date is inside a date range, with patient, totals and what is outstanding. Filter by status (active or cancelled) and paid\_or\_outstanding. Monetary amounts are in the practice currency.
- `semble_get_invoice`: Get an invoice. One invoice by id, with its line items, totals and what is outstanding.
- `semble_list_contacts`: List contacts. Contacts of the practice (referring doctors, insurers and other payors). `search` matches name, email, phone, specialty and numbers.
- `semble_list_tasks`: List tasks. Practice tasks, filtered by patient, status, priority, type or assignee. Returns subject, due date, priority, assignee and patient.
- `semble_list_labels`: List patient labels. The labels that can be put on patients (id, title, colour). Use the id with semble\_add\_patient\_label.

### Changes data (4)

- `semble_create_task`: Create a task (WRITE). Creates a task in Semble assigned to a staff user (get ids from semble\_list\_users), optionally about a patient, with a due date, priority and type. Creates a new record each time it is called.
- `semble_update_task`: Update a task (WRITE). Changes a task: close or reopen it (status), reassign it, move the due date, or edit subject, priority and notes. Only the fields you pass are changed.
- `semble_add_patient_label`: Add a label to a patient (WRITE). Puts an existing label on a patient (label ids from semble\_list\_labels). Adds only; nothing is removed.
- `semble_create_patient`: Create a patient (WRITE). Creates a new patient record (personal data) from the details you give. It does not check for an existing patient: search with semble\_list\_patients first to avoid a duplicate.

### Your UsefulAPI plan (4)

- `semble_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `semble_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Semble tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `semble_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Semble (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `semble_cancel_subscription`: Cancel the paid plan. Cancel every paid Semble subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run semble\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Semble in Claude or ChatGPT?

Review the practice setup. Check the price list. Look up staff and clinicians. Find referrers and payors. Keep admin tasks moving. See [what you can do](https://usefulapi.io/semble/#uses) for the details.

### Is this an official Semble product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Semble. The server calls the Semble API with your own Semble access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Semble to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Semble by UsefulAPI** and the URL `https://semble.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Semble API token** and **Environment**. Then turn on **Semble by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http semble https://semble.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/semble/#connect).

### How do I connect Semble to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Semble by UsefulAPI** and the URL `https://semble.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Semble API token** and **Environment**. Then install **Semble by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Semble MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Semble API token** and **Environment**. See [Before you connect](https://usefulapi.io/semble/#setup) for where to find them.

### Do I put my Semble key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Semble API token** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Semble credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Semble API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Semble.

### Can the AI change my Semble data?

Yes, if you approve it. 4 of the 19 Semble tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`semble_usage_status` is free). They do not change the limits of the Semble API, which still apply. Each subscription covers this Semble server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `semble_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `semble_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `semble_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Semble tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `semble_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Semble MCP server page](https://usefulapi.io/semble/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
