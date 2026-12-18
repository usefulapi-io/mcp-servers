# MoeGo MCP server

> Read customers, pets, appointments, orders and reports; add customer notes in MoeGo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MoeGo).

- Server URL: https://moego.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/moego/

## Connect MoeGo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MoeGo by UsefulAPI, URL https://moego.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MoeGo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmoego.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http moego https://moego.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install moego@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MoeGo by UsefulAPI' https://moego.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add moego --url https://moego.usefulapi.io/mcp`, then `codex mcp login moego`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MoeGo by UsefulAPI, URL https://moego.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MoeGo by UsefulAPI, URL https://moego.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://moego.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MoeGo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

MoeGo issues API keys through your Customer Success Manager. Ask them for an API key (the Secret). The key is used only to call the MoeGo API for you and to derive a private account id.

## Example requests

- Which appointments do we have tomorrow, and which pets are coming?
- Show the customers that we added in the last 30 days.
- Which orders from this week are not paid yet?
- Add a note to this customer: prefers a short cut on the legs.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MoeGo server only.

## Tools (35)

### Read only (30)

- `moego_list_companies`: List companies. List the companies the API key can access. Call first: it returns the obfuscated company ids that every other tool needs.
- `moego_get_company`: Get a company. Get one company (name, country, time zone).
- `moego_list_businesses`: List businesses (locations). List the business locations of a company, with address and contact data.
- `moego_get_business`: Get a business (location). Get one business location by obfuscated id.
- `moego_list_customers`: List customers. List pet-parent customers of a company. Filter by phone number or by last update time.
- `moego_get_customer`: Get a customer. Get one customer with contact data, addresses, notes, tags and preferences.
- `moego_list_customer_notes`: List customer notes. List the staff notes on a customer.
- `moego_list_customer_tags`: List customer tags. List the tags on a customer.
- `moego_list_pets`: List pets. List pets of a company. Filter by owner ids or last update time.
- `moego_list_customer_pets`: List pets of a customer. List the pets of one customer.
- `moego_get_pet`: Get a pet. Get one pet (breed, weight, vaccinations, vet, behavior, codes, notes).
- `moego_list_appointments`: List appointments. List appointments of a company. Filter by start time range, status, customers, pets. Times are RFC 3339.
- `moego_get_appointment`: Get an appointment. Get one appointment with its pets, services, staff, times and amounts.
- `moego_list_appointment_notes`: List appointment notes. List the notes of one appointment.
- `moego_list_blocks`: List time blocks. List blocked (not bookable) time slots such as staff days off.
- `moego_get_booking_availability`: Get online booking availability. Get the dates and times that clients can book online for a location. Read only: it books nothing.
- `moego_list_orders`: List orders. List orders (invoices) with status and amounts. Filter by status or last update time.
- `moego_get_order`: Get an order. Get one order with its totals, tips, tax and discounts.
- `moego_list_payments`: List payments. List payments of a company, optionally for given orders.
- `moego_get_payment`: Get a payment. Get one payment with method, status, fees and refunds.
- `moego_list_discounts`: List discount codes. List the discount codes of a company.
- `moego_list_retail_products`: List retail products. List retail products for sale.
- `moego_list_memberships`: List membership plans. List membership plans. Filter by name.
- `moego_list_membership_subscriptions`: List membership subscriptions. List customer membership subscriptions.
- `moego_list_packages`: List customer packages. List prepaid service packages and their usage, optionally for given customers.
- `moego_list_leads`: List leads. List sales leads (potential customers).
- `moego_get_lead`: Get a lead. Get one lead.
- `moego_list_agreements`: List agreements. List agreement templates (contracts and waivers) of a company.
- `moego_list_reports`: List reports. List the business reports that exist for a company (ids for moego\_fetch\_report\_data).
- `moego_fetch_report_data`: Fetch report data. Fetch the table data of one report for a time period.

### Changes data (1)

- `moego_append_customer_note`: Add a customer note. WRITE: add one staff note to a customer profile. It adds a new note on every call and does not replace or delete notes. Do not retry after a timeout: check moego\_list\_customer\_notes first.

### Your UsefulAPI plan (4)

- `moego_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `moego_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MoeGo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `moego_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MoeGo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `moego_cancel_subscription`: Cancel the paid plan. Cancel every paid MoeGo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run moego\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MoeGo in Claude or ChatGPT?

See tomorrow's appointments and the pets. Review a customer, the pets and the notes. Find the orders that are not paid yet. Check which online booking slots are open. Pull a business report for a period. Add a note to a customer profile. See [what you can do](https://usefulapi.io/moego/#uses) for the details.

### Is this an official MoeGo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MoeGo. The server calls the MoeGo API with your own MoeGo access, so it sees only the data that your account can see.

### How do I connect MoeGo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MoeGo by UsefulAPI** and the URL `https://moego.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MoeGo API key**. Then turn on **MoeGo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http moego https://moego.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/moego/#connect).

### How do I connect MoeGo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MoeGo by UsefulAPI** and the URL `https://moego.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MoeGo API key**. Then install **MoeGo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MoeGo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MoeGo API key**. See [Before you connect](https://usefulapi.io/moego/#setup) for where to find it.

### Do I put my MoeGo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MoeGo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MoeGo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MoeGo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MoeGo.

### Can the AI change my MoeGo data?

Yes, if you approve it. 1 of the 31 MoeGo tools can create or change data. The other 30 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`moego_usage_status` is free). They do not change the limits of the MoeGo API, which still apply. Each subscription covers this MoeGo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `moego_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `moego_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `moego_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MoeGo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `moego_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MoeGo MCP server page](https://usefulapi.io/moego/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
