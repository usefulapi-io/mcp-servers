# Feegow MCP server

> Read clinic appointments, patients and finances; manage bookings and patient registration. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Feegow).

- Server URL: https://feegow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/feegow/

## Connect Feegow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Feegow by UsefulAPI, URL https://feegow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Feegow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffeegow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http feegow https://feegow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install feegow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Feegow by UsefulAPI' https://feegow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add feegow --url https://feegow.usefulapi.io/mcp`, then `codex mcp login feegow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Feegow by UsefulAPI, URL https://feegow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Feegow by UsefulAPI, URL https://feegow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://feegow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Feegow API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The clinic's **master user** creates it in Feegow Clinic: **Configurações → Outras Configurações → API Pública → Gerar novo Token**. Use the padlock next to the token to limit what it may do (a separate token for this connection is recommended). Patient and appointment records are health data. Only connect records you are authorized to process through your chosen AI client and its LLM provider; those records, contacts and financial details can reach them. API credentials are not sent to the LLM. Tools can create, move, cancel or change appointments (potentially notifying patients through the clinic’s SMS/email/WhatsApp automation) and create or update patient registration details. No payments, clinical record changes or prescriptions are exposed. Writes are never automatically retried. Revoke the dedicated token to stop access. Billing identity uses a visible clinic CNPJ or the token; changing token permissions, units or keys may change it.

## Example requests

- Which appointments does Dr. Silva have tomorrow, and which are not yet confirmed?
- Find the next free slots for a dermatology consultation this week.
- Book patient 6563 with professional 10 on 2026-11-03 at 15:00.
- List this month's receivable invoices.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Feegow clinic, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Feegow clinic, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Feegow clinic, 1,000,000 tool calls / month

Each paid plan covers this Feegow server only.

## Tools (30)

### Read only (20)

- `feegow_list_units`: List units (branches). The clinic's main unit (matriz, unidade\_id 0) and its branches, with trade name, CNPJ, address and contacts. Use the unit ids to filter other tools.
- `feegow_list_locations`: List locations (rooms). Rooms/locations registered in each unit (id, name, unidade\_id). The location id is needed to create appointments.
- `feegow_list_specialties`: List specialties. Medical specialties offered, with their default consultation procedure ids and whether they show in online booking.
- `feegow_list_professionals`: List professionals. Doctors and other professionals (names and ids), active or inactive, optionally by unit or specialty.
- `feegow_get_professional`: Get professional. One professional's details and specialties.
- `feegow_list_professional_insurances`: List insurances a professional accepts. Health insurances (convênios) accepted by one professional.
- `feegow_list_insurances`: List insurances (convênios). All accepted health insurances with their plans.
- `feegow_list_procedure_types`: List procedure types. Procedure types (consultation, exam, surgery, return...) and their ids, used by feegow\_list\_procedures.
- `feegow_list_procedures`: List procedures. Procedures (consultations, exams...) with price IN CENTS (R$ 12.00 = 1200), duration and online-booking flag. Give a procedure type (see feegow\_list\_procedure\_types) or one procedure id; optionally narrow by name, unit, specialty, professional, patient or price table.
- `feegow_list_appointment_statuses`: List appointment statuses. Appointment status ids and names (booked, confirmed, in service, attended, no-show, cancelled...), used to filter and update appointments.
- `feegow_list_appointment_reasons`: List cancel/reschedule reasons. Reasons (motivos) that cancel or reschedule an appointment can carry; the id is required by feegow\_cancel\_appointment and feegow\_reschedule\_appointment.
- `feegow_list_booking_channels`: List booking channels. Channels an appointment can be booked through (online booking, clinic...).
- `feegow_list_patient_sources`: List patient sources. Patient acquisition sources (origens) and their ids, used when creating a patient.
- `feegow_list_appointments`: List appointments. Appointments in a date range (or one appointment by id), filtered by professional, patient, unit, location, specialty, channel, procedure or status. Paged: pass the previous reply's next\_start. Health data: contains patient ids.
- `feegow_get_available_schedule`: Find open appointment slots. Free appointment times for a specialty or a procedure between two dates, optionally for one professional, unit or insurance. Use before feegow\_create\_appointment.
- `feegow_list_patients`: List patients. Registered patients, filtered by phone, CPF, source, birthday (dd-mm) or last-changed date. Health data (LGPD): returns names, contacts and CPF. Paged: pass the previous reply's next\_offset.
- `feegow_get_patient`: Get patient. One patient by id or CPF: name, birth date, contacts, address, insurance. Health data (LGPD). Feegow caches reads for 5 minutes; set fresh=true right after an edit.
- `feegow_list_patient_dependents`: List patient dependents. Dependents registered under one patient. Health data (LGPD).
- `feegow_list_proposals`: List proposals (quotes). Treatment/procedure proposals with values in REAIS (R$): for one patient, and/or created (or last changed) in a date range. Give patient\_id, or both dates.
- `feegow_list_invoices`: List invoices (receivables and payables). Financial invoices (contas) in a date range: receivables (C) or payables (D), with value, description, payer/payee, invoice number and payment details. Optionally one unit, invoice or appointment. Financial data.

