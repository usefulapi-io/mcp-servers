# TimetableOS MCP server

> Read members, memberships, sessions and bookings; book members and capture leads in TimetableOS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TimetableOS).

- Server URL: https://timetableos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/timetableos/

## Connect TimetableOS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TimetableOS by UsefulAPI, URL https://timetableos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TimetableOS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftimetableos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http timetableos https://timetableos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install timetableos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TimetableOS by UsefulAPI' https://timetableos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add timetableos --url https://timetableos.usefulapi.io/mcp`, then `codex mcp login timetableos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TimetableOS by UsefulAPI, URL https://timetableos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TimetableOS by UsefulAPI, URL https://timetableos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://timetableos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TimetableOS business API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in TimetableOS → **Manage → Developers**. The key starts with `rd_live_` and is shown once. It is used only to call the API for you and to derive a private account id; it is never shown to anyone.

## Example requests

- Which members have a membership that is past due, and what do they owe?
- Show the sessions of the yoga class this week and how many spots are left.
- Book member 1017 into tomorrow's 18:00 class and tell me if it is full.
- Capture this website enquiry as a lead for the pilates studio.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TimetableOS server only.

## Tools (27)

### Read only (17)

- `timetableos_check_key`: Check API key. Show the business this API key belongs to and what the key may do (its scopes and locations). Needs no scope. Use it first to test a key.
- `timetableos_list_members`: List members. List members of the studio. Filter by name, email, phone or member number (q), status, tag, home location or changes since a time. Needs members:read.
- `timetableos_get_member`: Get member. Get one member by id: name, contact details, status, home location, tags and join date. Needs members:read.
- `timetableos_list_memberships`: List memberships. List memberships, the plans members hold. Filter by member, status or plan. Needs memberships:read.
- `timetableos_get_membership`: Get membership. Get one membership: its plan, status, price, billing dates and visits left. Needs memberships:read.
- `timetableos_list_plans`: List membership plans. List membership plans and passes the studio sells (price, billing, visits). Needs plans:read.
- `timetableos_get_plan`: Get membership plan. Get one membership plan: price, signup fee, billing interval and eligible locations. Needs plans:read.
- `timetableos_list_classes`: List classes. List the classes, appointments, workshops and open-access offers of the studio. Needs classes:read.
- `timetableos_get_class`: Get class. Get one class: duration, capacity, drop-in price and waitlist setting. Needs classes:read.
- `timetableos_list_sessions`: List sessions. List scheduled sessions (occurrences) of the classes in a time window, with capacity, booked count, spots left and waitlist. Needs classes:read.
- `timetableos_get_session`: Get session. Get one scheduled session: class, start and end, room, instructor, capacity and spots left. Needs classes:read.
- `timetableos_list_bookings`: List bookings. List bookings (reservations) by session, member or status. Needs bookings:read.
- `timetableos_get_booking`: Get booking. Get one booking (reservation): session, member, status and check-in time. Needs bookings:read.
- `timetableos_list_invoices`: List invoices. List invoices by status, kind, membership, member or due date. Read only: no payment or refund. Needs invoices:read.
- `timetableos_get_invoice`: Get invoice. Get one invoice: amount, tax, due date, payment status and failure reason. Read only. Needs invoices:read.
- `timetableos_list_products`: List shop products. List shop products (retail items) with price and stock. Needs products:read.
- `timetableos_get_product`: Get shop product. Get one shop product: name, SKU, price, stock and locations. Needs products:read.

### Changes data (6)

- `timetableos_create_member`: Create member. Create a member (a lead, prospect or active member) in the studio. Writes a record. Needs members:write.
- `timetableos_update_member`: Update member. Change fields of one member: contact details, status, home location or tags. Only the fields you pass change. Needs members:write.
- `timetableos_book_member`: Book member into session. Book a member into a scheduled session, with the front desk rules (capacity, waitlist, blocking flags, entitlement). A visit that would need payment is refused. Needs bookings:write.
- `timetableos_cancel_booking`: Cancel booking. Cancel one booking (reservation), with an optional reason. Cancels the seat for the member. Needs bookings:write.
- `timetableos_record_check_in`: Record check-in. Record a member check-in at the door, kiosk or app. Returns whether the check-in is allowed and why not if it is not. Needs checkins:write.
- `timetableos_capture_lead`: Capture lead. Capture an enquiry as a lead, the same way the studio's website form does. Needs leads:write.

### Your UsefulAPI plan (4)

- `timetableos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `timetableos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TimetableOS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `timetableos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TimetableOS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `timetableos_cancel_subscription`: Cancel the paid plan. Cancel every paid TimetableOS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run timetableos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TimetableOS in Claude or ChatGPT?

Find memberships that are past due. Check the spots left in a class. Book a member into a class. Capture a website enquiry as a lead. See [what you can do](https://usefulapi.io/timetableos/#uses) for the details.

### Is this an official TimetableOS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TimetableOS. The server calls the TimetableOS API with your own TimetableOS access, so it sees only the data that your account can see.

### How do I connect TimetableOS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TimetableOS by UsefulAPI** and the URL `https://timetableos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TimetableOS business API key**. Then turn on **TimetableOS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http timetableos https://timetableos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/timetableos/#connect).

### How do I connect TimetableOS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TimetableOS by UsefulAPI** and the URL `https://timetableos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TimetableOS business API key**. Then install **TimetableOS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TimetableOS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TimetableOS business API key**. See [Before you connect](https://usefulapi.io/timetableos/#setup) for where to find it.

### Do I put my TimetableOS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TimetableOS business API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TimetableOS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TimetableOS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TimetableOS.

### Can the AI change my TimetableOS data?

Yes, if you approve it. 6 of the 23 TimetableOS tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`timetableos_usage_status` is free). They do not change the limits of the TimetableOS API, which still apply. Each subscription covers this TimetableOS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `timetableos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `timetableos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `timetableos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TimetableOS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `timetableos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TimetableOS MCP server page](https://usefulapi.io/timetableos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
