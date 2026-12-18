# ERClinic MCP server

> Find agenda times, read appointments; book, confirm and cancel them in ERClinic. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ERClinic).

- Server URL: https://erclinic.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/erclinic/

## Connect ERClinic to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ERClinic by UsefulAPI, URL https://erclinic.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ERClinic%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ferclinic.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http erclinic https://erclinic.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install erclinic@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ERClinic by UsefulAPI' https://erclinic.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add erclinic --url https://erclinic.usefulapi.io/mcp`, then `codex mcp login erclinic`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ERClinic by UsefulAPI, URL https://erclinic.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ERClinic by UsefulAPI, URL https://erclinic.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://erclinic.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ERClinic Api-Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your clinic admin creates it in ERClinic → **Configurações → Configurações da Clínica → Integrações** (Criar nova Chave API Pública). The key is used only to call the ERClinic API for your clinic.

## Example requests

- Which appointments do we have tomorrow, and which are still not confirmed?
- Find the first free time for a cardiology visit next week with Dr. Silva.
- Who has a birthday this week among our patients?
- Cancel the 15:00 appointment for patient 4821 on Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ERClinic server only.

## Tools (19)

### Read only (10)

- `erclinic_list_unities`: List units. List the clinic's units, and whether each accepts in-person and tele-consultation bookings. Good first call.
- `erclinic_list_specialties`: List specialties. List active specialties (numeric ids), optionally only those of one professional.
- `erclinic_list_professionals`: List professionals. List the clinic's professionals (id, name, gender, age range), optionally filtered by insurance, procedure or specialty.
- `erclinic_list_procedures`: List procedures. List active procedures for one professional (id, name, preparation text). Insurance or specialty filters also need professional\_id.
- `erclinic_list_insurance`: List insurance plans. List active insurance plans (convênios) with their ids, optionally for one professional.
- `erclinic_get_available_dates`: Find dates with free slots. List dates with free agenda slots. Defaults: from today to 30 days ahead. Insurance or specialty filters need professional\_id.
- `erclinic_get_available_times`: Find free times on a date. List the free times on one date. Insurance or specialty filters need professional\_id.
- `erclinic_list_appointments`: List appointments. List appointments by date range, appointment id, patient, professional or status (AGENDADO, CANCELADO, CONFIRMADO, ATENDIDO).
- `erclinic_find_patient`: Find a patient. Find one patient by id, CPF or phone. Returns personal data (sensitive, LGPD).
- `erclinic_list_birthdays`: List patients with a birthday. List patients whose birthday is on one month and day (mm-dd). Returns personal data (sensitive, LGPD).

### Changes data (5)

- `erclinic_create_appointment`: Create an appointment. Book a new appointment in the clinic agenda. Creates a real booking that patients and staff see.
- `erclinic_confirm_appointment`: Confirm an appointment. Set one appointment's status to CONFIRMADO. Repeating the call leaves it confirmed.
- `erclinic_cancel_appointment`: Cancel an appointment. Set one appointment's status to CANCELADO. The slot is freed for other bookings.
- `erclinic_create_patient`: Create a patient. Register a new patient record in the clinic. Creates personal data (sensitive, LGPD).
- `erclinic_update_patient`: Update a patient. Update a patient's record. The API requires every field, so send the current value for any field you do not change. Personal data (sensitive, LGPD).

### Your UsefulAPI plan (4)

- `erclinic_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `erclinic_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ERClinic tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `erclinic_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ERClinic (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `erclinic_cancel_subscription`: Cancel the paid plan. Cancel every paid ERClinic subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run erclinic\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ERClinic in Claude or ChatGPT?

Plan the agenda by unit and professional. Find the first open time for a visit. Book an appointment at an open time. Confirm or cancel an appointment. Check procedures and insurance plans. See [what you can do](https://usefulapi.io/erclinic/#uses) for the details.

### Is this an official ERClinic product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ERClinic. The server calls the ERClinic API with your own ERClinic access, so it sees only the data that your account can see.

### How do I connect ERClinic to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ERClinic by UsefulAPI** and the URL `https://erclinic.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ERClinic Api-Key**. Then turn on **ERClinic by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http erclinic https://erclinic.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/erclinic/#connect).

### How do I connect ERClinic to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ERClinic by UsefulAPI** and the URL `https://erclinic.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ERClinic Api-Key**. Then install **ERClinic by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ERClinic MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ERClinic Api-Key**. See [Before you connect](https://usefulapi.io/erclinic/#setup) for where to find it.

### Do I put my ERClinic key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ERClinic Api-Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ERClinic credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ERClinic API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ERClinic.

### Can the AI change my ERClinic data?

Yes, if you approve it. 5 of the 15 ERClinic tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`erclinic_usage_status` is free). They do not change the limits of the ERClinic API, which still apply. Each subscription covers this ERClinic server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `erclinic_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `erclinic_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `erclinic_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ERClinic tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `erclinic_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ERClinic MCP server page](https://usefulapi.io/erclinic/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
