# Aryeo MCP server

> Manage real-estate media orders, appointments, listings, customers and tasks in Aryeo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Aryeo).

- Server URL: https://aryeo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/aryeo/

## Connect Aryeo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Aryeo by UsefulAPI, URL https://aryeo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Aryeo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faryeo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http aryeo https://aryeo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install aryeo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Aryeo by UsefulAPI' https://aryeo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add aryeo --url https://aryeo.usefulapi.io/mcp`, then `codex mcp login aryeo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Aryeo by UsefulAPI, URL https://aryeo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Aryeo by UsefulAPI, URL https://aryeo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://aryeo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aryeo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Aryeo under **Settings → Developer** (API keys). The key acts with the permissions of the user who created it. Use a token you authorize for this integration. Requested orders, property and media links, customer contact details, team schedules and task records pass to your chosen AI client and its LLM provider; the API key is not sent to the LLM. Tools can replace internal notes, cancel or reschedule appointments (with your explicit notification choice), create customers (possibly emailing invitations), and create or complete tasks. No payments or refunds are exposed. Requests are never automatically retried. Revoke or regenerate the token in Developer Settings to stop access. Billing identity uses the owner when available; key, owner or permission changes can start a new identity. Respect the rights attached to media before sharing it.

## Example requests

- Which orders are still unpaid, and for which customers?
- What shoots are scheduled this week and who is assigned to each?
- Move tomorrow's 10am appointment to 2pm and tell the customer.
- Add an internal note to the order for 123 Main St: gate code 4821.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Aryeo account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Aryeo account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Aryeo account, 1,000,000 tool calls / month

Each paid plan covers this Aryeo server only.

## Tools (28)

### Read only (18)

- `aryeo_list_orders`: List orders. List the orders of your Aryeo company (newest first by default), with payment status, fulfillment status, totals and links. Filter by search text (address or customer), payment/fulfillment status, appointment date range, tags or assigned users.
- `aryeo_get_order`: Get order. One order by id: customer, address, status, totals, payment and invoice links. Add include=items,appointments,listing,customer for the line items and visits.
- `aryeo_list_appointments`: List appointments. List appointments (shoots/visits), by default the SCHEDULED ones, newest start first. Filter by upcoming/past, status, a start-time window or the assigned users. Use include=order,order.address,users to see where and who.
- `aryeo_get_appointment`: Get appointment. One appointment by id: status, start/end, duration, assigned users and items.
- `aryeo_list_available_timeslots`: List available timeslots. Bookable timeslots for ONE day (in the given timezone) for a proposed or existing appointment. Give either appointment\_id, or duration + interval (minutes). Optionally restrict to users and tie it to an order.
- `aryeo_list_available_dates`: List available dates. Days that still have availability for a proposed or existing appointment: give a start/end range or a timeframe, plus either appointment\_id or duration + interval (minutes).
- `aryeo_list_listings`: List listings. List the property listings of your Aryeo company (address, status, price, bedrooms, delivery status, thumbnails). Filter by search text, address, listing agent, status, price/size ranges or delivery status.
- `aryeo_get_listing`: Get listing. One listing by id: address, status, price, lot/building details, agents. Add include=images,videos,orders.appointments for media and visits.
- `aryeo_get_listing_stats`: Get listing statistics. Viewing statistics of a listing's property website (visits, views).
- `aryeo_list_customers`: List customers. List your customers (the agents, brokerages and teams who order from you) with contact details and balances. Filter by name, email, email domain, phone or search text.
- `aryeo_list_products`: List products. List your services/products (main products and add-ons) with type, active state and variants. Inactive products are hidden unless include\_inactive is true.
- `aryeo_list_product_categories`: List product categories. List the product categories (use the ids to filter aryeo\_list\_products).
- `aryeo_list_coupons`: List coupons. List discount coupons (name, percent or amount off, active state, times redeemed).
- `aryeo_list_order_forms`: List order forms. List your order forms (the public booking forms customers use), with title, URL and scheduling settings.
- `aryeo_list_team_members`: List team members. List your company's team members (photographers and staff) with role, status, service-provider flag and permissions. Each member has two ids: the member `id` (for aryeo\_list\_team\_member\_events and as the task assignee company\_team\_member\_id) and `company_user.id` (the USER id, for the user\_ids filters of orders, appointments, timeslots and dates). company\_user is included by default.
- `aryeo_list_team_member_events`: List team member calendar. A team member's calendar between two moments: appointments, blocks, external events and buffers. Use aryeo\_list\_team\_members for the id.
- `aryeo_list_tasks`: List tasks. List tasks (to-dos such as editing or delivery steps) with assignee, due date and completion state.
- `aryeo_get_task`: Get task. One task by id.

### Changes data (6)

- `aryeo_update_order_notes`: Update order notes. REPLACE the internal notes of an order (visible to your team only, not to the customer). The whole note is overwritten: read the order first and send the full new text. An empty string clears the notes.
- `aryeo_cancel_appointment`: Cancel appointment. CANCEL an appointment. With notify=true Aryeo sends a cancellation notice to the order's customer (an email/message to a third party); with notify=false nobody is told. Cancelling can trigger fees or free the slot for other bookings.
- `aryeo_reschedule_appointment`: Reschedule appointment. MOVE an appointment to a new start and end time. With notify=true Aryeo sends a reschedule notice to the order's customer (a message to a third party). Check availability first (aryeo\_list\_available\_timeslots).
- `aryeo_create_customer`: Create customer. Create a customer (an agent or brokerage that can place orders) in your Aryeo company from an owner name and email. Look the email up with aryeo\_list\_customers first to avoid duplicates. Aryeo may email the new customer an invitation.
- `aryeo_create_task`: Create task. Create a task, optionally with a description, due date and an assignee (a company team member id).
- `aryeo_complete_task`: Complete task. Mark a task completed (now, or at the given time).

### Your UsefulAPI plan (4)

- `aryeo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `aryeo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Aryeo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `aryeo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Aryeo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `aryeo_cancel_subscription`: Cancel the paid plan. Cancel every paid Aryeo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run aryeo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Aryeo in Claude or ChatGPT?

Review unpaid media orders. Plan upcoming shoots. Reschedule a shoot. Update an internal order note. Track delivery tasks. See [what you can do](https://usefulapi.io/aryeo/#uses) for the details.

### Is this an official Aryeo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Aryeo. The server calls the Aryeo API with your own Aryeo access, so it sees only the data that your account can see.

### How do I connect Aryeo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Aryeo by UsefulAPI** and the URL `https://aryeo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Aryeo API key**. Then turn on **Aryeo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http aryeo https://aryeo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/aryeo/#connect).

### How do I connect Aryeo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Aryeo by UsefulAPI** and the URL `https://aryeo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Aryeo API key**. Then install **Aryeo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Aryeo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Aryeo API key**. See [Before you connect](https://usefulapi.io/aryeo/#setup) for where to find it.

### Do I put my Aryeo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aryeo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Aryeo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Aryeo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Aryeo.

### Can the AI change my Aryeo data?

Yes, if you approve it. 6 of the 24 Aryeo tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`aryeo_usage_status` is free). They do not change the limits of the Aryeo API, which still apply. Each subscription covers this Aryeo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `aryeo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `aryeo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `aryeo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Aryeo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `aryeo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Aryeo MCP server page](https://usefulapi.io/aryeo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
