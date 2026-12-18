# PushPress MCP server

> Read members, classes, check-ins, events and plans; create customers in PushPress. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PushPress).

- Server URL: https://pushpress.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pushpress/

## Connect PushPress to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PushPress by UsefulAPI, URL https://pushpress.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PushPress%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpushpress.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pushpress https://pushpress.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pushpress@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PushPress by UsefulAPI' https://pushpress.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pushpress --url https://pushpress.usefulapi.io/mcp`, then `codex mcp login pushpress`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PushPress by UsefulAPI, URL https://pushpress.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PushPress by UsefulAPI, URL https://pushpress.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pushpress.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PushPress API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in your PushPress account under **API keys**; the menu location can change, so check the PushPress help center if you cannot find it. Your key is used only to call the PushPress API on your behalf and to derive a private account id; it is never shown to anyone. Leave the company id empty unless your key covers several gyms.

## Example requests

- How many members checked in to classes last week?
- Which classes are on the schedule tomorrow, and who is booked?
- Find the customer with the email address jane@example.com and show her membership.
- Create a new customer for Sam Lee with his email address and phone number.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PushPress server only.

## Tools (22)

### Read only (17)

- `pushpress_get_company`: Get company. Get the gym (company) this API key belongs to: name, address and contact details.
- `pushpress_list_customers`: List customers. List gym customers (members). Filter by email or role. Each customer has id, name, email, phone and membership details.
- `pushpress_get_customer`: Get customer. Get one customer by UUID: name, contact details, address, membership details and assigned staff.
- `pushpress_list_classes`: List classes. List scheduled classes, optionally from a start date. Returns class id, title, coach, location and times.
- `pushpress_get_class`: Get class. Get one scheduled class by id. Optional expand adds related records as PushPress defines them.
- `pushpress_list_class_types`: List class types. List the class types (templates such as Spin or Yoga) the gym offers.
- `pushpress_get_class_type`: Get class type. Get one class type by id.
- `pushpress_list_reservations`: List reservations. List reservations, optionally for one calendar item (a class or event).
- `pushpress_get_reservation`: Get reservation. Get one reservation by id.
- `pushpress_count_checkins`: Count check-ins. Count check-ins in a date range, optionally for one customer or check-in type.
- `pushpress_list_class_checkins`: List class check-ins. List check-ins for classes in a date range, optionally for one customer.
- `pushpress_get_class_checkin`: Get class check-in. Get one class check-in by UUID.
- `pushpress_list_events`: List events. List gym events (workshops, camps and other non-class calendar events), optionally from a start date.
- `pushpress_get_event`: Get event. Get one event by id. Optional expand adds related records as PushPress defines them.
- `pushpress_list_enrollments`: List enrollments. List enrollments (a customer's plan or program sign-ups), optionally for one customer or status.
- `pushpress_get_enrollment`: Get enrollment. Get one enrollment by UUID.
- `pushpress_get_plan`: Get plan. Get one membership or pricing plan by id.

### Changes data (1)

- `pushpress_create_customer`: Create customer. Create a new customer (member) with an email address and optional name, phone and date of birth. Writes a new record: check the details first.

### Your UsefulAPI plan (4)

- `pushpress_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pushpress_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PushPress tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pushpress_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PushPress (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pushpress_cancel_subscription`: Cancel the paid plan. Cancel every paid PushPress subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pushpress\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PushPress in Claude or ChatGPT?

Count member check-ins for a period. Review the class schedule and bookings. Look up a member and the plans they joined. Add a new member. See [what you can do](https://usefulapi.io/pushpress/#uses) for the details.

### Is this an official PushPress product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PushPress. The server calls the PushPress API with your own PushPress access, so it sees only the data that your account can see.

### How do I connect PushPress to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PushPress by UsefulAPI** and the URL `https://pushpress.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PushPress API key**. Then turn on **PushPress by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pushpress https://pushpress.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pushpress/#connect).

### How do I connect PushPress to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PushPress by UsefulAPI** and the URL `https://pushpress.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PushPress API key**. Then install **PushPress by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PushPress MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PushPress API key**. See [Before you connect](https://usefulapi.io/pushpress/#setup) for where to find it.

### Do I put my PushPress key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PushPress API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PushPress credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PushPress API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PushPress.

### Can the AI change my PushPress data?

Yes, if you approve it. 1 of the 18 PushPress tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pushpress_usage_status` is free). They do not change the limits of the PushPress API, which still apply. Each subscription covers this PushPress server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pushpress_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pushpress_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pushpress_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PushPress tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pushpress_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PushPress MCP server page](https://usefulapi.io/pushpress/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
