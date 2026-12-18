# Rock Gym Pro MCP server

> Read customers, bookings, check-ins, invoices and sales in Rock Gym Pro. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rock Gym Pro).

- Server URL: https://rock-gym-pro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rock-gym-pro/

## Connect Rock Gym Pro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rock Gym Pro by UsefulAPI, URL https://rock-gym-pro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rock%20Gym%20Pro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frock-gym-pro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rock-gym-pro https://rock-gym-pro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rock-gym-pro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rock Gym Pro by UsefulAPI' https://rock-gym-pro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rock-gym-pro --url https://rock-gym-pro.usefulapi.io/mcp`, then `codex mcp login rock-gym-pro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rock Gym Pro by UsefulAPI, URL https://rock-gym-pro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rock Gym Pro by UsefulAPI, URL https://rock-gym-pro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rock-gym-pro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API username**, **API key** and **Facility code (3 letters)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your API username and key are created by a Cloud Org Admin in RGP Cloud (locally hosted installs: ask Rock Gym Pro support to enable the API). The facility code is the 3 capital letters of your gym. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- How many customers are checked in at our gym right now?
- List the members whose membership has expired in the last 30 days.
- Which bookings do we have for the Saturday climbing class?
- Show the invoices issued this month.
- What were our daily numbers for last week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rock Gym Pro server only.

## Tools (23)

### Read only (19)

- `rockgympro_list_facilities`: List facilities. List the facilities the connected API key can read, with their 3-letter codes. Start here to find a facilityCode for the other tools.
- `rockgympro_get_connection_info`: Get API connection info. Show the token information for the connected API key. Use it to check that the key works.
- `rockgympro_get_setting`: Get a setting. Get one setting value by name (the settings table), optionally for several facilities.
- `rockgympro_list_customers`: List customers. List the customers of a facility, filtered by type, status, dates, name, email or address. Text filters accept % wildcards. Page through results with page and limit.
- `rockgympro_get_customer`: Get a customer. Get one customer's details by customer GUID.
- `rockgympro_list_bookings`: List bookings. List the bookings of a facility, optionally for one customer or a date-time range. Page with startId, page and limit.
- `rockgympro_get_booking`: Get a booking. Get one booking's details by its ID.
- `rockgympro_list_checkins`: List check-ins. List the check-ins of a facility, optionally for one customer or a date-time range. Page with startId, page and limit.
- `rockgympro_get_checkin`: Get a check-in. Get one check-in by its ID.
- `rockgympro_get_active_checkin_count`: Count active check-ins. Get how many customers are checked in right now at a facility.
- `rockgympro_list_invoices`: List invoices. List the invoices of a facility, optionally for one customer or a date-time range. Void invoices are included unless includeVoidInvoices is 0.
- `rockgympro_get_invoice`: Get an invoice. Get one invoice's details by its ID.
- `rockgympro_list_sales`: List sales. List sales by product for a facility, optionally for one product or a date-time range.
- `rockgympro_list_timeclock_entries`: List timeclock entries. List staff timeclock entries of a facility, optionally for one customer (staff member) or a date-time range.
- `rockgympro_get_timeclock_entry`: Get a timeclock entry. Get one timeclock entry by its ID.
- `rockgympro_list_daily_numbers`: List daily numbers. List the daily number figures of a facility for a date range, optionally for one tag.
- `rockgympro_list_staff`: List staff. List the staff records the connected API key can read.
- `rockgympro_list_event_widgets`: List event widgets. List the event widget GUIDs of a facility. Use a GUID with rockgympro\_get\_event\_widget\_events.
- `rockgympro_get_event_widget_events`: Get event widget events. Get the events of one event widget for a facility and a date-time range.

### Your UsefulAPI plan (4)

- `rockgympro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rockgympro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rock Gym Pro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rockgympro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rock Gym Pro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rockgympro_cancel_subscription`: Cancel the paid plan. Cancel every paid Rock Gym Pro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rockgympro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rock Gym Pro in Claude or ChatGPT?

See who is checked in right now. Find a customer and open the record. Review the bookings for a class. Check invoices and sales for a period. Read daily numbers and staff timeclock entries. See [what you can do](https://usefulapi.io/rock-gym-pro/#uses) for the details.

### Is this an official Rock Gym Pro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rock Gym Pro. The server calls the Rock Gym Pro API with your own Rock Gym Pro access, so it sees only the data that your account can see.

### How do I connect Rock Gym Pro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rock Gym Pro by UsefulAPI** and the URL `https://rock-gym-pro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API username**, **API key** and **Facility code (3 letters)**. Then turn on **Rock Gym Pro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rock-gym-pro https://rock-gym-pro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rock-gym-pro/#connect).

### How do I connect Rock Gym Pro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rock Gym Pro by UsefulAPI** and the URL `https://rock-gym-pro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API username**, **API key** and **Facility code (3 letters)**. Then install **Rock Gym Pro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rock Gym Pro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API username**, **API key** and **Facility code (3 letters)**. See [Before you connect](https://usefulapi.io/rock-gym-pro/#setup) for where to find them.

### Do I put my Rock Gym Pro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API username**, **API key** and **Facility code (3 letters)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rock Gym Pro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rock Gym Pro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rock Gym Pro.

### Can the AI change my Rock Gym Pro data?

All 19 Rock Gym Pro tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rockgympro_usage_status` is free). They do not change the limits of the Rock Gym Pro API, which still apply. Each subscription covers this Rock Gym Pro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rockgympro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rockgympro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rockgympro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rock Gym Pro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rockgympro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rock Gym Pro MCP server page](https://usefulapi.io/rock-gym-pro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
