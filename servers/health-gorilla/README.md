# Health Gorilla MCP server

> Query Health Gorilla FHIR patients, conditions, medications and lab results. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Health Gorilla).

- Server URL: https://health-gorilla.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/health-gorilla/

## Connect Health Gorilla to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Health Gorilla by UsefulAPI, URL https://health-gorilla.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Health%20Gorilla%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhealth-gorilla.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http health-gorilla https://health-gorilla.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install health-gorilla@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Health Gorilla by UsefulAPI' https://health-gorilla.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add health-gorilla --url https://health-gorilla.usefulapi.io/mcp`, then `codex mcp login health-gorilla`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Health Gorilla by UsefulAPI, URL https://health-gorilla.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Health Gorilla by UsefulAPI, URL https://health-gorilla.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://health-gorilla.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Health Gorilla access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Health Gorilla issues these to partners — mint one via the JWT-bearer grant at **/oauth/token**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the patient record for Jane Smith born 1985-04-12.
- What medications is Jane Smith currently prescribed?
- List Jane Smith's allergies and immunizations.
- Show Jane Smith's lab results from the last 6 months.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Health Gorilla server only.

## Tools (20)

### Read only (14)

- `healthgorilla_find_patients`: Find patients. Search for patients by demographics. FHIR: GET /Patient?given=&family=&birthdate=&identifier=. Returns a FHIR searchset Bundle. Use the returned Patient id with the other tools.
- `healthgorilla_get_patient`: Get patient. Read a single patient by id. FHIR: GET /Patient/{id}. Returns a FHIR Patient resource.
- `healthgorilla_get_patient_everything`: Get patient $everything. Fetch the comprehensive record for a patient as a FHIR Bundle. FHIR: GET /Patient/{id}/$everything. Optionally scope by \_since and page with \_count.
- `healthgorilla_list_conditions`: List conditions. List a patient's conditions/problems. FHIR: GET /Condition?patient={id}. Returns a FHIR searchset Bundle.
- `healthgorilla_list_medications`: List medications. List a patient's medication requests/prescriptions. FHIR: GET /MedicationRequest?patient={id}. Returns a FHIR searchset Bundle.
- `healthgorilla_list_allergies`: List allergies. List a patient's allergies/intolerances. FHIR: GET /AllergyIntolerance?patient={id}. Returns a FHIR searchset Bundle.
- `healthgorilla_list_immunizations`: List immunizations. List a patient's immunizations. FHIR: GET /Immunization?patient={id}. Returns a FHIR searchset Bundle.
- `healthgorilla_list_observations`: List observations. List a patient's observations (labs, vitals). FHIR: GET /Observation?patient={id}. Filter by category (e.g. laboratory, vital-signs), LOINC code, or date. Returns a FHIR searchset Bundle.
- `healthgorilla_list_diagnostic_reports`: List diagnostic reports. List a patient's diagnostic reports (lab panels, imaging). FHIR: GET /DiagnosticReport?patient={id}. Returns a FHIR searchset Bundle.
- `healthgorilla_list_documents`: List documents. List a patient's document references (C-CDA, notes, etc). FHIR: GET /DocumentReference?patient={id}. Each entry points at a Binary you can fetch with healthgorilla\_get\_binary.
- `healthgorilla_get_coverage`: Get coverage. List a patient's insurance coverage. FHIR: GET /Coverage?patient={id}. Returns a FHIR searchset Bundle.
- `healthgorilla_get_binary`: Get binary (document content). Retrieve raw document content by Binary id. FHIR: GET /Binary/{id}. Content may be a FHIR Binary JSON resource, XML C-CDA, or base64 — returned as-is (raw text if not JSON).
- `healthgorilla_poll_query_status`: Poll query status. Poll a RequestResult URL returned by healthgorilla\_start\_patient360\_query. HTTP 202 = still processing, 200 = done (returns retrieval metrics: organizationsTotal, documentsFound, documentsImported, documentsSkipped, documentsFailed). Returns { status, body }.
- `healthgorilla_fhir_search`: Generic FHIR search. Escape hatch: run an arbitrary FHIR search. GET /{resource\_type}?{query}. e.g. resource\_type='Observation', query='patient=123&category=laboratory&\_count=5'. Use when a dedicated tool does not cover your query.

### Changes data (2)

- `healthgorilla_create_patient`: Create patient. Registers a NEW patient record in your Health Gorilla tenant. FHIR: POST /Patient with a minimal FHIR R4 Patient resource built from the given args. State-changing.
- `healthgorilla_start_patient360_query`: Start Patient360 query. Initiates an asynchronous national-network records retrieval (CommonWell / Carequality / QHINs) that imports external documents into your tenant. FHIR: GET /DocumentReference/$p360-retrieve?patient={id} with header 'Prefer: respond-async'. Returns the RequestResult poll URL (Location header); poll it with healthgorilla\_poll\_query\_status. State-changing.

### Your UsefulAPI plan (4)

- `health_gorilla_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `health_gorilla_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Health Gorilla tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `health_gorilla_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Health Gorilla (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `health_gorilla_cancel_subscription`: Cancel the paid plan. Cancel every paid Health Gorilla subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run health\_gorilla\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Health Gorilla in Claude or ChatGPT?

Find a patient and read the full record. Review medications, allergies and immunizations. Look at recent lab results. Read the clinical documents of a patient. Retrieve outside records from the national networks. See [what you can do](https://usefulapi.io/health-gorilla/#uses) for the details.

### Is this an official Health Gorilla product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Health Gorilla. The server calls the Health Gorilla API with your own Health Gorilla access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Health Gorilla to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Health Gorilla by UsefulAPI** and the URL `https://health-gorilla.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Health Gorilla access token**. Then turn on **Health Gorilla by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http health-gorilla https://health-gorilla.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/health-gorilla/#connect).

### How do I connect Health Gorilla to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Health Gorilla by UsefulAPI** and the URL `https://health-gorilla.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Health Gorilla access token**. Then install **Health Gorilla by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Health Gorilla MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Health Gorilla access token**. See [Before you connect](https://usefulapi.io/health-gorilla/#setup) for where to find it.

### Do I put my Health Gorilla key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Health Gorilla access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Health Gorilla credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Health Gorilla API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Health Gorilla.

### Can the AI change my Health Gorilla data?

Yes, if you approve it. 2 of the 16 Health Gorilla tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`health_gorilla_usage_status` is free). They do not change the limits of the Health Gorilla API, which still apply. Each subscription covers this Health Gorilla server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `health_gorilla_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `health_gorilla_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `health_gorilla_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Health Gorilla tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `health_gorilla_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Health Gorilla MCP server page](https://usefulapi.io/health-gorilla/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
