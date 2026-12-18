# Akute Health MCP server

> Read Akute Health patients, appointments, tasks, notes, medications, allergies and observations. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Akute Health).

- Server URL: https://akute-health.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/akute-health/

## Connect Akute Health to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Akute Health by UsefulAPI, URL https://akute-health.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Akute%20Health%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fakute-health.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http akute-health https://akute-health.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install akute-health@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Akute Health by UsefulAPI' https://akute-health.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add akute-health --url https://akute-health.usefulapi.io/mcp`, then `codex mcp login akute-health`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Akute Health by UsefulAPI, URL https://akute-health.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Akute Health by UsefulAPI, URL https://akute-health.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://akute-health.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Akute Health API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Akute go to **Settings → Developer** and create or copy an API key (the API is on paid plans; ask Akute support if the page is missing). Choose **Production** for your live practice or **Sandbox** for the Akute staging environment. Your key is used only to call the Akute API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What appointments are booked for this week and with whom?
- Find patient John Doe and list his current medications.
- Which open tasks are due before the end of this week?
- What open appointment slots does Dr. Lee have tomorrow?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Akute Health server only.

## Tools (19)

### Read only (15)

- `akutehealth_search_patients`: Search patients. Search patients by name, email, phone (with phone\_type), date of birth or external id, optionally narrowed by sex and status. At least one identifying filter is required (no bulk listing); pages are capped at 25 and paging stops at offset 500. Returns demographics, address, status, provider and membership billing state. Government and insurance identifiers are never returned.
- `akutehealth_get_patient`: Get patient. One patient by id: demographics, address, status, provider, custom properties and membership billing state.
- `akutehealth_list_appointments`: List appointments. Appointments by patient and/or date range, practitioner and status. Give a patient\_id, or both start\_range and end\_range (at most 31 days apart). At most 100 are returned; narrow the dates if truncated. Room links are not returned.
- `akutehealth_get_appointment`: Get appointment. One appointment by id: times, status, patient, practitioner and appointment type.
- `akutehealth_list_appointment_types`: List appointment types. The practice's appointment types (beta in Akute): name, duration, video flag, who can book, practitioners.
- `akutehealth_get_availability`: Get practitioner availability. Open appointment slots of one practitioner between two date-times.
- `akutehealth_list_tasks`: List tasks. Tasks filtered by patient, status, owner, priority, tag, due date or archive state; at least one filter except archived is required. Pages are capped at 25.
- `akutehealth_get_task`: Get task. One task by id: title, description, due date, priority, status, tags, comments and activity.
- `akutehealth_list_notes`: List clinical notes. Clinical notes (encounters) of ONE patient, newest first as Akute returns them: type, service date, status, authors and section text. A patient\_id is required and pages are capped at 10. 'entered-in-error' notes appear only when asked for.
- `akutehealth_get_note`: Get clinical note. One clinical note by id with all its sections (subjective, objective, assessment, plan ...).
- `akutehealth_list_medications`: List patient medications. A patient's medications: name, strength, directions, quantity, refills, status, diagnoses and prescriber. Optional date window on the start date. At most 100 are returned.
- `akutehealth_list_allergies`: List patient allergies. A patient's allergies and intolerances: substance, reaction, type, clinical status, onset date.
- `akutehealth_list_observations`: List patient observations. A patient's vital signs (default) or laboratory results: name, value, unit, date, LOINC code. At most 100 are returned.
- `akutehealth_list_practitioners`: List practitioners. The practice's users: id, name, NPI and roles (Practitioner, Prescriber, Staff, Admin ...). Date of birth, DEA number, email and licences are not returned.
- `akutehealth_get_practitioner`: Get practitioner. One user by id: name, NPI and roles.

### Your UsefulAPI plan (4)

- `akutehealth_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `akutehealth_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Akute Health tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `akutehealth_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Akute Health (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `akutehealth_cancel_subscription`: Cancel the paid plan. Cancel every paid Akute Health subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run akutehealth\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Akute Health in Claude or ChatGPT?

Find open appointment slots for a practitioner. Compare your appointment types. List practice staff and their roles. See [what you can do](https://usefulapi.io/akute-health/#uses) for the details.

### Is this an official Akute Health product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Akute Health. The server calls the Akute Health API with your own Akute Health access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Akute Health to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Akute Health by UsefulAPI** and the URL `https://akute-health.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Akute Health API key** and **Environment**. Then turn on **Akute Health by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http akute-health https://akute-health.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/akute-health/#connect).

### How do I connect Akute Health to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Akute Health by UsefulAPI** and the URL `https://akute-health.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Akute Health API key** and **Environment**. Then install **Akute Health by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Akute Health MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Akute Health API key** and **Environment**. See [Before you connect](https://usefulapi.io/akute-health/#setup) for where to find them.

### Do I put my Akute Health key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Akute Health API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Akute Health credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Akute Health API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Akute Health.

### Can the AI change my Akute Health data?

All 15 Akute Health tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`akutehealth_usage_status` is free). They do not change the limits of the Akute Health API, which still apply. Each subscription covers this Akute Health server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `akutehealth_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `akutehealth_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `akutehealth_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Akute Health tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `akutehealth_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Akute Health MCP server page](https://usefulapi.io/akute-health/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
