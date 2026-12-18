# Mobile Field Report MCP server

> Read service requests, appointments, invoices and assets, and add comments in Mobile Field Report. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mobile Field Report).

- Server URL: https://mfr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mfr/

## Connect Mobile Field Report to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mobile Field Report by UsefulAPI, URL https://mfr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mobile%20Field%20Report%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmfr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mfr https://mfr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mfr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mobile Field Report by UsefulAPI' https://mfr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mfr --url https://mfr.usefulapi.io/mcp`, then `codex mcp login mfr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mobile Field Report by UsefulAPI, URL https://mfr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mobile Field Report by UsefulAPI, URL https://mfr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mfr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MFR user e-mail** and **MFR user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Ask your MFR administrator for an API user (MFR → user settings → API permission: Read for lists, Edit for comments). The API is part of your MFR plan; each user needs a licence. Your details are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which service requests are still open for the Hamburg team this week?
- List the appointments planned for next Monday with their technicians.
- Show the open invoices over 30 days old with their customers.
- Add an internal comment to job 1234567890 that the part has been ordered.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mobile Field Report server only.

## Tools (23)

### Read only (18)

- `mfr_list_service_requests`: List service requests. List service requests (jobs) with their state, customer, dates and location. Filter with OData $filter, e.g. State eq 'Released'.
- `mfr_get_service_request`: Get a service request. Get one service request by id. Use expand 'Customer,Destination,Appointments,Items/ItemType,Steps,Tags' to load related data. Mobile Field Report OData: GET /ServiceRequests(id).
- `mfr_count_service_requests`: Count service requests. Count service requests that match an OData $filter, e.g. State eq 'Released'. Returns a plain number.
- `mfr_list_comments`: List comments of a service request. List the comments of one service request, oldest first, with the author. Internal comments are included, so keep them private. Mobile Field Report OData: GET /Comments?$filter=ServiceRequestId eq id.
- `mfr_list_appointments`: List appointments. List appointments (planned visits to a service request) with start and end times, type and state. Example filter: StartDateTime ge datetime'2026-12-01T00:00:00Z'.
- `mfr_get_appointment`: Get an appointment. Get one appointment by id, with its contacts and service request when expand is 'Contacts,ServiceRequest'. Mobile Field Report OData: GET /Appointments(id).
- `mfr_list_time_events`: List time events. List recorded time events (work time of technicians) with start, end, type, state and approval. Example filter: ServiceRequestId eq 123L.
- `mfr_list_companies`: List companies. List customer companies. Pass quick\_search to search name, external id, address and contact names, the same as the portal search.
- `mfr_get_company`: Get a company. Get one customer company by id, with its location, contacts, service objects and tags. Mobile Field Report OData: GET /Companies(id).
- `mfr_list_contacts`: List contacts. List contacts (people at customers and internal users). Pass company\_id to list one company's contacts.
- `mfr_list_service_objects`: List service objects. List service objects, the assets at customers (machines, buildings, devices). Pass company\_id or quick\_search to narrow.
- `mfr_get_service_object`: Get a service object. Get one service object (asset) by id, with its location, company, contacts, tags and product. Mobile Field Report OData: GET /ServiceObjects(id).
- `mfr_list_offers`: List offers. List offers (quotes) with state, customer and dates. Example filter: State eq 'Released'.
- `mfr_list_invoices`: List invoices. List invoices with state, customer, invoice date, due date and open balance. Example filter: InvoiceState eq 'Open'.
- `mfr_get_invoice`: Get an invoice. Get one invoice by id, with the customer, source service request, tags and dunning records. Mobile Field Report OData: GET /Invoices(id).
- `mfr_list_products`: List products. List products and services from the price catalogue.
- `mfr_list_users`: List users. List MFR users (the technicians and office staff) with their contact. Set active\_only to list active users.
- `mfr_list_projects`: List projects. List projects with budget, current amounts and closed state. Set open\_only to skip closed projects.

### Changes data (1)

- `mfr_create_comment`: Add a comment to a service request. Add a comment to one service request. Set is\_internal true to keep it visible to staff only. Creates a new comment each time, so do not retry blindly. Needs the API Edit permission.

### Your UsefulAPI plan (4)

- `mfr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mfr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mobile Field Report tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mfr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mobile Field Report (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mfr_cancel_subscription`: Cancel the paid plan. Cancel every paid Mobile Field Report subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mfr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mobile Field Report in Claude or ChatGPT?

Plan the week's appointments. Count and list open service requests. Find invoices with an open balance. Check the time booked on a job. Add an internal comment to a job. See [what you can do](https://usefulapi.io/mfr/#uses) for the details.

### Is this an official Mobile Field Report product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mobile Field Report. The server calls the Mobile Field Report API with your own Mobile Field Report access, so it sees only the data that your account can see.

### How do I connect Mobile Field Report to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mobile Field Report by UsefulAPI** and the URL `https://mfr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MFR user e-mail** and **MFR user password**. Then turn on **Mobile Field Report by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mfr https://mfr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mfr/#connect).

### How do I connect Mobile Field Report to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mobile Field Report by UsefulAPI** and the URL `https://mfr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MFR user e-mail** and **MFR user password**. Then install **Mobile Field Report by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mobile Field Report MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MFR user e-mail** and **MFR user password**. See [Before you connect](https://usefulapi.io/mfr/#setup) for where to find them.

### Do I put my Mobile Field Report key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MFR user e-mail** and **MFR user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mobile Field Report credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mobile Field Report API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mobile Field Report.

### Can the AI change my Mobile Field Report data?

Yes, if you approve it. 1 of the 19 Mobile Field Report tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mfr_usage_status` is free). They do not change the limits of the Mobile Field Report API, which still apply. Each subscription covers this Mobile Field Report server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mfr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mfr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mfr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mobile Field Report tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mfr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mobile Field Report MCP server page](https://usefulapi.io/mfr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
