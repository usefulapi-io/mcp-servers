# TidyCal MCP server

> Read bookings and slots; switch booking types, cancel bookings and edit contacts in TidyCal. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TidyCal).

- Server URL: https://tidycal.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tidycal/

## Connect TidyCal to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TidyCal by UsefulAPI, URL https://tidycal.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TidyCal%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftidycal.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tidycal https://tidycal.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tidycal@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TidyCal by UsefulAPI' https://tidycal.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tidycal --url https://tidycal.usefulapi.io/mcp`, then `codex mcp login tidycal`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TidyCal by UsefulAPI, URL https://tidycal.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TidyCal by UsefulAPI, URL https://tidycal.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tidycal.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TidyCal personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in TidyCal → **Integrations → Advanced → Manage API keys → Personal tokens**. The API is included on every TidyCal plan, including Free. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What bookings do I have next week?
- Which booking types are currently turned off?
- How many people booked my 30-minute call this month, and who cancelled?
- Show me the free slots for my discovery call on Tuesday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TidyCal server only.

## Tools (27)

### Read only (18)

- `tidycal_get_account`: Get account. Get the TidyCal account that the token belongs to: name, email, language and vanity path. Good first call.
- `tidycal_list_booking_types`: List booking types. List the booking types (meeting links) of the account: title, duration, price, URL slug and disabled state.
- `tidycal_get_booking_type`: Get a booking type. Get one booking type by id.
- `tidycal_list_booking_type_timeslots`: List free timeslots. List the times a client can still book for one booking type between two timestamps. Hidden 'look busy' times are left out.
- `tidycal_list_bookings`: List bookings. List the account's bookings, optionally only those starting after `starts_at` or ending before `ends_at`, and optionally only cancelled ones. 100 per page.
- `tidycal_get_booking`: Get a booking. Get one booking by id: time, booking type, contact, meeting link, questions, payment and hosts.
- `tidycal_list_contacts`: List contacts. List contacts (people who booked or were added), with an optional text search.
- `tidycal_get_contact`: Get a contact. Get one contact by id.
- `tidycal_list_subscriptions`: List subscriptions. List recurring subscriptions to booking types, optionally by status, contact or booking type.
- `tidycal_get_subscription`: Get a subscription. Get one subscription by id.
- `tidycal_list_payments`: List payments. List payments for paid bookings, optionally by status and date range (yyyy-mm-dd).
- `tidycal_list_coupons`: List coupons. List discount coupons, newest first, with usage counts and validity.
- `tidycal_list_store_orders`: List store orders. List orders from the TidyCal Store, optionally by status.
- `tidycal_list_availability_schedules`: List availability schedules. List the availability schedules (weekly working hours) and which is the default.
- `tidycal_get_availability_schedule`: Get an availability schedule. Get one availability schedule with its weekly windows.
- `tidycal_list_blocked_bookers`: List blocked bookers. List the blocked emails, domains and phone numbers that cannot book.
- `tidycal_list_teams`: List teams. List the teams the account belongs to.
- `tidycal_list_team_bookings`: List team bookings. List bookings of one team, optionally by date range, host email or host id.

### Changes data (5)

- `tidycal_enable_booking_type`: Enable a booking type. Turn a disabled booking type back on, so clients can book it again. Reversible with tidycal\_disable\_booking\_type.
- `tidycal_disable_booking_type`: Disable a booking type. Turn a booking type off, so clients can no longer book it. Existing bookings stay. Reversible with tidycal\_enable\_booking\_type.
- `tidycal_cancel_booking`: Cancel a booking. Cancel one booking. By default TidyCal emails the booker and the host; set notify to false to cancel silently. This cannot be undone through the API.
- `tidycal_create_contact`: Create a contact. Create a contact with a name and email (and optional timezone). Does not email anyone.
- `tidycal_update_contact`: Update a contact. Change a contact's name, email, timezone or phone number. Only the fields you pass change.

### Your UsefulAPI plan (4)

- `tidycal_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tidycal_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TidyCal tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tidycal_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TidyCal (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tidycal_cancel_subscription`: Cancel the paid plan. Cancel every paid TidyCal subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tidycal\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TidyCal in Claude or ChatGPT?

Review the bookings for the coming week. Check which booking types are open for clients. Turn a booking type off and back on. Cancel a booking without emailing the client. Keep client records up to date. See [what you can do](https://usefulapi.io/tidycal/#uses) for the details.

### Is this an official TidyCal product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TidyCal. The server calls the TidyCal API with your own TidyCal access, so it sees only the data that your account can see.

### How do I connect TidyCal to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TidyCal by UsefulAPI** and the URL `https://tidycal.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TidyCal personal access token**. Then turn on **TidyCal by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tidycal https://tidycal.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tidycal/#connect).

### How do I connect TidyCal to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TidyCal by UsefulAPI** and the URL `https://tidycal.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TidyCal personal access token**. Then install **TidyCal by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TidyCal MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TidyCal personal access token**. See [Before you connect](https://usefulapi.io/tidycal/#setup) for where to find it.

### Do I put my TidyCal key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TidyCal personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TidyCal credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TidyCal API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TidyCal.

### Can the AI change my TidyCal data?

Yes, if you approve it. 5 of the 23 TidyCal tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tidycal_usage_status` is free). They do not change the limits of the TidyCal API, which still apply. Each subscription covers this TidyCal server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tidycal_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tidycal_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tidycal_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TidyCal tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tidycal_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TidyCal MCP server page](https://usefulapi.io/tidycal/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
