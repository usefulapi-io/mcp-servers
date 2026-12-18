# TimeTap MCP server

> Review business details, scheduling staff, locations, services and appointment schedules. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TimeTap).

- Server URL: https://timetap.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/timetap/

## Connect TimeTap to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TimeTap by UsefulAPI, URL https://timetap.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TimeTap%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftimetap.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http timetap https://timetap.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install timetap@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TimeTap by UsefulAPI' https://timetap.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add timetap --url https://timetap.usefulapi.io/mcp`, then `codex mcp login timetap`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TimeTap by UsefulAPI, URL https://timetap.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TimeTap by UsefulAPI, URL https://timetap.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://timetap.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TimeTap API key** and **TimeTap private key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Requires a **TimeTap Business or Enterprise account with API access enabled**. Generate a dedicated pair in **Settings → Integrations → API Key**; the account's allowAPIKeys setting must be enabled. Enter the API key and matching private key, not a temporary session token. These keys may permit broader vendor access, although this connector offers only reads. Requested scheduling information passes through UsefulAPI to your selected AI client and its model provider; service names can reveal sensitive context. Client identities/contact details, appointment notes, form answers, custom fields, private URLs and payment settings are omitted. Revoke or rotate the keys in TimeTap to stop access. Usage and billing are shared per verified TimeTap business ID, so key rotation retains that identity. TimeTap sessions expire after 4 hours of inactivity; this connector obtains a fresh session as needed. Independent integration; no vendor endorsement.

## Example requests

- Review next week's appointment schedule by location and staff.
- List active services and their durations.
- Show the scheduling staff working at this location.
- Read this appointment's status and staff/client time zones without client notes.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per TimeTap business, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per TimeTap business, 100,000 tool calls / month
- Max: $95/mo · $950/yr per TimeTap business, 1,000,000 tool calls / month

Each paid plan covers this TimeTap server only.

## Tools (13)

### Read only (9)

- `timetap_get_business`: Get connected business. Read the authenticated business ID, name and selected scheduling settings. Excludes billing tokens and payment configuration.
- `timetap_list_staff`: List scheduling staff. GET /staff. Read staff IDs, names and scheduling flags. No contact details, user logins or profiles. Vendor route is unpaginated, bounded here to 5,000 rows/2 MiB. locationId values are sent comma-separated as documented.
- `timetap_list_locations`: List scheduling locations. Read one page of scheduling locations. Continue pageNumber while the returned page is full; vendor provides no total on this route. Excludes private scheduling links, embed codes, email and tax IDs.
- `timetap_list_services`: List bookable services. GET /services. Read service/reason IDs, names, duration and pricing; private PERSONAL reasons are excluded via includePersonal=0. Vendor route is unpaginated, bounded to 5,000 rows/2 MiB. Results reflect the credential's permissions and scheduling filters.
- `timetap_get_staff`: Get scheduling staff member. Read one scheduling staff member by its numeric professionalId. Selected scheduling fields only; clients, notes, form answers, private URLs and other unselected fields are omitted.
- `timetap_get_location`: Get scheduling location. Read one scheduling location by its numeric locationId. Selected scheduling fields only; clients, notes, form answers, private URLs and other unselected fields are omitted.
- `timetap_get_service`: Get service. Read one service by its numeric reasonId. Selected scheduling fields only; clients, notes, form answers, private URLs and other unselected fields are omitted.
- `timetap_get_appointment`: Get appointment. Read one appointment by its numeric calendarId. Selected scheduling fields only; clients, notes, form answers, private URLs and other unselected fields are omitted.
- `timetap_list_appointments`: List appointment schedule. Read one page from GET /appointmentList/reportWithCount using an ordered YYYY-MM-DD date range (up to 93 days). Client records/contact, subject/notes, forms/custom fields, payment and appointment management links are omitted. PERSONAL time-off is excluded. Local wall-clock numbers are TimeTap HHmm values, not decimal hours; UTC epoch fields are milliseconds. Count is the vendor total; request the next page until exhausted.

### Your UsefulAPI plan (4)

- `timetap_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `timetap_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TimeTap tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `timetap_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TimeTap (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `timetap_cancel_subscription`: Cancel the paid plan. Cancel every paid TimeTap subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run timetap\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TimeTap in Claude or ChatGPT?

Review appointments for a date range. Compare services for staff and locations. Inspect an appointment’s time and status. Review a location’s scheduling staff. See [what you can do](https://usefulapi.io/timetap/#uses) for the details.

### Is this an official TimeTap product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TimeTap. The server calls the TimeTap API with your own TimeTap access, so it sees only the data that your account can see.

### How do I connect TimeTap to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TimeTap by UsefulAPI** and the URL `https://timetap.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TimeTap API key** and **TimeTap private key**. Then turn on **TimeTap by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http timetap https://timetap.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/timetap/#connect).

### How do I connect TimeTap to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TimeTap by UsefulAPI** and the URL `https://timetap.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TimeTap API key** and **TimeTap private key**. Then install **TimeTap by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TimeTap MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TimeTap API key** and **TimeTap private key**. See [Before you connect](https://usefulapi.io/timetap/#setup) for where to find them.

### Do I put my TimeTap key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TimeTap API key** and **TimeTap private key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TimeTap credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TimeTap API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TimeTap.

### Can the AI change my TimeTap data?

All 9 TimeTap tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`timetap_usage_status` is free). They do not change the limits of the TimeTap API, which still apply. Each subscription covers this TimeTap server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `timetap_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `timetap_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `timetap_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TimeTap tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `timetap_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TimeTap MCP server page](https://usefulapi.io/timetap/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
