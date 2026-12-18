# Appointedd MCP server

> Read Appointedd bookings, customers and availability; create, change and cancel bookings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Appointedd).

- Server URL: https://appointedd.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/appointedd/

## Connect Appointedd to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Appointedd by UsefulAPI, URL https://appointedd.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Appointedd%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fappointedd.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http appointedd https://appointedd.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install appointedd@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Appointedd by UsefulAPI' https://appointedd.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add appointedd --url https://appointedd.usefulapi.io/mcp`, then `codex mcp login appointedd`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Appointedd by UsefulAPI, URL https://appointedd.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Appointedd by UsefulAPI, URL https://appointedd.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://appointedd.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Appointedd API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Appointedd under **Settings → API** (`app.appointedd.com/management/settings/api`); the API needs a plan that includes it. The key has full access to your organisation. Your key is used only to call the Appointedd API on your behalf; it is never shown to anyone. Booking data can include customers' personal details.

## Example requests

- What bookings do I have tomorrow, and who are the customers?
- Find the next free 30-minute slot for a consultation with any resource this week.
- Book Ada Lovelace (ada@example.org) into the first free slot on Monday.
- Cancel the 3 pm booking for Sam Jones and mark the other customer as arrived.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Appointedd server only.

## Tools (24)

### Read only (12)

- `appointedd_list_bookings`: List bookings. List bookings, newest first by default. Filter by time window (after/before), customer, service, resource, category, status or creation/update time. Each booking has its service, resource, start/end, status and the customers on it (with their notes, questions and statuses). Page with `next`.
- `appointedd_list_customers`: List customers. List customers in the CRM: name, email, phone/mobile, address, tags, custom fields, marketing opt-in. Page with `next`.
- `appointedd_get_customer`: Get customer. One customer by id.
- `appointedd_list_resources`: List resources. List resources (the staff members, rooms or equipment that bookings are made for): name, assigned service ids and resource group ids. Page with `next`.
- `appointedd_list_resource_groups`: List resource groups. List resource groups (id and name). Page with `next`.
- `appointedd_list_services`: List services. List services (what can be booked): name, category, durations and prices, buffers, occupancy and booking type. Page with `next`.
- `appointedd_get_service`: Get service. One service by id, including its booking questions, durations, prices and buffers.
- `appointedd_list_service_categories`: List service categories. List service categories (id and name). Page with `next`.
- `appointedd_get_service_category`: Get service category. One service category by id.
- `appointedd_find_available_intervals`: Find available times. Find the start times at which a service can be booked in the given ranges, with the free resource ids for each (and existing group bookings with room). Step 1 of making a booking: pick a start, then appointedd\_create\_reservation. Read-only.
- `appointedd_find_available_dates`: Find available days. Find which days in the given ranges have any availability for a service (a calendar view; use appointedd\_find\_available\_intervals for the times). Read-only.
- `appointedd_get_reservation`: Get reservation. One reservation (availability slot) by id: its service, resource, times and expiry.

### Changes data (8)

- `appointedd_create_customer`: Create customer. WRITE: create a customer in the CRM (first and last name required; email, mobile, phone, tags optional).
- `appointedd_update_customer`: Update customer. WRITE: change a customer's name, email, mobile, phone or tags. Only the fields you pass are sent; `tags` replaces the customer's tag list.
- `appointedd_create_reservation`: Create reservation (hold a time). WRITE: hold a date and time for a booking (step 2). The reservation blocks that slot for `expires_after` minutes (default: the organisation's setting); then call appointedd\_create\_booking with the returned reservation id. Without resource\_id a free resource assigned to the service is picked.
- `appointedd_create_booking`: Create booking. WRITE: turn an active reservation into a booking (step 3) for one or more customers; Appointedd matches each customer to the CRM by name/email/mobile or creates it. Payment requests are NOT sent unless send\_payment\_request is true. With an empty customers list an empty booking is created.
- `appointedd_update_booking`: Update booking. WRITE: change a booking's service, resource, label or total spaces, or move it by giving `parts` with new start/end times. Customers are NOT emailed unless send\_notifications is true.
- `appointedd_update_booking_customer`: Update customer on booking. WRITE: set the arrival status (Arrived, Complete, No Show, No Status) and/or notes of one customer on a booking. customer\_booking\_id is the customer's `customer_booking_id` (or `customer_id`) in the booking's customers list.
- `appointedd_cancel_booking`: Cancel booking. WRITE (cannot be undone): cancel a whole booking. Appointedd may notify the customers according to the organisation's settings. To remove one customer from a group booking use appointedd\_cancel\_booking\_customer.
- `appointedd_cancel_booking_customer`: Cancel customer on booking. WRITE (cannot be undone): cancel one customer's place on a booking (the booking stays for the others). customer\_booking\_id is the `customer_booking_id` in the booking's customers list.

### Your UsefulAPI plan (4)

- `appointedd_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `appointedd_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Appointedd tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `appointedd_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Appointedd (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `appointedd_cancel_subscription`: Cancel the paid plan. Cancel every paid Appointedd subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run appointedd\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Appointedd in Claude or ChatGPT?

List tomorrow's bookings. Find the next open slot for a service. Look up a customer and their bookings. Book a customer into a slot. Mark arrivals and no-shows. Move or cancel a booking. See [what you can do](https://usefulapi.io/appointedd/#uses) for the details.

### Is this an official Appointedd product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Appointedd. The server calls the Appointedd API with your own Appointedd access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Appointedd to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Appointedd by UsefulAPI** and the URL `https://appointedd.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Appointedd API key**. Then turn on **Appointedd by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http appointedd https://appointedd.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/appointedd/#connect).

### How do I connect Appointedd to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Appointedd by UsefulAPI** and the URL `https://appointedd.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Appointedd API key**. Then install **Appointedd by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Appointedd MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Appointedd API key**. See [Before you connect](https://usefulapi.io/appointedd/#setup) for where to find it.

### Do I put my Appointedd key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Appointedd API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Appointedd credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Appointedd API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Appointedd.

### Can the AI change my Appointedd data?

Yes, if you approve it. 8 of the 20 Appointedd tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`appointedd_usage_status` is free). They do not change the limits of the Appointedd API, which still apply. Each subscription covers this Appointedd server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `appointedd_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `appointedd_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `appointedd_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Appointedd tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `appointedd_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Appointedd MCP server page](https://usefulapi.io/appointedd/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
