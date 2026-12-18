# yAppointment MCP server

> Read bookings and customers; find open slots; create, change or cancel bookings in yAppointment. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by yAppointment).

- Server URL: https://yappointment.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/yappointment/

## Connect yAppointment to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name yAppointment by UsefulAPI, URL https://yappointment.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=yAppointment%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fyappointment.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http yappointment https://yappointment.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install yappointment@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'yAppointment by UsefulAPI' https://yappointment.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add yappointment --url https://yappointment.usefulapi.io/mcp`, then `codex mcp login yappointment`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name yAppointment by UsefulAPI, URL https://yappointment.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name yAppointment by UsefulAPI, URL https://yappointment.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://yappointment.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own yAppointment app's client ID and secret, then sign in with your yAppointment account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A company admin creates the app once in yAppointment under **Developers → OAuth Apps → Create app**: any name, redirect URI **https://yappointment.usefulapi.io/callback** (press Enter to add it), and under Allowed scopes tick **read:bookings, write:bookings, read:customers, write:customers, read:analytics** (read:profile is already ticked; leave webhooks:manage off). Copy the client secret right away: yAppointment shows it only once. Then enter the client ID and secret here. The secret is stored encrypted and is used only to sign you in and refresh your yAppointment access.

This server reads your company profile, services, bookings, customers and booking statistics, and can create or change bookings and customers when you ask it to. It never manages webhooks. To revoke access, delete the OAuth app in yAppointment: its tokens stop working at once.

## Example requests

- Which bookings do we have tomorrow, and who is each one for?
- How many bookings did we complete last month, grouped by week?
- Find the first free 60-minute slot for the massage service next Tuesday in Europe/Prague.
- Move the 3 pm booking for tomorrow to 15:00 and add a note that the client asked for it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this yAppointment server only.

## Tools (19)

### Read only (10)

- `yappointment_get_account`: Get account context. Return the company this connection belongs to and the granted scopes. A signed-in (OAuth) connection returns the company id only; a secret key (stdio) also returns name, timezone and weekStartDay. Call it first to get company\_id for yappointment\_get\_available\_slots.
- `yappointment_list_services`: List services. List the company's services with duration, price, active and bookable flags. Use the id as service\_id for bookings.
- `yappointment_list_employees`: List employees. List the company's employees with their services, working hours and bookable locations.
- `yappointment_list_locations`: List locations. List the company's locations with address, timezone and working hours.
- `yappointment_list_bookings`: List bookings. List bookings, optionally filtered by status and a from/to date range. Returns service, employee, location, customer and times.
- `yappointment_get_booking`: Get a booking. Get one booking by id with its status, times, notes and linked customer.
- `yappointment_get_booking_summary`: Get booking statistics. Return booking counts (total, completed, cancelled) and revenue per day, week or month for a date range.
- `yappointment_get_available_slots`: Get available time slots. Return free start and end times for a service over a date range in a given timezone, optionally for one employee or location. Needs company\_id from yappointment\_get\_account. Uses POST but changes nothing.
- `yappointment_list_customers`: List customers. List customers, optionally searching name, email or phone (case-insensitive substring).
- `yappointment_get_customer`: Get a customer. Get one customer by id with contact fields and notes.

### Changes data (5)

- `yappointment_create_booking`: Create a booking. Create a booking for a service at a start time. customer\_id and customer are both optional: pass an existing customer\_id, or a customer object. Writes company data.
- `yappointment_update_booking`: Update a booking. Move a booking to a new start time, change its notes, or set its status. Writes company data.
- `yappointment_cancel_booking`: Cancel a booking. Cancel a booking, recording who cancelled it (tenant or customer) and an optional reason. Writes company data.
- `yappointment_create_customer`: Create a customer. Create a customer with a name and optional email, phone, address, notes and birth date. Writes company data.
- `yappointment_update_customer`: Update a customer. Change a customer's name, email, phone, address, notes or birth date. Only the fields you pass change. Writes company data.

### Your UsefulAPI plan (4)

- `yappointment_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `yappointment_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the yAppointment tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `yappointment_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for yAppointment (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `yappointment_cancel_subscription`: Cancel the paid plan. Cancel every paid yAppointment subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run yappointment\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with yAppointment in Claude or ChatGPT?

See the day's bookings and who each one is for. Report completed bookings by week or month. Find the first open slot for a service. Book a service for a new or existing customer. Move or cancel a booking. See [what you can do](https://usefulapi.io/yappointment/#uses) for the details.

### Is this an official yAppointment product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by yAppointment. The server calls the yAppointment API with your own yAppointment access, so it sees only the data that your account can see.

### How do I connect yAppointment to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **yAppointment by UsefulAPI** and the URL `https://yappointment.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **yAppointment** app's client ID and secret, then sign in and approve the access. Then turn on **yAppointment by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http yappointment https://yappointment.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/yappointment/#connect).

### How do I connect yAppointment to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **yAppointment by UsefulAPI** and the URL `https://yappointment.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **yAppointment** app's client ID and secret, then sign in and approve the access. Then install **yAppointment by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted yAppointment MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own yAppointment API app (see [Before you connect](https://usefulapi.io/yappointment/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A yAppointment account with API access and your own yAppointment API app (its client ID and secret). See [Before you connect](https://usefulapi.io/yappointment/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own yAppointment app's client ID and secret, then sign in with your yAppointment account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my yAppointment credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the yAppointment API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in yAppointment at any time.

### Can the AI change my yAppointment data?

Yes, if you approve it. 5 of the 15 yAppointment tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`yappointment_usage_status` is free). They do not change the limits of the yAppointment API, which still apply. Each subscription covers this yAppointment server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `yappointment_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `yappointment_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `yappointment_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a yAppointment tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `yappointment_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [yAppointment MCP server page](https://usefulapi.io/yappointment/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
