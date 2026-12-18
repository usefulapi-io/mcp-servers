# Elation Health MCP server

> Read Elation Health patients, appointments, problems, allergies, medications, notes and vitals. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Elation Health).

- Server URL: https://elation-health.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/elation-health/

## Connect Elation Health to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Elation Health by UsefulAPI, URL https://elation-health.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Elation%20Health%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Felation-health.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http elation-health https://elation-health.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install elation-health@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Elation Health by UsefulAPI' https://elation-health.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add elation-health --url https://elation-health.usefulapi.io/mcp`, then `codex mcp login elation-health`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Elation Health by UsefulAPI, URL https://elation-health.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Elation Health by UsefulAPI, URL https://elation-health.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://elation-health.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A practice admin creates the key pair in Elation → **Settings → API Access** (choose **Elation APIv2**, not FHIR) and can narrow its scopes to read-only. Sandbox keys only work with Sandbox, production keys only with Production. Your credentials are used only to call the Elation API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- What appointments do we have scheduled tomorrow?
- List the active problems and allergies for patient Jane Smith.
- Show the visit notes and vital signs for patient ID 123.
- Which physicians work at our practice and what are their specialties?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per practice, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per practice, 100,000 tool calls / month
- Max: $95/mo · $950/yr per practice, 1,000,000 tool calls / month

Each paid plan covers this Elation Health server only.

## Tools (18)

### Read only (14)

- `elationhealth_list_patients`: List patients. Search the practice's patient charts (PHI): id, name, date of birth, sex, contact details, address, status. First and last name match exactly (case-insensitive, no partial names). The SSN is redacted.
- `elationhealth_get_patient`: Get a patient. Get one patient chart header by id (PHI): demographics, contact details, address, insurance, emergency contact, primary physician, tags. The SSN is redacted.
- `elationhealth_list_appointments`: List appointments. List appointments and calendar time slots, filterable by date range, patient, physician and practice. Each has the scheduled date, duration, status, reason, patient, physician and service location.
- `elationhealth_get_appointment`: Get an appointment. Get one appointment by id: scheduled date, duration, status, reason, instructions, patient, physician, practice, service location, telehealth and billing details.
- `elationhealth_list_appointment_types`: List appointment types. List the appointment types (visit reasons with default duration) a practice offers.
- `elationhealth_list_practices`: List practices. List the practices this API key can access: id, name, address, status, time zone, physicians and service locations.
- `elationhealth_list_physicians`: List physicians. List the practice's physicians (providers): id, name, NPI, specialty, credentials, license, practice, user id.
- `elationhealth_list_problems`: List a patient's problems. List one patient's problem list (PHI): description, ICD-9/ICD-10/SNOMED codes, status (Active, Controlled, Resolved), start and resolved dates, synopsis.
- `elationhealth_list_allergies`: List a patient's allergies. List one patient's allergies (PHI): allergen name, reaction, severity, status, start date.
- `elationhealth_list_medications`: List a patient's medications. List one patient's medication documents (PHI): drug name, strength, directions, quantity, authorized refills, prescribing physician, start date, and the discontinue order if any. Current and discontinued entries both appear unless you filter.
- `elationhealth_list_visit_notes`: List a patient's visit notes. List one patient's visit notes (PHI): visit date, type, physician, signed state and the note body (bullets by category such as Subjective, Objective, Assessment, Plan). Filter by signed date or last change.
- `elationhealth_get_visit_note`: Get a visit note. Get one visit note by id (PHI): visit date, type, physician, signed state and the full note body.
- `elationhealth_list_non_visit_notes`: List a patient's non-visit notes. List one patient's non-visit notes (PHI): free-text chart notes outside a visit, such as phone calls and administrative notes.
- `elationhealth_list_vitals`: List a patient's vitals. List one patient's vital signs (PHI): height, weight, BMI, blood pressure, heart rate, respiratory rate, temperature, oxygen saturation, pain, with chart dates.

### Your UsefulAPI plan (4)

- `elationhealth_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `elationhealth_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Elation Health tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `elationhealth_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Elation Health (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `elationhealth_cancel_subscription`: Cancel the paid plan. Cancel every paid Elation Health subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run elationhealth\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Elation Health in Claude or ChatGPT?

List the physicians and their specialties. Check the practices and service locations you can access. See which appointment types the practice offers. See [what you can do](https://usefulapi.io/elation-health/#uses) for the details.

### Is this an official Elation Health product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Elation Health. The server calls the Elation Health API with your own Elation Health access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Elation Health to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Elation Health by UsefulAPI** and the URL `https://elation-health.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID**, **Client secret** and **Environment**. Then turn on **Elation Health by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http elation-health https://elation-health.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/elation-health/#connect).

### How do I connect Elation Health to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Elation Health by UsefulAPI** and the URL `https://elation-health.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID**, **Client secret** and **Environment**. Then install **Elation Health by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Elation Health MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID**, **Client secret** and **Environment**. See [Before you connect](https://usefulapi.io/elation-health/#setup) for where to find them.

### Do I put my Elation Health key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Elation Health credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Elation Health API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Elation Health.

### Can the AI change my Elation Health data?

All 14 Elation Health tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`elationhealth_usage_status` is free). They do not change the limits of the Elation Health API, which still apply. Each subscription covers this Elation Health server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `elationhealth_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `elationhealth_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `elationhealth_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Elation Health tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `elationhealth_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Elation Health MCP server page](https://usefulapi.io/elation-health/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
