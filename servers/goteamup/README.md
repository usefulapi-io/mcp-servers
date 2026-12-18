# TeamUp MCP server

> Check classes, attendance, customers, memberships and invoices in TeamUp and register customers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TeamUp).

- Server URL: https://goteamup.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/goteamup/

## Connect TeamUp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TeamUp by UsefulAPI, URL https://goteamup.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TeamUp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgoteamup.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http goteamup https://goteamup.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install goteamup@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TeamUp by UsefulAPI' https://goteamup.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add goteamup --url https://goteamup.usefulapi.io/mcp`, then `codex mcp login goteamup`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TeamUp by UsefulAPI, URL https://goteamup.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TeamUp by UsefulAPI, URL https://goteamup.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://goteamup.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TeamUp M2M API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in the TeamUp **Business Dashboard → Settings → Integrations → API Integration** → your application → **M2M Tokens → Add** (paste the bare token, never the Client Secret). The **Provider ID** is needed only if the token reaches several businesses: it is the number at the start of your Customer Site URL (`goteamup.com/p/12345-your-business` → `12345`). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who is booked into tomorrow's classes and how many spots are left?
- Which customers have a membership on hold or cancelled?
- Show me all unpaid or failed invoices with the amounts and due dates.
- Check Jane Smith in as attended for this morning's class.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TeamUp server only.

## Tools (24)

### Read only (15)

- `goteamup_get_authenticated_application`: Get the authenticated application. Show the API application this token belongs to and the businesses (providers) it can reach, with their numeric ids — a cheap way to confirm the token works and to find the value for GOTEAMUP\_PROVIDER\_ID.
- `goteamup_list_customers`: List customers. Search and list the business's customers (members and leads). Filter by free text (email and name), CRM status, active memberships, age or family. Deferred fields such as field\_values, credit\_balance or sms\_account can be added with expand.
- `goteamup_get_customer`: Get one customer. Fetch one customer by id: name, email, family role, lead flag, CRM status, created date. Use expand for deferred fields, e.g. field\_values,credit\_balance,staff\_assignments.
- `goteamup_list_events`: List events (classes and appointments). List scheduled sessions — classes and appointments — with start/end time, status, capacity, attending and waitlist counts, instructors, venue and offering type. Filter by time window, instructor, venue, offering type, status or occupancy.
- `goteamup_get_event`: Get one event. Fetch one class or appointment by id, including capacity, attending/waiting counts, registration open/close and late-cancel deadlines.
- `goteamup_list_attendances`: List attendances (bookings). List bookings: who is registered for, attended, no-showed or late-cancelled which event, and with which customer membership. Filter by customer, event, venue, offering type, status or event start window. Use expand=customer,event for names.
- `goteamup_list_customer_memberships`: List customer memberships. List memberships held by customers — status (active, hold, complete, cancelled), start/expiration/renewal dates, billed price, active hold. Filter by customer, membership plan, type, status, dates or holds.
- `goteamup_get_customer_membership`: Get one customer membership. Fetch one customer membership by id. Use expand=usage\_summary,next\_billing\_date,shared\_with for usage, next bill and sharing.
- `goteamup_list_memberships`: List memberships (plans). List the membership products the business sells — packs, recurring and prepaid plans — with price, duration, allotment, active member count and visibility.
- `goteamup_list_offering_types`: List offering types (class types). List offering types — the kinds of classes, appointments and courses the business runs — with schedule type, drop-in price, age limits, visibility and status.
- `goteamup_list_instructors`: List instructors. List the business's instructors (coaches, trainers) with name, bio and linked staff id.
- `goteamup_list_venues`: List venues. List the business's venues (physical locations and online venues) with address, timezone and rooms.
- `goteamup_list_invoices`: List invoices. List invoices with status (open, paid, failed, voided, upcoming, …), due date, amount due, payer and receipt URL. Filter by status or a customer membership.
- `goteamup_get_invoice`: Get one invoice. Fetch one invoice by id. Use expand=line\_items,charges,discounts,taxes,applied\_credits for the breakdown.
- `goteamup_list_crm_interactions`: List CRM interactions. List logged CRM interactions (calls, emails, meetings, contacted) with notes and who logged them, optionally for one customer. Requires a super\_admin-level token.

### Changes data (5)

- `goteamup_create_customer`: Create (invite) a customer. Add a new customer to the business as staff. By default TeamUp emails them an invitation to claim the profile; set send\_invitation\_email=false to add them silently.
- `goteamup_register_customer_for_event`: Book a customer into an event. Register a customer for a class or appointment, optionally using a specific customer membership, or comped (free). Returns the attendance id. Undo with goteamup\_unregister\_customer\_from\_event.
- `goteamup_unregister_customer_from_event`: Remove a customer from an event. Cancel a customer's booking for a class or appointment. is\_late\_cancel=true records it as a LATE cancel, which can trigger the business's penalty rules — leave it unset unless asked. The response says whether it counted as late.
- `goteamup_confirm_attendance`: Check a customer in. Confirm that a customer attended an event (check them in). Returns the updated attendance.
- `goteamup_log_crm_interaction`: Log a CRM interaction. Record a call, email, meeting or contact with a customer or lead, with an optional note and call outcome. Requires a super\_admin-level token.

### Your UsefulAPI plan (4)

- `goteamup_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `goteamup_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TeamUp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `goteamup_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TeamUp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `goteamup_cancel_subscription`: Cancel the paid plan. Cancel every paid TeamUp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run goteamup\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TeamUp in Claude or ChatGPT?

See who is booked into classes and how full they are. Find memberships that are on hold or cancelled. Find unpaid or failed invoices. Book, remove or check in a customer for a class. Look up or invite a customer. Read or log CRM interactions with a customer. See [what you can do](https://usefulapi.io/goteamup/#uses) for the details.

### Is this an official TeamUp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TeamUp. The server calls the TeamUp API with your own TeamUp access, so it sees only the data that your account can see.

### How do I connect TeamUp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TeamUp by UsefulAPI** and the URL `https://goteamup.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TeamUp M2M API token**. Then turn on **TeamUp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http goteamup https://goteamup.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/goteamup/#connect).

### How do I connect TeamUp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TeamUp by UsefulAPI** and the URL `https://goteamup.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TeamUp M2M API token**. Then install **TeamUp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TeamUp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TeamUp M2M API token**. See [Before you connect](https://usefulapi.io/goteamup/#setup) for where to find it.

### Do I put my TeamUp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TeamUp M2M API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TeamUp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TeamUp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TeamUp.

### Can the AI change my TeamUp data?

Yes, if you approve it. 5 of the 20 TeamUp tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`goteamup_usage_status` is free). They do not change the limits of the TeamUp API, which still apply. Each subscription covers this TeamUp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `goteamup_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `goteamup_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `goteamup_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TeamUp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `goteamup_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TeamUp MCP server page](https://usefulapi.io/goteamup/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
