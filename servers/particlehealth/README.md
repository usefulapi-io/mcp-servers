# Particle Health MCP server

> Query Particle Health patient records across connected clinical networks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Particle Health).

- Server URL: https://particlehealth.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/particlehealth/

## Connect Particle Health to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Particle Health by UsefulAPI, URL https://particlehealth.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Particle%20Health%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fparticlehealth.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http particlehealth https://particlehealth.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install particlehealth@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Particle Health by UsefulAPI' https://particlehealth.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add particlehealth --url https://particlehealth.usefulapi.io/mcp`, then `codex mcp login particlehealth`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Particle Health by UsefulAPI, URL https://particlehealth.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Particle Health by UsefulAPI, URL https://particlehealth.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://particlehealth.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Particle Health client secret** and **Particle Health client id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Particle Health issues the client id and secret to partners. They are used only to mint an access token on your behalf.

## Example requests

- Show the patient record for patient ID patient-1042.
- Show the status of the latest completed record retrieval for patient ID patient-1042.
- List the medications and conditions recorded for patient ID patient-1042.
- Show the available documents for patient ID patient-1042.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Particle Health server only.

## Tools (15)

### Read only (9)

- `particle_get_patient`: Get patient record. Fetch a single patient record by its Particle patient id.
- `particle_search_patient`: Search for a patient. Search for an existing patient by demographics (non-mutating). Returns an array of matching patient objects (or a 204 message when none match).
- `particle_get_query_status`: Get query status. Get the status of a clinical-record retrieval query (state, timing, demographics, files). Omit query\_id to get the latest COMPLETE query.
- `particle_get_fhir`: Get FHIR bundle. Retrieve the patient's complete clinical record as a FHIR searchset Bundle. Supports incremental sync and pagination.
- `particle_get_fhir_by_type`: Get FHIR resources by type. Retrieve only one FHIR resource type for a patient (e.g. Condition, MedicationRequest, Observation) as a Bundle. Supports the same pagination as particle\_get\_fhir.
- `particle_get_flat`: Get flattened clinical data. Retrieve the patient's clinical data in Particle's flattened (de-nested) format, easier to read than raw FHIR. Optionally filter to one domain.
- `particle_get_ccda`: Get C-CDA document(s). Retrieve the patient's C-CDA clinical document(s). May be large and returned as XML/text — parsed if JSON, otherwise passed through as-is.
- `particle_search_network_participants`: Search network participants. List the health-data network participants (organizations Particle can query). Optionally filter by state or zipcode, and page with continuation\_token. Endpoint: GET /api/v1/networkparticipants (with /state/{state} and /zipcode/{zip} variants).
- `particle_get_patient_documents`: List patient documents. List the documents uploaded / available for a patient.

### Changes data (2)

- `particle_submit_patient`: Submit (register) patient (WRITE). ⚠️ WRITE: register a new patient with Particle Health. Returns the patient with a system-generated particle\_patient\_id (use it for subsequent queries).
- `particle_create_query`: Create clinical-record query (WRITE). ⚠️ WRITE: initiate a nationwide clinical-record retrieval for a patient. Returns a query\_id — poll particle\_get\_query\_status for progress.

### Your UsefulAPI plan (4)

- `particlehealth_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `particlehealth_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Particle Health tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `particlehealth_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Particle Health (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `particlehealth_cancel_subscription`: Cancel the paid plan. Cancel every paid Particle Health subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run particlehealth\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Particle Health in Claude or ChatGPT?

Find a patient and read the clinical data. Check the status of a records retrieval. Pull one type of FHIR data. See which organizations the network can query. Register a patient and start a records query. See [what you can do](https://usefulapi.io/particlehealth/#uses) for the details.

### Is this an official Particle Health product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Particle Health. The server calls the Particle Health API with your own Particle Health access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Particle Health to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Particle Health by UsefulAPI** and the URL `https://particlehealth.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Particle Health client secret** and **Particle Health client id**. Then turn on **Particle Health by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http particlehealth https://particlehealth.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/particlehealth/#connect).

### How do I connect Particle Health to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Particle Health by UsefulAPI** and the URL `https://particlehealth.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Particle Health client secret** and **Particle Health client id**. Then install **Particle Health by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Particle Health MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Particle Health client secret** and **Particle Health client id**. See [Before you connect](https://usefulapi.io/particlehealth/#setup) for where to find them.

### Do I put my Particle Health key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Particle Health client secret** and **Particle Health client id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Particle Health credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Particle Health API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Particle Health.

### Can the AI change my Particle Health data?

Yes, if you approve it. 2 of the 11 Particle Health tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`particlehealth_usage_status` is free). They do not change the limits of the Particle Health API, which still apply. Each subscription covers this Particle Health server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `particlehealth_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `particlehealth_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `particlehealth_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Particle Health tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `particlehealth_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Particle Health MCP server page](https://usefulapi.io/particlehealth/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