### Changes data (6)

- `feegow_create_appointment`: Create appointment. WRITE: books a new appointment in the clinic's agenda (not in the past). Check feegow\_get\_available\_schedule first; a taken slot or unknown patient is refused. Feegow may notify the patient (SMS/e-mail/WhatsApp) according to the clinic's own automation settings. valor is in CENTS and must be 0 with insurance.
- `feegow_reschedule_appointment`: Reschedule appointment. WRITE: moves an existing appointment to a new date and time (the old slot is released). A reason id is required (feegow\_list\_appointment\_reasons). Feegow may notify the patient according to the clinic's settings.
- `feegow_cancel_appointment`: Cancel appointment. WRITE: cancels an existing appointment (it cannot be restored through the API; book a new one instead). A reason id is required (feegow\_list\_appointment\_reasons). Feegow may notify the patient according to the clinic's settings.
- `feegow_update_appointment_status`: Update appointment status. WRITE: sets an appointment's status (for example confirmed, waiting, attended, no-show) and adds a note to the agenda. Status ids: feegow\_list\_appointment\_statuses. To cancel or move an appointment use the cancel/reschedule tools.
- `feegow_create_patient`: Create patient. WRITE: registers a new patient and returns the patient\_id. Feegow does not duplicate: when a patient with the same CPF and birth date (or, without a CPF, the same name plus mobile, e-mail or birth date) exists, that patient's id is returned and nothing is created. Set no\_cpf=true for a patient without CPF. Health data (LGPD): only register data the patient gave the clinic.
- `feegow_update_patient`: Update patient. WRITE: changes a patient's registration data. Only the fields you pass are sent; they overwrite stored values. CPF can only be set when absent, never replaced after registration (vendor rejects a different existing CPF). Health data (LGPD). Feegow caches reads for 5 minutes (use fresh=true in feegow\_get\_patient to see the change).

### Your UsefulAPI plan (4)

- `feegow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `feegow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Feegow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `feegow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Feegow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `feegow_cancel_subscription`: Cancel the paid plan. Cancel every paid Feegow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run feegow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Feegow in Claude or ChatGPT?

Review the clinic agenda. Find available appointment times. Book an appointment. Reschedule a booking. Review clinic invoices. See [what you can do](https://usefulapi.io/feegow/#uses) for the details.

### Is this an official Feegow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Feegow. The server calls the Feegow API with your own Feegow access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Feegow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Feegow by UsefulAPI** and the URL `https://feegow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Feegow API token**. Then turn on **Feegow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http feegow https://feegow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/feegow/#connect).

### How do I connect Feegow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Feegow by UsefulAPI** and the URL `https://feegow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Feegow API token**. Then install **Feegow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Feegow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Feegow API token**. See [Before you connect](https://usefulapi.io/feegow/#setup) for where to find it.

### Do I put my Feegow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Feegow API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Feegow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Feegow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Feegow.

### Can the AI change my Feegow data?

Yes, if you approve it. 6 of the 26 Feegow tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`feegow_usage_status` is free). They do not change the limits of the Feegow API, which still apply. Each subscription covers this Feegow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `feegow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `feegow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `feegow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Feegow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `feegow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Feegow MCP server page](https://usefulapi.io/feegow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
