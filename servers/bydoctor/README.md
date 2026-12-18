# ByDoctor MCP server

> Read appointments, professionals and rooms; book, update and cancel visits in ByDoctor. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ByDoctor).

- Server URL: https://bydoctor.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bydoctor/

## Connect ByDoctor to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ByDoctor by UsefulAPI, URL https://bydoctor.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ByDoctor%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbydoctor.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bydoctor https://bydoctor.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bydoctor@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ByDoctor by UsefulAPI' https://bydoctor.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bydoctor --url https://bydoctor.usefulapi.io/mcp`, then `codex mcp login bydoctor`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ByDoctor by UsefulAPI, URL https://bydoctor.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ByDoctor by UsefulAPI, URL https://bydoctor.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bydoctor.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ByDoctor API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in ByDoctor → **Minha Clínica → API e Webhooks**. Choose **Somente leitura** for read-only access, or **Acesso total** to allow bookings and patient changes. The key is shown once. Keys created before patients existed have no patient access: create a new key. Health data is involved: keep the key private.

## Example requests

- What appointments do we have with Dr. Silva next week?
- Find the patient with phone (11) 98765-4321 and book a follow-up on Thursday at 14:00.
- Which appointments were changed since yesterday?
- Cancel the 16:00 appointment on Friday in room 2.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ByDoctor server only.

## Tools (19)

### Read only (10)

- `bydoctor_list_appointments`: List appointments. List clinic appointments, oldest update first, with filters for date range, status, modality, professional, patient and room. Use updated\_since to sync only what changed. Returns results\[\] plus next/previous cursor URLs.
- `bydoctor_get_appointment`: Get an appointment. Get one appointment by its UUID id, with patient, professional, room, type, status and times.
- `bydoctor_list_patients`: Find patients. Find clinic patients by exact CPF or phone, or by partial name. CPF, e-mail, birth date and gender are never returned. Use this before creating an appointment to avoid duplicate patients.
- `bydoctor_get_patient`: Get a patient. Get one patient by id: name, phone, active flag and timestamps.
- `bydoctor_list_professionals`: List professionals. List the active professionals who see patients: id, name and main specialty. Use the id as professional\_id.
- `bydoctor_get_professional`: Get a professional. Get one active professional by id: name and specialty.
- `bydoctor_list_rooms`: List rooms. List the active clinic rooms: id and name. Empty when the clinic does not use rooms. Use the id as room\_id.
- `bydoctor_get_room`: Get a room. Get one active room by id: name.
- `bydoctor_list_appointment_types`: List appointment types. List the active appointment types, such as consultation or follow-up: id and name. Use the id as appointment\_type\_id.
- `bydoctor_get_appointment_type`: Get an appointment type. Get one active appointment type by id: name.

### Changes data (5)

- `bydoctor_create_appointment`: Create an in-person appointment. WRITE: books a new in-person appointment with status scheduled, for an existing patient, professional and appointment type. Teleconsults are not created by the API. Needs the appointments:write scope.
- `bydoctor_update_appointment`: Update an appointment. WRITE: changes only the fields you send: start\_at, professional\_id, room\_id, note, or status (scheduled or confirmed only). A confirmed appointment accepts only a status change; move it back to scheduled first to reschedule. Needs appointments:write.
- `bydoctor_cancel_appointment`: Cancel an appointment. WRITE: cancels an in-person appointment that is scheduled (move a confirmed one back to scheduled first). Repeating the cancel returns the same result. Needs appointments:write.
- `bydoctor_create_patient`: Create a patient. WRITE: creates a patient record and returns its id for bydoctor\_create\_appointment. Search by CPF or phone first to avoid duplicates; a CPF already used by another patient in the clinic is refused (409). Needs patients:write.
- `bydoctor_update_patient`: Update a patient. WRITE: changes only the fields you send. Send null to clear phone, email, cpf or birth\_date; name and gender cannot be cleared. A CPF used by another patient is refused (409). Needs patients:write.

### Your UsefulAPI plan (4)

- `bydoctor_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bydoctor_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ByDoctor tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bydoctor_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ByDoctor (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bydoctor_cancel_subscription`: Cancel the paid plan. Cancel every paid ByDoctor subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bydoctor\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ByDoctor in Claude or ChatGPT?

Review the appointments of a week. Sync the appointments changed since a time. Look up the rooms, professionals and visit types. Book an in-person appointment. Move or cancel a scheduled appointment. See [what you can do](https://usefulapi.io/bydoctor/#uses) for the details.

### Is this an official ByDoctor product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ByDoctor. The server calls the ByDoctor API with your own ByDoctor access, so it sees only the data that your account can see.

### How do I connect ByDoctor to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ByDoctor by UsefulAPI** and the URL `https://bydoctor.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ByDoctor API key**. Then turn on **ByDoctor by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bydoctor https://bydoctor.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bydoctor/#connect).

### How do I connect ByDoctor to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ByDoctor by UsefulAPI** and the URL `https://bydoctor.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ByDoctor API key**. Then install **ByDoctor by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ByDoctor MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ByDoctor API key**. See [Before you connect](https://usefulapi.io/bydoctor/#setup) for where to find it.

### Do I put my ByDoctor key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ByDoctor API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ByDoctor credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ByDoctor API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ByDoctor.

### Can the AI change my ByDoctor data?

Yes, if you approve it. 5 of the 15 ByDoctor tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bydoctor_usage_status` is free). They do not change the limits of the ByDoctor API, which still apply. Each subscription covers this ByDoctor server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bydoctor_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bydoctor_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bydoctor_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ByDoctor tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bydoctor_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ByDoctor MCP server page](https://usefulapi.io/bydoctor/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
