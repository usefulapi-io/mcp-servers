# splose MCP server

> Read splose patients, appointments, invoices, cases; book and cancel appointments, record payments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by splose).

- Server URL: https://splose.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/splose/

## Connect splose to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name splose by UsefulAPI, URL https://splose.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=splose%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsplose.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http splose https://splose.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install splose@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'splose by UsefulAPI' https://splose.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add splose --url https://splose.usefulapi.io/mcp`, then `codex mcp login splose`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name splose by UsefulAPI, URL https://splose.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name splose by UsefulAPI, URL https://splose.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://splose.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Splose API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The workspace owner requests API access from splose Support (paid plans only), then creates the key in splose under **My account, API**. The key acts with the permissions of the user who owns it. Pick the region your splose account is hosted in (Australia, or the UK for api-uk.splose.com). Patient records are health data: your key is used only to call the Splose API on your behalf and is never shown to anyone.

## Example requests

- Which appointments does the clinic have tomorrow, and with whom?
- Which invoices are still awaiting payment, oldest first?
- Find the next free slot this week for an initial assessment with Dr Smith.
- Which funding cases expire in the next 30 days?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this splose server only.

## Tools (40)

### Read only (29)

- `splose_get_account`: Get the account behind the API key. The organisation and the practitioner who owns the API key, plus the key's expiry date. Good first call.
- `splose_list_patients`: List patients. Patients (clients) of the practice, filtered, in id order, as short rows: id, name, email, birthdate, phones, tags, alert, archived. Use splose\_get\_patient for the full record. HEALTH DATA: only look people up when the user asks.
- `splose_get_patient`: Get a patient. One patient in full: contact details, address, NDIS number and plan info, Medicare/health fund, emergency contact, tags and custom fields. HEALTH DATA.
- `splose_list_appointments`: List appointments. Appointments in id order: start/end (UTC), service, location, practitioner, price, note and the per-patient status (Arrived, Did not arrive, Cancelled, Completed, cancellation reason, invoice id). Filter by time window, patient, practitioner or status.
- `splose_get_appointment`: Get an appointment. One appointment in full, with each patient's status, case, invoice and cancellation details.
- `splose_list_practitioners`: List practitioners. Practitioners (staff): name, email, profession, role, active flag, online-booking flag, timezone and their location/service connections.
- `splose_get_practitioner`: Get a practitioner. One practitioner in full, including provider numbers and connections.
- `splose_list_locations`: List locations. Practice locations: title, address, phone, email, timezone, online-booking flag and the ids of the services offered there.
- `splose_get_location`: Get a location. One location in full.
- `splose_list_services`: List services. The service catalogue: name, type, code, duration (minutes), unit (Hour or Each), price, tax type, group size and tags.
- `splose_get_service`: Get a service. One service in full, including provider-travel pricing.
- `splose_list_contacts`: List contacts. Contacts (GPs, plan managers, referrers, invoice recipients): name, type, email, address, phones and the ids of their patients, invoices and cases.
- `splose_get_contact`: Get a contact. One contact in full.
- `splose_list_cases`: List cases. Cases (funding referrals and plans): case number, budget, hours or appointment allowance, issue and expiry dates, tracking type, open flag and utilisation alert. HEALTH/FUNDING DATA.
- `splose_get_case`: Get a case. One case in full, with its appointment connections.
- `splose_list_invoices`: List invoices. Invoices: number, issue/due dates, patient, contact, location, practitioner, subtotal, tax, total, paid amount, status (Draft, Awaiting Payment, Paid), line items and payment ids. Use status=Awaiting Payment for what is owed.
- `splose_get_invoice`: Get an invoice. One invoice in full with its line items and payments.
- `splose_list_payments`: List payments. Payments received: payment number, amount, date, patient, location, payment method, the invoices each payment settles and credit allocations.
- `splose_get_payment`: Get a payment. One payment in full.
- `splose_list_payment_methods`: List payment methods. Payment methods (cash, card, bank transfer and so on) with their ids, needed to record a payment.
- `splose_list_credit_notes`: List credit notes. Credit notes: number, invoice, patient, subtotal, tax, total, sent status, items and allocations.
- `splose_list_waitlist`: List waitlist items. Waitlist entries: patient, practitioner, location, wanted services, preferred days and time, tags and active flag.
- `splose_list_patient_forms`: List patient forms. Forms sent to patients: title, status (Incomplete, In progress, Completed), patient, appointment, template and submission time. The form content is included.
- `splose_list_support_activities`: List support activities. Non-appointment billable activities (NDIS support activities): patient, practitioner, service, item code, quantity, price, invoice id.
- `splose_list_busy_times`: List busy times. Blocked-out time in practitioner calendars (leave, admin time): start/end, location, practitioners, type and note.
- `splose_list_cancellation_reasons`: List cancellation reasons. Cancellation reasons with their ids, needed to cancel an appointment.
- `splose_list_custom_fields`: List patient custom fields. The custom fields defined for patients: id, name, type (short text, dropdown, date and so on), required flag and options.
- `splose_get_practitioner_availability`: Get a practitioner's availability. A practitioner's working-hours availability per date and location (start/end time, weekly or fortnightly repeat). The window is at most 100 days. This is the roster, not the open slots: use splose\_find\_free\_slots for bookable times.
- `splose_find_free_slots`: Find free appointment slots. Bookable free slots for one or more practitioners at a location for one patient service, between from and to (the window is at most 7 days). Returns, per practitioner, the start/end of each open slot in UTC. Read-only.

