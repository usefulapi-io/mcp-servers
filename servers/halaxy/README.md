# Halaxy MCP server

> Read Halaxy patients, appointments, slots and invoices; create patients, appointments and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Halaxy).

- Server URL: https://halaxy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/halaxy/

## Connect Halaxy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Halaxy by UsefulAPI, URL https://halaxy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Halaxy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhalaxy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http halaxy https://halaxy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install halaxy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Halaxy by UsefulAPI' https://halaxy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add halaxy --url https://halaxy.usefulapi.io/mcp`, then `codex mcp login halaxy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Halaxy by UsefulAPI, URL https://halaxy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Halaxy by UsefulAPI, URL https://halaxy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://halaxy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Region**, **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Buy the API add-on under **Add-ons** (only the account owner can), then open **Developer** in Halaxy, create an API key and copy the Client ID and Client Secret ([Halaxy docs](https://developers.halaxy.com/docs/authentication)). Choose **UK and EU** if your practice is in the UK or EU, otherwise Australia and rest of world. Your credentials are used only to call the Halaxy API on your behalf; they are never shown to anyone.

## Example requests

- Which appointments does Dr Smith have tomorrow, and who are the patients?
- Find free 30-minute appointment times next week at the main clinic.
- List unpaid invoices from the last month with the amount owing.
- Book Jane Citizen in for a 1 hour appointment on Friday at 3pm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Halaxy server only.

## Tools (39)

### Read only (31)

- `halaxy_list_patients`: List or search patients. List or search patient records (demographics and contact details; HEALTH DATA). Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_practitioners`: List practitioners. List or search practitioners and administrators of the practice group (ids look like PR-12345). Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_practitioner_roles`: List practitioner roles (clinic locations). List or search practitioner roles: a practitioner's association with one clinic location (the id used when booking and for clinical notes). Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_organizations`: List organizations and clinics. List or search the practice group, its clinic locations, funders and external practices (practice group ids look like PG-12345). Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_appointments`: List appointments. List or search appointments (HEALTH DATA: names the patient). Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_schedules`: List practitioner schedules. List or search schedules: containers of bookable time slots per practitioner. Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_slots`: List time slots. List or search time slots of practitioner schedules (free or busy). Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_healthcare_services`: List appointment types. List or search appointment types used by the practice group, clinics and practitioners. Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_fees`: List fees. List or search fees (ChargeItemDefinition): the services and products a practice charges for. Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_coverage`: List patient coverage (claim details). List or search patients' health fund membership and claim details (HEALTH DATA). Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_invoices`: List invoices. List or search invoices of the practice group. Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_invoice_lines`: List invoice lines. List or search invoice lines: single fees on invoices. Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_payment_transactions`: List payment transactions. List or search payment transactions recorded on invoices. Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_referrals`: List referrals. List or search referrals from one healthcare provider to another (HEALTH DATA). Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_list_referral_definitions`: List referral templates. List or search referral templates with preset properties. Filters combine with AND. Paged: pass next\_page as page.
- `halaxy_get_patient`: Get a patient. Fetch a patient record (HEALTH DATA) by id.
- `halaxy_get_practitioner`: Get a practitioner. Fetch a practitioner or administrator by id.
- `halaxy_get_practitioner_role`: Get a practitioner role. Fetch a practitioner role at a clinic location by id.
- `halaxy_get_organization`: Get an organization. Fetch a practice group, clinic, funder or external practice by id.
- `halaxy_get_appointment`: Get an appointment. Fetch an appointment with its participants and statuses (HEALTH DATA) by id.
- `halaxy_get_schedule`: Get a schedule. Fetch a practitioner schedule by id.
- `halaxy_get_slot`: Get a time slot. Fetch a time slot by id.
- `halaxy_get_healthcare_service`: Get an appointment type. Fetch an appointment type by id.
- `halaxy_get_fee`: Get a fee. Fetch a fee (ChargeItemDefinition) by id.
- `halaxy_get_coverage`: Get patient coverage. Fetch a patient's coverage (claim details) record by id.
- `halaxy_get_invoice`: Get an invoice. Fetch an invoice by id.
- `halaxy_get_invoice_line`: Get an invoice line. Fetch an invoice line by id.
- `halaxy_get_payment_transaction`: Get a payment transaction. Fetch a payment transaction by id.
- `halaxy_get_referral`: Get a referral. Fetch a referral (HEALTH DATA) by id.
- `halaxy_get_referral_definition`: Get a referral template. Fetch a referral template by id.
- `halaxy_find_available_appointments`: Find available appointment times. Find free appointment times between start and end for a given duration, respecting each practitioner's online booking preferences (buffer time, lead time, advance booking limit). Narrow it with practitioner, practitioner\_role or organization.

### Changes data (4)

- `halaxy_create_patient`: Create a patient. Writes to the live Halaxy account. Creates a new patient record (always a new one: search with halaxy\_list\_patients first to avoid a duplicate). Pass managing\_organization (the practice group id, e.g. PG-12345, from halaxy\_list\_organizations) if Halaxy asks for it.
- `halaxy_create_appointment`: Book an appointment. Writes to the live Halaxy account. Books an appointment for a patient with a practitioner at a clinic (the practitioner role). Halaxy also creates the invoice, clinical note and reminder. Use halaxy\_find\_available\_appointments for free times. By default a double booking is refused (HTTP 409, nothing created).
- `halaxy_update_appointment_status`: Update an appointment status. Writes to the live Halaxy account. Sets the patient's status on an appointment (shown in the Halaxy calendar), for example arrived, attended, confirmed or cancelled. "cancelled (no charge)" also sets the invoice to $0. For a group appointment pass patient\_id to say whose status changes.
- `halaxy_create_clinical_note`: Create a draft clinical note. Writes to the live Halaxy account. Adds a clinical note to a patient's record as a DRAFT (preliminary); the practitioner reviews and publishes it in Halaxy. The author is a PractitionerRole (practitioner at a clinic). Only HTML text is supported.

### Your UsefulAPI plan (4)

- `halaxy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `halaxy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Halaxy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `halaxy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Halaxy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `halaxy_cancel_subscription`: Cancel the paid plan. Cancel every paid Halaxy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run halaxy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Halaxy in Claude or ChatGPT?

Find open appointment times. Browse schedules and time slots. List your appointment types and fees. See your practitioners and clinics. See [what you can do](https://usefulapi.io/halaxy/#uses) for the details.

### Is this an official Halaxy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Halaxy. The server calls the Halaxy API with your own Halaxy access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Halaxy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Halaxy by UsefulAPI** and the URL `https://halaxy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Region**, **Client ID** and **Client Secret**. Then turn on **Halaxy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http halaxy https://halaxy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/halaxy/#connect).

### How do I connect Halaxy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Halaxy by UsefulAPI** and the URL `https://halaxy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Region**, **Client ID** and **Client Secret**. Then install **Halaxy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Halaxy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Region**, **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/halaxy/#setup) for where to find them.

### Do I put my Halaxy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Region**, **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Halaxy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Halaxy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Halaxy.

### Can the AI change my Halaxy data?

Yes, if you approve it. 4 of the 35 Halaxy tools can create or change data. The other 31 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`halaxy_usage_status` is free). They do not change the limits of the Halaxy API, which still apply. Each subscription covers this Halaxy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `halaxy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `halaxy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `halaxy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Halaxy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `halaxy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Halaxy MCP server page](https://usefulapi.io/halaxy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
