# Metriport MCP server

> Read and write patients, facilities, medical documents, and consolidated FHIR records in Metriport. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Metriport).

- Server URL: https://metriport.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/metriport/

## Connect Metriport to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Metriport by UsefulAPI, URL https://metriport.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Metriport%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmetriport.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http metriport https://metriport.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install metriport@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Metriport by UsefulAPI' https://metriport.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add metriport --url https://metriport.usefulapi.io/mcp`, then `codex mcp login metriport`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Metriport by UsefulAPI, URL https://metriport.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Metriport by UsefulAPI, URL https://metriport.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://metriport.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Metriport API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Metriport dashboard → **Developers**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which facilities are set up in our account?
- List the patients registered at our main facility.
- Show the available documents for the first patient at my main facility.
- Show document search progress for the first patient at my main facility.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Metriport server only.

## Tools (16)

### Read only (9)

- `metriport_list_facilities`: List facilities. List all Facilities under your Metriport Organization (id, name, npi, address).
- `metriport_get_facility`: Get facility. Get a single Facility by its Metriport ID.
- `metriport_list_patients`: List patients. List Patients — all Patients, or only those at a given Facility if facilityId is supplied.
- `metriport_get_patient`: Get patient. Get a single Patient by its Metriport ID (demographics + facility IDs).
- `metriport_list_documents`: List documents. List the document references currently available for a Patient at Metriport (optionally filtered by date range and content search).
- `metriport_get_document_query_status`: Get document query status. Check the progress/status of a Patient's document query (download + FHIR conversion counts). Medical API: POST /medical/v1/document/query with only patientId (no facilityId) returns current status without starting a new query.
- `metriport_get_document_url`: Get document download URL. Get a temporary, downloadable URL for a document by its file name (optionally converting XML/CDA to html or pdf).
- `metriport_list_consolidated_queries`: List consolidated queries. Get the status of the Patient's consolidated-data (FHIR) queries.
- `metriport_get_medical_record_summary`: Get medical record summary. Get a URL to the Patient's medical record summary rendered as pdf or html.

### Changes data (3)

- `metriport_create_patient`: Create patient. Creates a Patient in Metriport (writes PHI and initiates health-information-exchange queries). Medical API: POST /medical/v1/patient (facilityId is a required query param).
- `metriport_start_document_query`: Start document query. Starts a document query — retrieves the patient's medical documents from connected HIE networks. Returns a requestId; results arrive asynchronously. Medical API: POST /medical/v1/document/query (patientId and facilityId are required query params).
- `metriport_start_consolidated_query`: Start consolidated query. Starts a consolidated-data (FHIR) query for the patient. Returns a requestId; the bundle is delivered asynchronously (webhook).

### Your UsefulAPI plan (4)

- `metriport_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `metriport_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Metriport tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `metriport_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Metriport (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `metriport_cancel_subscription`: Cancel the paid plan. Cancel every paid Metriport subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run metriport\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Metriport in Claude or ChatGPT?

Review the facilities and their patients. Check which documents are available for a patient. Open a document or the record summary. Request new records for a patient. See [what you can do](https://usefulapi.io/metriport/#uses) for the details.

### Is this an official Metriport product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Metriport. The server calls the Metriport API with your own Metriport access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Metriport to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Metriport by UsefulAPI** and the URL `https://metriport.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Metriport API key**. Then turn on **Metriport by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http metriport https://metriport.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/metriport/#connect).

### How do I connect Metriport to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Metriport by UsefulAPI** and the URL `https://metriport.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Metriport API key**. Then install **Metriport by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Metriport MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Metriport API key**. See [Before you connect](https://usefulapi.io/metriport/#setup) for where to find it.

### Do I put my Metriport key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Metriport API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Metriport credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Metriport API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Metriport.

### Can the AI change my Metriport data?

Yes, if you approve it. 3 of the 12 Metriport tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`metriport_usage_status` is free). They do not change the limits of the Metriport API, which still apply. Each subscription covers this Metriport server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `metriport_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `metriport_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `metriport_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Metriport tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `metriport_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Metriport MCP server page](https://usefulapi.io/metriport/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
