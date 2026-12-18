# Rental Software MCP server

> Check availability and prices; read leads and customers; create or update them in Rental Software. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rental Software).

- Server URL: https://rental-software.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rental-software/

## Connect Rental Software to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rental Software by UsefulAPI, URL https://rental-software.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rental%20Software%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frental-software.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rental-software https://rental-software.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rental-software@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rental Software by UsefulAPI' https://rental-software.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rental-software --url https://rental-software.usefulapi.io/mcp`, then `codex mcp login rental-software`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rental Software by UsefulAPI, URL https://rental-software.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rental Software by UsefulAPI, URL https://rental-software.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rental-software.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rental Software API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Rental Software → **Settings → API Keys** (admin account). The API & WordPress add-on must be active. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our rental items are free on Saturday 7/25/2026?
- What are our most rented items over the last 90 days?
- Show me the open leads for this month and their totals.
- Create a task to call the customer about the delivery window on lead 520247.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rental Software server only.

## Tools (22)

### Read only (12)

- `rentalsoftware_list_rentals`: List rental items. List the active rental items in the inventory, optionally one category. Returns short records; set include\_details for full records. Uses GET /rentals.
- `rentalsoftware_get_rental`: Get rental item. Read one rental item with its options, category, images and optionally its hourly prices. Uses GET /rentals/{id}.
- `rentalsoftware_list_categories`: List categories. List the inventory categories with their IDs and names. Uses GET /categories\_list.
- `rentalsoftware_list_popular_items`: List popular items. List the most rented items, most rented first, over the last N days (times rented on completed events). Uses GET /popular\_items.
- `rentalsoftware_availability_on_day`: Availability on a day. Show how many of each item are rented and available on one day (midnight to midnight, account time zone). Uses GET /availability\_list. An empty day returns one entry named 'No items to display'.
- `rentalsoftware_check_availability_and_price`: Check availability and price. Check whether items are free for a start and end time and get the price. Read-only: it changes nothing. Uses POST /availability\_pricing with a JSON body.
- `rentalsoftware_list_customers`: List customers. List customers. Returns short records; set include\_details for full records. Uses GET /customers.
- `rentalsoftware_get_customer`: Get customer. Read one customer: contact, address, tags and custom fields. Uses GET /customers/{id}.
- `rentalsoftware_list_leads`: List leads. List or search leads (quotes, bookings). Use a saved filter name, or the search fields, not both. An unknown filter name returns leads with no filter applied. Uses GET /leads.
- `rentalsoftware_get_lead`: Get lead. Read one lead: its rentals and prices, status, customer and totals. Set include\_details for worker shifts and attachments. Uses GET /leads/{id}.
- `rentalsoftware_list_setup_list`: List setup list. Read one of the account's setup lists: lead statuses, surfaces, delivery methods, customer types, payment types or referral sources. Uses GET /{list}\_list.
- `rentalsoftware_get_stats`: Get dashboard statistics. Read the dashboard statistics for a time window (default: the last 30 days). Needs the Dashboard Stats permission. Uses GET /stats.

### Changes data (6)

- `rentalsoftware_create_customer`: Create customer. Create a customer record. Returns the new record ID in recordid. Uses POST /customers.
- `rentalsoftware_update_customer`: Update customer. Update fields on one customer. Fields you do not send stay the same; an empty value is ignored, so a field cannot be blanked. Uses POST /customers/{id}.
- `rentalsoftware_create_lead`: Create lead. Create a lead (a quote or booking) for an event. Pass an existing customer\_id, or customer fields to match or create one. event\_zip is required. Uses POST /leads.
- `rentalsoftware_update_lead`: Update lead. Update fields on one lead. Fields you do not send stay the same. Availability is checked again when dates change. Uses POST /leads/{id}.
- `rentalsoftware_create_task`: Create task. Create a task linked to a customer, lead or organization, with an optional reminder. Needs the Sales CRM add-on. Uses POST /tasks.
- `rentalsoftware_add_journal_entry`: Add journal entry. Add a journal (CRM log) entry to a lead or a customer. Give lead\_id or customer\_id. Needs the Sales CRM add-on. Uses POST /journals.

### Your UsefulAPI plan (4)

- `rentalsoftware_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rentalsoftware_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rental Software tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rentalsoftware_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rental Software (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rentalsoftware_cancel_subscription`: Cancel the paid plan. Cancel every paid Rental Software subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rentalsoftware\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rental Software in Claude or ChatGPT?

Check item availability for an event. Find the most rented items. Review leads and their totals. Create a lead for a customer booking. Log a journal entry and create a follow-up task. Read dashboard statistics for a period. See [what you can do](https://usefulapi.io/rental-software/#uses) for the details.

### Is this an official Rental Software product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rental Software. The server calls the Rental Software API with your own Rental Software access, so it sees only the data that your account can see.

### How do I connect Rental Software to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rental Software by UsefulAPI** and the URL `https://rental-software.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rental Software API key**. Then turn on **Rental Software by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rental-software https://rental-software.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rental-software/#connect).

### How do I connect Rental Software to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rental Software by UsefulAPI** and the URL `https://rental-software.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rental Software API key**. Then install **Rental Software by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rental Software MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rental Software API key**. See [Before you connect](https://usefulapi.io/rental-software/#setup) for where to find it.

### Do I put my Rental Software key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rental Software API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rental Software credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rental Software API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rental Software.

### Can the AI change my Rental Software data?

Yes, if you approve it. 6 of the 18 Rental Software tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rentalsoftware_usage_status` is free). They do not change the limits of the Rental Software API, which still apply. Each subscription covers this Rental Software server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rentalsoftware_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rentalsoftware_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rentalsoftware_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rental Software tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rentalsoftware_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rental Software MCP server page](https://usefulapi.io/rental-software/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
