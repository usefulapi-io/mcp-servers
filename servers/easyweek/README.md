# EasyWeek MCP server

> Read bookings, slots, staff and customers; add customers, book and change bookings in EasyWeek. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by EasyWeek).

- Server URL: https://easyweek.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/easyweek/

## Connect EasyWeek to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name EasyWeek by UsefulAPI, URL https://easyweek.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EasyWeek%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feasyweek.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http easyweek https://easyweek.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install easyweek@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'EasyWeek by UsefulAPI' https://easyweek.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add easyweek --url https://easyweek.usefulapi.io/mcp`, then `codex mcp login easyweek`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name EasyWeek by UsefulAPI, URL https://easyweek.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name EasyWeek by UsefulAPI, URL https://easyweek.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://easyweek.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EasyWeek API key** and **Workspace slug**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in EasyWeek → **Settings → Developers → API keys**; the full secret is shown only once. The workspace slug is the workspace part of your EasyWeek address. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Show today's bookings for our main location.
- Find the next free slot for a haircut with Anna this week.
- Move Maria's appointment on Friday to 14:00.
- Which customers have had more than three no-shows this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this EasyWeek server only.

## Tools (24)

### Read only (14)

- `easyweek_get_workspace`: Get workspace. Get the workspace name, slug, currency, time format, languages and contact details.
- `easyweek_list_locations`: List locations. List the locations (branches) of the workspace. Use the location UUIDs in other tools.
- `easyweek_list_staffers`: List staff. List the active staff members (staffers) of a location with their roles.
- `easyweek_list_staffer_categories`: List staff categories. List the staff categories (roles) of a location.
- `easyweek_list_services`: List services. List the bookable services of a location with prices, durations and assigned staff. Optional filters by category or staff member.
- `easyweek_list_service_categories`: List service categories. List the service categories of a location.
- `easyweek_get_service`: Get service. Get one service with its price, duration and settings.
- `easyweek_get_available_slots`: Get available time slots. Get the free time slots for a service at a location within a date range, optionally for one staff member.
- `easyweek_get_next_available_slots`: Get next available slots. Find the next open time slots for a service at a location, optionally for one staff member.
- `easyweek_list_bookings`: List bookings. List bookings with optional filters by customer, location, staff member, state, status and date ranges.
- `easyweek_get_booking`: Get booking. Get one booking with its customer, service, staff member, status and notes.
- `easyweek_list_booking_statuses`: List booking statuses. List the booking statuses of the workspace (their UUIDs are needed to change a booking's status).
- `easyweek_list_customers`: List customers. List customers, optionally filtered by phone or email.
- `easyweek_get_customer`: Get customer. Get one customer's contact details and notes.

### Changes data (6)

- `easyweek_create_booking`: Create booking. Create a booking for a customer at a location and service. Creates a real appointment and may notify the customer.
- `easyweek_create_customer`: Create customer. Create a customer record with contact details.
- `easyweek_update_booking_status`: Update booking status. Set a new status on a booking. Get status UUIDs from easyweek\_list\_booking\_statuses.
- `easyweek_reschedule_booking`: Reschedule booking. Move a booking to a new start time. May notify the customer.
- `easyweek_cancel_booking`: Cancel booking. Cancel a booking, with an optional predefined reason and internal note.
- `easyweek_update_booking_notes`: Update booking public note. Replace the public note of a booking (the note the customer can see).

### Your UsefulAPI plan (4)

- `easyweek_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `easyweek_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the EasyWeek tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `easyweek_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for EasyWeek (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `easyweek_cancel_subscription`: Cancel the paid plan. Cancel every paid EasyWeek subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run easyweek\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with EasyWeek in Claude or ChatGPT?

Review today's bookings and active staff. Find the next open slot for a service. Look up a customer and their bookings. Book an appointment for a new customer. Reschedule or cancel a booking. Update the status and public note of a booking. See [what you can do](https://usefulapi.io/easyweek/#uses) for the details.

### Is this an official EasyWeek product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by EasyWeek. The server calls the EasyWeek API with your own EasyWeek access, so it sees only the data that your account can see.

### How do I connect EasyWeek to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **EasyWeek by UsefulAPI** and the URL `https://easyweek.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **EasyWeek API key** and **Workspace slug**. Then turn on **EasyWeek by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http easyweek https://easyweek.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/easyweek/#connect).

### How do I connect EasyWeek to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **EasyWeek by UsefulAPI** and the URL `https://easyweek.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **EasyWeek API key** and **Workspace slug**. Then install **EasyWeek by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted EasyWeek MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **EasyWeek API key** and **Workspace slug**. See [Before you connect](https://usefulapi.io/easyweek/#setup) for where to find them.

### Do I put my EasyWeek key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EasyWeek API key** and **Workspace slug**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my EasyWeek credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the EasyWeek API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in EasyWeek.

### Can the AI change my EasyWeek data?

Yes, if you approve it. 6 of the 20 EasyWeek tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`easyweek_usage_status` is free). They do not change the limits of the EasyWeek API, which still apply. Each subscription covers this EasyWeek server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `easyweek_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `easyweek_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `easyweek_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a EasyWeek tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `easyweek_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [EasyWeek MCP server page](https://usefulapi.io/easyweek/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
