# Progenda MCP server

> Read patients, calendars, appointments and open slots; book and move appointments in Progenda. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Progenda).

- Server URL: https://progenda.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/progenda/

## Connect Progenda to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Progenda by UsefulAPI, URL https://progenda.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Progenda%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprogenda.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http progenda https://progenda.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install progenda@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Progenda by UsefulAPI' https://progenda.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add progenda --url https://progenda.usefulapi.io/mcp`, then `codex mcp login progenda`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Progenda by UsefulAPI, URL https://progenda.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Progenda by UsefulAPI, URL https://progenda.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://progenda.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Progenda user e-mail address** and **Progenda API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate the token in the Progenda web application for your user. The e-mail address is the one you log in to Progenda with. You can revoke the token there at any time. Your token is used only to call the Progenda API on your behalf; it is never shown to anyone.

## Example requests

- Which appointments do we have tomorrow in the calendar of Dr. Peeters?
- Create a patient with remote id P-1042 and book a consultation for them on Friday at 10:00.
- Move the appointment with remote id A-778 to Thursday at 14:30 and mark it booked.
- Show me the free slots this week for a 30-minute consultation.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Progenda server only.

## Tools (16)

### Read only (8)

- `progenda_list_centers`: List centers. List the centers (practices) your Progenda user can access. Start here: the center id is needed by the patient tools.
- `progenda_list_calendars`: List calendars. List the calendars (one agenda per practitioner) your Progenda user can access. The calendar id is needed by the appointment and service tools.
- `progenda_list_patients`: List patients. List the patients of a center, 1000 per page. Contains personal and health-adjacent data: fetch only what the user asks for.
- `progenda_get_patient`: Get a patient. Get one patient by your own remote\_id.
- `progenda_list_appointments`: List appointments. List the appointments of one calendar, optionally between two Unix times (start, stop) or updated since a time.
- `progenda_get_appointment`: Get an appointment. Get one appointment by your own remote\_id.
- `progenda_list_services`: List services. List the services (appointment types) of one calendar. The service remote\_id is used when you create an appointment.
- `progenda_get_suggestions`: Suggest free slots. Compute suggested free slots in one calendar for one service. Live route: GET /api/v2/calendars/{calendar\_id}/suggestions?service\_id= (the route named in the docs answers 404).

### Changes data (4)

- `progenda_create_patient`: Create a patient. Create a patient in a center under your own remote\_id. Creates a new record each time it runs with a new remote\_id; use progenda\_update\_patient to change an existing one.
- `progenda_update_patient`: Update a patient. Update a patient found by your own remote\_id. The four contact fields are required by the API: send the current values for the ones you do not change.
- `progenda_create_appointment`: Create an appointment. Create an appointment in a calendar under your own remote\_id, for a patient remote\_id and a service remote\_id. Each run creates a new appointment.
- `progenda_update_appointment`: Update an appointment. Change an appointment found by your remote\_id: time, status (booked, cancelled, noshow), arrival or no-show. Send only the fields to change.

### Your UsefulAPI plan (4)

- `progenda_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `progenda_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Progenda tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `progenda_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Progenda (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `progenda_cancel_subscription`: Cancel the paid plan. Cancel every paid Progenda subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run progenda\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Progenda in Claude or ChatGPT?

See the appointments in a calendar. Find open slots for a service. Book an appointment for a patient. Move or cancel an appointment. See [what you can do](https://usefulapi.io/progenda/#uses) for the details.

### Is this an official Progenda product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Progenda. The server calls the Progenda API with your own Progenda access, so it sees only the data that your account can see.

### How do I connect Progenda to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Progenda by UsefulAPI** and the URL `https://progenda.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Progenda user e-mail address** and **Progenda API token**. Then turn on **Progenda by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http progenda https://progenda.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/progenda/#connect).

### How do I connect Progenda to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Progenda by UsefulAPI** and the URL `https://progenda.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Progenda user e-mail address** and **Progenda API token**. Then install **Progenda by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Progenda MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Progenda user e-mail address** and **Progenda API token**. See [Before you connect](https://usefulapi.io/progenda/#setup) for where to find them.

### Do I put my Progenda key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Progenda user e-mail address** and **Progenda API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Progenda credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Progenda API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Progenda.

### Can the AI change my Progenda data?

Yes, if you approve it. 4 of the 12 Progenda tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`progenda_usage_status` is free). They do not change the limits of the Progenda API, which still apply. Each subscription covers this Progenda server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `progenda_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `progenda_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `progenda_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Progenda tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `progenda_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Progenda MCP server page](https://usefulapi.io/progenda/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