### Changes data (7)

- `splose_create_appointment`: Create an appointment. WRITE: books ONE appointment for one patient with one practitioner, service and location, from start to end (UTC). Splose may send the patient its normal booking confirmation or reminders according to the practice's settings, and the appointment can later be invoiced. Check splose\_find\_free\_slots first. Not idempotent: calling twice books twice.
- `splose_update_appointment`: Update (reschedule) an appointment. WRITE: changes the time, service, location, practitioner, case or patient of ONE existing appointment; send only the fields to change. Splose may notify the patient of a change according to the practice's settings. Same input twice gives the same result.
- `splose_cancel_appointment`: Cancel an appointment. WRITE: cancels ONE appointment with a cancellation reason (ids from splose\_list\_cancellation\_reasons) and an optional note. The reason's billable rate may create a cancellation charge, and the patient may be notified per the practice's settings. For a group appointment pass patient\_id to cancel only that patient's place; without it the whole appointment is cancelled. Cannot be undone through this server: confirm with the user first and pass confirm: true.
- `splose_mark_patient_arrived`: Mark a patient as arrived. WRITE: marks the patient of ONE appointment as arrived (check-in). For a group appointment pass patient\_id to mark just that patient. Marking twice has the same effect.
- `splose_create_patient`: Create a patient. WRITE: adds ONE new patient record (first and last name required). Search with splose\_list\_patients first to avoid a duplicate. Patient messaging follows the practice's settings and communicationPreference. Not idempotent: calling twice creates two patients. HEALTH DATA: only enter what the user supplied.
- `splose_create_contact`: Create a contact. WRITE: adds ONE contact (GP, plan manager, referrer, payer). type, name and email are required (type is Splose's contact type, e.g. Standard; see splose\_list\_contacts for the values in use). Not idempotent: calling twice creates two contacts.
- `splose_record_payment`: Record a payment against an invoice. WRITE, MONEY: records ONE payment received (cash, card, transfer) against ONE invoice; it moves the invoice towards Paid and is shown in the patient's account. It does NOT charge anyone's card. amount must not exceed what is owed (check splose\_get\_invoice). Not idempotent: calling twice records two payments, and this server cannot delete a payment, so confirm the details with the user first and pass confirm: true. Ids come from splose\_get\_invoice and splose\_list\_payment\_methods.

### Your UsefulAPI plan (4)

- `splose_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `splose_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Splose tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `splose_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Splose (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `splose_cancel_subscription`: Cancel the paid plan. Cancel every paid Splose subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run splose\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with splose in Claude or ChatGPT?

Find open slots and review practitioner working hours. Review the appointments in a time window. List practitioners, locations and services. Find invoices that are awaiting payment. Check blocked-out time in practitioner calendars. Record a payment against an invoice. See [what you can do](https://usefulapi.io/splose/#uses) for the details.

### Is this an official splose product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by splose. The server calls the splose API with your own splose access, so it sees only the data that your account can see.

### How do I connect splose to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **splose by UsefulAPI** and the URL `https://splose.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Splose API key** and **Region**. Then turn on **splose by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http splose https://splose.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/splose/#connect).

### How do I connect splose to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **splose by UsefulAPI** and the URL `https://splose.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Splose API key** and **Region**. Then install **splose by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted splose MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Splose API key** and **Region**. See [Before you connect](https://usefulapi.io/splose/#setup) for where to find them.

### Do I put my splose key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Splose API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my splose credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the splose API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in splose.

### Can the AI change my splose data?

Yes, if you approve it. 7 of the 36 splose tools can create or change data. The other 29 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`splose_usage_status` is free). They do not change the limits of the splose API, which still apply. Each subscription covers this splose server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `splose_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `splose_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `splose_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a splose tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `splose_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [splose MCP server page](https://usefulapi.io/splose/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
