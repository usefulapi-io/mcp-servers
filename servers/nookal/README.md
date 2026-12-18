# Nookal MCP server

> Read Nookal locations, practitioners, availability, appointments, clients, cases and invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nookal).

- Server URL: https://nookal.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nookal/

## Connect Nookal to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nookal by UsefulAPI, URL https://nookal.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nookal%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnookal.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nookal https://nookal.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nookal@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nookal by UsefulAPI' https://nookal.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nookal --url https://nookal.usefulapi.io/mcp`, then `codex mcp login nookal`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nookal by UsefulAPI, URL https://nookal.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nookal by UsefulAPI, URL https://nookal.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nookal.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API v3.0 Basic Key** and **Nookal region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Nookal go to **Setup → Connections → API v3.0 (GraphQL) → Create New Client**, select the locations, enable the queries you want (Locations, Staff, Services, Classes, Appointments, Availabilities, Clients, Cases, Invoices, Payments; no mutations needed), set it Active and copy the Basic Key (shown only once). No API v3.0 menu? Ask Nookal support to enable it. Your key is used only to call the Nookal API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many appointments do we have booked tomorrow, and with which practitioners?
- What free appointment slots are left next week?
- Find the client record for Jane Smith and show her contact details.
- Which invoices were issued this month and what payments came in?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nookal server only.

## Tools (15)

### Read only (11)

- `nookal_list_locations`: List locations. List the clinic's locations (id, name, address, time zone, active). Location ids are needed by most other tools. Only the locations your API client was granted are returned. Nookal GraphQL: locations.
- `nookal_list_staff`: List practitioners and staff. List staff members and practitioners (id, name, title, speciality, email, location ids, whether they are a provider / bookable online / active). Use the staff ids as provider\_ids in list\_appointments and staff\_ids in get\_availability. Nookal GraphQL: staff.
- `nookal_list_services`: List services (appointment types). List the appointment types / services offered (id, name, category, duration in minutes, price, location, online-booking settings). Use a service id in get\_availability. Nookal GraphQL: services.
- `nookal_list_classes`: List class types. List the class types offered (id, name, category, duration, price, location, online-booking settings) — the class definitions, not individual sessions. Nookal GraphQL: classes.
- `nookal_get_availability`: Get appointment availability. Get the free appointment slots per date between two dates (max 60 days, Nookal's limit), optionally for given locations, practitioners and a service. Each slot has its date, start time (24h, clinic local time), provider id and location id. Read-only: it does not book anything. Nookal GraphQL: availabilities.
- `nookal_list_appointments`: List appointments. List appointments (date, start/end time, status, type, client, practitioner, case, location, arrived / did-not-arrive flags, notes), filtered by date range, location, client, practitioner, type and status. Dates are clinic local. Nookal GraphQL: appointments.
- `nookal_search_clients`: Search clients (patients). Find clients (patients) by name, date of birth, mobile, email or id. Returns id, name, date of birth, location, active/deceased flags and contact details. With partial\_match, names match on their first letters (e.g. 'Sm' finds Smith). Nookal GraphQL: clients.
- `nookal_get_client`: Get a client (patient). Get one client (patient) by id: name, date of birth, contact details, addresses, alerts, allergies, notes, occupation, referring doctor and their treatment cases; optionally a summary of their invoices (totals and balances). Health-fund, pension and online-booking codes are not returned. Nookal GraphQL: clients.
- `nookal_list_cases`: List treatment cases. List treatment cases (id, client, title, start and referral dates, referrer, primary practitioner, notes), filtered by client, case or practitioner. Nookal GraphQL: cases.
- `nookal_list_invoices`: List invoices. List invoices with their line items and payments (number, client, case, location, practitioner, date, subtotal, tax, total, paid, balance), filtered by location, invoice id or creation date. For one client's invoices use get\_client with include\_invoices. Nookal GraphQL: invoices.
- `nookal_list_payments`: List invoice payments. List payments received against invoices (method, amount, date, reference, invoice, client, location), filtered by invoice or payment date. Nookal GraphQL: payments.

### Your UsefulAPI plan (4)

- `nookal_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nookal_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nookal tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nookal_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nookal (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nookal_cancel_subscription`: Cancel the paid plan. Cancel every paid Nookal subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nookal\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nookal in Claude or ChatGPT?

List our clinic locations and practitioners. Find open appointment slots. Review our services and class types with price and duration. See [what you can do](https://usefulapi.io/nookal/#uses) for the details.

### Is this an official Nookal product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nookal. The server calls the Nookal API with your own Nookal access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Nookal to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nookal by UsefulAPI** and the URL `https://nookal.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API v3.0 Basic Key** and **Nookal region**. Then turn on **Nookal by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nookal https://nookal.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nookal/#connect).

### How do I connect Nookal to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nookal by UsefulAPI** and the URL `https://nookal.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API v3.0 Basic Key** and **Nookal region**. Then install **Nookal by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nookal MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API v3.0 Basic Key** and **Nookal region**. See [Before you connect](https://usefulapi.io/nookal/#setup) for where to find them.

### Do I put my Nookal key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API v3.0 Basic Key** and **Nookal region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nookal credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nookal API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nookal.

### Can the AI change my Nookal data?

All 11 Nookal tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nookal_usage_status` is free). They do not change the limits of the Nookal API, which still apply. Each subscription covers this Nookal server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nookal_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nookal_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nookal_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nookal tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nookal_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nookal MCP server page](https://usefulapi.io/nookal/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
