# Open Dental MCP server

> Read appointments, open slots, providers, procedure codes and recalls in Open Dental. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Open Dental).

- Server URL: https://open-dental.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/open-dental/

## Connect Open Dental to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Open Dental by UsefulAPI, URL https://open-dental.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Open%20Dental%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fopen-dental.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http open-dental https://open-dental.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install open-dental@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Open Dental by UsefulAPI' https://open-dental.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add open-dental --url https://open-dental.usefulapi.io/mcp`, then `codex mcp login open-dental`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Open Dental by UsefulAPI, URL https://open-dental.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Open Dental by UsefulAPI, URL https://open-dental.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://open-dental.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Customer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

UsefulAPI issues the **customer key** for your practice: email **developers@usefulapi.io** with the practice name and we send it. Add it in Open Dental under **Setup \> Advanced Setup \> API** (Add Key, then enable the API; the eConnector must be running), then paste it here. The key is used only to call the Open Dental API on your behalf; it is never shown to anyone. All tools are read-only (the free ReadAll permission).

## Example requests

- Show today's appointments with patient names and operatories.
- Which patients are due for a recall this month and haven't been reminded?
- Find open 60-minute slots for Dr. Albert next week.
- Show patient 8's communication log for the last month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Open Dental server only.

## Tools (21)

### Read only (17)

- `opendental_get_api_permissions`: Get API permissions. The API permissions this customer key has (ReadAll, Appointments, Patients, ...), each true or false. The tools here only read, so ReadAll is the one they need. Use it to explain why a call is refused.
- `opendental_list_patients`: List patients. List patients with the fast search (name, birthdate, status, guarantor, primary provider, clinic, changed since). Names match partially, case-insensitive. Returns demographics, balances and contact data (protected health information); SSNs are removed. Page with limit/offset.
- `opendental_search_patients`: Search patients. Search patients the way Open Dental's Patient Select window does: by name, phone, email, address, city, state, chart number, birthdate or insurance subscriber id. Slower than opendental\_list\_patients on large databases; use it for phone, email and address lookups. Returns the Patient Select columns only (use opendental\_get\_patient for the full record).
- `opendental_get_patient`: Get patient. One patient's full record by PatNum: name, status, birthdate, contact details, balances, providers, preferred contact methods, urgent notes. SSN is removed.
- `opendental_get_patient_notes`: Get patient notes. A patient's note fields: family financial, medical, service, medical complete, treatment (odontogram) notes and the emergency contact (ICE name and phone).
- `opendental_list_appointments`: List appointments. List appointments, filtered by patient, status, operatory, a day or a date range, clinic, appointment type, or changed since. Each has AptNum, PatNum, status, AptDateTime, pattern, provider, operatory, note and procedures. Use `date` for one day (e.g. today's schedule) or date\_start/date\_end for a range.
- `opendental_get_appointment`: Get appointment. One appointment by AptNum, with its patient, time, provider, operatory, status, confirmation, note and procedures.
- `opendental_list_asap_appointments`: List ASAP appointments. The ASAP list: appointments whose priority is ASAP (patients who want an earlier time). ClinicNum is required when the office uses clinics (use 0 for no clinic).
- `opendental_find_open_slots`: Find open appointment slots. Open schedule slots for a provider and operatory (like the Appointments module search): each has DateTimeStart, DateTimeEnd, ProvNum and OpNum. Dates must be today or later; the default is the next 14 days.
- `opendental_list_providers`: List providers. Providers (dentists, hygienists, billing entities) with ProvNum, abbreviation, name, specialty, status and hidden flags. SSN/TIN is removed. Optionally only providers usable at one clinic, or only those changed since a time (not both).
- `opendental_list_operatories`: List operatories. Operatories (treatment rooms) with OperatoryNum, name, abbreviation, assigned dentist and hygienist, clinic and hidden flag.
- `opendental_list_clinics`: List clinics. All non-hidden clinics (locations) with address, billing address and phone. An empty list means the office does not use the Clinics feature.
- `opendental_list_appointment_types`: List appointment types. Appointment types (AppointmentTypeNum, name, default pattern, required procedure codes, hidden flag).
- `opendental_list_procedure_codes`: List procedure codes. The office's procedure codes (CodeNum, ADA code, description, category, treatment area, hygiene flag). Use CodeNum to filter procedure logs. Page with limit/offset.
- `opendental_list_procedure_logs`: List procedures. Procedure log entries (treatment-planned, complete, existing, referred, deleted) filtered by patient, appointment, date, status, clinic, procedure code or creation time. Each has ProcNum, PatNum, ProcDate, fee, tooth, surface, status, provider and code. Page with limit/offset.
- `opendental_list_commlogs`: List communication log entries. Communication log entries (calls, texts, emails, letters) for a patient or changed since a time: CommlogNum, PatNum, date, mode, sent or received, note. Page with limit/offset.
- `opendental_list_recalls_due`: List recalls due. The Recall List as in Open Dental's Appointment module: patients due for recall (prophy, perio) with due date, interval, reminders sent, last reminder, preferred contact and status. Defaults follow the office's recall preferences. Page with limit/offset.

### Your UsefulAPI plan (4)

- `opendental_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `opendental_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Open Dental tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `opendental_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Open Dental (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `opendental_cancel_subscription`: Cancel the paid plan. Cancel every paid Open Dental subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run opendental\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Open Dental in Claude or ChatGPT?

Find open chair time for a provider. Map the office setup before a schedule change. Check the procedure codes behind each appointment type. Explain a refused call with the API permissions. See [what you can do](https://usefulapi.io/open-dental/#uses) for the details.

### Is this an official Open Dental product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Open Dental. The server calls the Open Dental API with your own Open Dental access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Open Dental to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Open Dental by UsefulAPI** and the URL `https://open-dental.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Customer API key**. Then turn on **Open Dental by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http open-dental https://open-dental.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/open-dental/#connect).

### How do I connect Open Dental to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Open Dental by UsefulAPI** and the URL `https://open-dental.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Customer API key**. Then install **Open Dental by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Open Dental MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Customer API key**. See [Before you connect](https://usefulapi.io/open-dental/#setup) for where to find it.

### Do I put my Open Dental key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Customer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Open Dental credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Open Dental API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Open Dental.

### Can the AI change my Open Dental data?

All 17 Open Dental tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`opendental_usage_status` is free). They do not change the limits of the Open Dental API, which still apply. Each subscription covers this Open Dental server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `opendental_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `opendental_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `opendental_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Open Dental tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `opendental_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Open Dental MCP server page](https://usefulapi.io/open-dental/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
