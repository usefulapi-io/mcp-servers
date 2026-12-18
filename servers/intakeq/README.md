# IntakeQ MCP server

> Search clients, appointments, intakes, notes and invoices in IntakeQ, and book or cancel visits. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by IntakeQ).

- Server URL: https://intakeq.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/intakeq/

## Connect IntakeQ to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name IntakeQ by UsefulAPI, URL https://intakeq.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=IntakeQ%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fintakeq.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http intakeq https://intakeq.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install intakeq@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'IntakeQ by UsefulAPI' https://intakeq.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add intakeq --url https://intakeq.usefulapi.io/mcp`, then `codex mcp login intakeq`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name IntakeQ by UsefulAPI, URL https://intakeq.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name IntakeQ by UsefulAPI, URL https://intakeq.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://intakeq.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **IntakeQ API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in IntakeQ → **More → Settings → Integrations → Developer API**. Only the **main account owner** can generate it, and the Developer API requires a **paid IntakeQ plan**. Generating a new key invalidates the old one. Your key is used only to call the IntakeQ API on your behalf and to derive a private account id; it is never shown to anyone. No patient data from your IntakeQ account is logged or stored by this server. Sign IntakeQ's BAA before using real patient data.

## Example requests

- Which appointments are booked for tomorrow, and with which practitioner?
- Which intake forms have clients completed this week?
- Show unpaid invoices from the last month with amounts due.
- Show the questionnaire templates available for new patients.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this IntakeQ server only.

## Tools (23)

### Read only (13)

- `intakeq_list_clients`: Search clients. Search the practice's clients (patients) by name, email or client number, by created/updated date range, by external id, or by a custom field. Without include\_profile it returns Name, Email, Phone and ClientNumber; with include\_profile=true it returns the full profile (address, insurance, tags, custom fields, linked clients). Max 100 per page.
- `intakeq_get_client_diagnoses`: Get a client's diagnoses. List the diagnoses recorded for one client: code, description, start/end date and the treatment note they came from.
- `intakeq_list_appointments`: List appointments. Query appointments by client name/email, date range, status, practitioner or last-modified date. Max 100 per page.
- `intakeq_get_appointment`: Get one appointment. Fetch one appointment: client, practitioner, service, location, start/end, status, price, invoice, telehealth link and cancellation details.
- `intakeq_get_booking_settings`: Get booking settings. List the scheduler's locations, services (with duration and price) and practitioners — the ids you need to create an appointment.
- `intakeq_list_intakes`: List intake forms. Query submitted intake questionnaires (summaries: client, status, questionnaire, practitioner, dates). By default only completed forms; set all=true for every status (Sent, Partial, Completed, Offline). Max 100 per page.
- `intakeq_get_intake`: Get a full intake form. Fetch one intake questionnaire with every question and answer, its consent forms and linked appointment.
- `intakeq_list_questionnaires`: List questionnaire templates. List the intake questionnaire templates in the account (id, name, archived, anonymous) — the ids you need to send one.
- `intakeq_list_practitioners`: List practitioners. List the practitioners in the account (id, name, email, external id).
- `intakeq_list_notes`: List treatment notes. Query treatment note summaries by client, lock status, date range or last-updated date. Max 100 per page.
- `intakeq_get_note`: Get a full treatment note. Fetch one treatment note with every question and answer and its linked appointment.
- `intakeq_list_invoices`: List invoices. Query invoices by client, issue date range, status, practitioner or last-updated range. Each invoice includes items, payments and amounts due/paid. Max 100 per page.
- `intakeq_get_invoice`: Get one invoice. Fetch one invoice: line items, taxes, discounts, payments, totals and amount due.

### Changes data (6)

- `intakeq_save_client`: Create or update a client. Create a client, or update one. With ClientId the existing client is updated. WITHOUT ClientId IntakeQ still tries to match an existing client by first name + email (or first name + phone) and updates that one instead of creating a duplicate. For updates, fetch the full profile first (intakeq\_list\_clients with include\_profile=true) and send it back with your changes, so no field is unintentionally cleared. Field names are IntakeQ's own. Dates are Unix timestamps in milliseconds.
- `intakeq_add_client_tag`: Tag a client. Add a tag to a client. The tag is created if it does not exist; adding one the client already has is a no-op.
- `intakeq_create_appointment`: Create an appointment. Book an appointment in the PracticeQ scheduler. Get PractitionerId, ServiceId and LocationId from intakeq\_get\_booking\_settings. All fields are required by IntakeQ. Status must be Confirmed or WaitingConfirmation; SendClientEmailNotification may be true only when Status is Confirmed.
- `intakeq_update_appointment`: Update or reschedule an appointment. Change an appointment's time, service, location, status or reminder type. Id and UtcDateTime are required (send the current time to keep it); include only the other fields you are changing. The client and practitioner cannot be changed, and a Confirmed appointment cannot go back to WaitingConfirmation.
- `intakeq_cancel_appointment`: Cancel an appointment. Cancel an appointment, with an optional reason. This changes the client's booking and cannot be undone through the API — book a new appointment to replace it.
- `intakeq_send_questionnaire`: Send an intake questionnaire. Send an intake questionnaire to a client by email or SMS. This MESSAGES THE CLIENT. Identify the client by ClientId, or by ClientName plus ClientEmail and/or ClientPhone (omit ClientEmail to force SMS). PractitionerId is optional. Returns the new intake.

### Your UsefulAPI plan (4)

- `intakeq_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `intakeq_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the IntakeQ tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `intakeq_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for IntakeQ (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `intakeq_cancel_subscription`: Cancel the paid plan. Cancel every paid IntakeQ subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run intakeq\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with IntakeQ in Claude or ChatGPT?

List the services, locations and practitioners you offer. List the practitioners in the account. Review the questionnaire templates. See [what you can do](https://usefulapi.io/intakeq/#uses) for the details.

### Is this an official IntakeQ product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by IntakeQ. The server calls the IntakeQ API with your own IntakeQ access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect IntakeQ to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **IntakeQ by UsefulAPI** and the URL `https://intakeq.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **IntakeQ API key**. Then turn on **IntakeQ by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http intakeq https://intakeq.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/intakeq/#connect).

### How do I connect IntakeQ to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **IntakeQ by UsefulAPI** and the URL `https://intakeq.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **IntakeQ API key**. Then install **IntakeQ by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted IntakeQ MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **IntakeQ API key**. See [Before you connect](https://usefulapi.io/intakeq/#setup) for where to find it.

### Do I put my IntakeQ key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **IntakeQ API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my IntakeQ credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the IntakeQ API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in IntakeQ.

### Can the AI change my IntakeQ data?

Yes, if you approve it. 6 of the 19 IntakeQ tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`intakeq_usage_status` is free). They do not change the limits of the IntakeQ API, which still apply. Each subscription covers this IntakeQ server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `intakeq_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `intakeq_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `intakeq_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a IntakeQ tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `intakeq_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [IntakeQ MCP server page](https://usefulapi.io/intakeq/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
