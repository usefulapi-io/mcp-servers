# Healthie MCP server

> Hosted MCP server for the Healthie EHR & telehealth API: patients, appointments, charting, tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Healthie).

- Server URL: https://healthie.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/healthie/

## Connect Healthie to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Healthie by UsefulAPI, URL https://healthie.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Healthie%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhealthie.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http healthie https://healthie.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install healthie@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Healthie by UsefulAPI' https://healthie.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add healthie --url https://healthie.usefulapi.io/mcp`, then `codex mcp login healthie`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Healthie by UsefulAPI, URL https://healthie.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Healthie by UsefulAPI, URL https://healthie.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://healthie.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Healthie API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Healthie → **Settings → API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which appointments do I have scheduled this week?
- Show me my active clients whose name contains Smith.
- What tasks are still open for client Jane Smith?
- Create a task for Jane Smith to log her meals this week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Healthie server only.

## Tools (20)

### Read only (14)

- `healthie_current_user`: Current user / account. Fetch the authenticated Healthie account (the provider/user that owns the API key). Good first call to verify auth. Read-only. GraphQL: query currentUser.
- `healthie_get_organization`: Get organization. Fetch the current organization / practice (name, NPI, contact, user counts). Read-only. GraphQL: query organization.
- `healthie_list_patients`: List patients / clients. List patients/clients, optionally filtered by keyword search or active status. Read-only. GraphQL: query users(keywords, offset, page\_size, should\_paginate, active\_status).
- `healthie_get_user`: Get a user / patient. Fetch a single user (patient or provider) by id. Read-only. GraphQL: query user(id).
- `healthie_list_appointments`: List appointments. List appointments, optionally filtered by patient, provider, date range, time-filter or status. Read-only. GraphQL: query appointments(user\_id, provider\_id, filter, startDate, endDate, filter\_by\_appointment\_status).
- `healthie_get_appointment`: Get an appointment. Fetch a single appointment by id. Read-only. GraphQL: query appointment(id).
- `healthie_list_appointment_types`: List appointment types. List the practice's appointment types (services), optionally keyword-filtered. Read-only. GraphQL: query appointmentTypes(keywords, offset, page\_size, should\_paginate).
- `healthie_list_forms`: List charting / intake form templates. List custom module form templates (charting notes, intake forms), optionally by keyword or category. Read-only. GraphQL: query customModuleForms(keywords, category, offset, page\_size, should\_paginate).
- `healthie_list_form_answer_groups`: List completed forms / charting notes. List completed form submissions (charting notes / filled intake forms), optionally scoped to a patient or a form template. Read-only. GraphQL: query formAnswerGroups(user\_id, custom\_module\_form\_id, should\_paginate, offset).
- `healthie_list_documents`: List documents. List documents, optionally scoped to a patient (viewable\_user\_id) or by keyword. Read-only. GraphQL: query documents(viewable\_user\_id, keywords, offset, page\_size, should\_paginate).
- `healthie_list_tasks`: List tasks. List tasks, optionally scoped to a client or filtered by completion status. Read-only. GraphQL: query tasks(client\_id, completed\_status, offset, per\_page).
- `healthie_list_goals`: List goals. List goals, optionally scoped to a patient. Read-only. GraphQL: query goals(user\_id, offset, per\_page).
- `healthie_list_metric_entries`: List metric entries. List tracked metric entries (weight, blood pressure, etc.), optionally scoped to a client or a category. Read-only. GraphQL: query entries(client\_id, category, offset, page\_size).
- `healthie_list_conversations`: List conversations. List messaging conversations, optionally between the current user and a given user. Read-only. GraphQL: query conversations(user\_id).

### Changes data (2)

- `healthie_create_task`: Create a task (WRITE — creates a record). Creates a task in Healthie (additive). Requires content (the task text); optionally attach it to a client (user\_id), set a due\_date, priority, or created\_by\_id. GraphQL: mutation createTask(input: createTaskInput).
- `healthie_create_note`: Create a note / chat entry (WRITE — creates a record). Creates a note/chat entry in Healthie (additive). Requires content (the note text); optionally attach it to a client (user\_id) or mark it as an org chat. GraphQL: mutation createNote(input: createNoteInput).

### Your UsefulAPI plan (4)

- `healthie_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `healthie_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Healthie tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `healthie_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Healthie (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `healthie_cancel_subscription`: Cancel the paid plan. Cancel every paid Healthie subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run healthie\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Healthie in Claude or ChatGPT?

List the practice's services. Check practice details and account. List the practice's charting and intake form templates. Add an internal to-do for the team. See [what you can do](https://usefulapi.io/healthie/#uses) for the details.

### Is this an official Healthie product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Healthie. The server calls the Healthie API with your own Healthie access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Healthie to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Healthie by UsefulAPI** and the URL `https://healthie.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Healthie API key**. Then turn on **Healthie by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http healthie https://healthie.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/healthie/#connect).

### How do I connect Healthie to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Healthie by UsefulAPI** and the URL `https://healthie.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Healthie API key**. Then install **Healthie by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Healthie MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Healthie API key**. See [Before you connect](https://usefulapi.io/healthie/#setup) for where to find it.

### Do I put my Healthie key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Healthie API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Healthie credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Healthie API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Healthie.

### Can the AI change my Healthie data?

Yes, if you approve it. 2 of the 16 Healthie tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`healthie_usage_status` is free). They do not change the limits of the Healthie API, which still apply. Each subscription covers this Healthie server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `healthie_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `healthie_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `healthie_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Healthie tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `healthie_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Healthie MCP server page](https://usefulapi.io/healthie/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
