# Zoho Bookings MCP server

> Read services, staff and open slots; book, reschedule or cancel appointments in Zoho Bookings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zoho Bookings).

- Server URL: https://zoho-bookings.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zoho-bookings/

## Connect Zoho Bookings to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zoho Bookings by UsefulAPI, URL https://zoho-bookings.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zoho%20Bookings%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzoho-bookings.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zoho-bookings https://zoho-bookings.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zoho-bookings@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zoho Bookings by UsefulAPI' https://zoho-bookings.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zoho-bookings --url https://zoho-bookings.usefulapi.io/mcp`, then `codex mcp login zoho-bookings`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zoho Bookings by UsefulAPI, URL https://zoho-bookings.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zoho Bookings by UsefulAPI, URL https://zoho-bookings.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zoho-bookings.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Zoho data centre**, then sign in with your Zoho Bookings account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Pick the region where your Zoho account is hosted: the United States, the European Union, India, Australia, Japan, Canada or Saudi Arabia. This server reads your workspaces, services, staff and bookings, and can book, reschedule and cancel appointments when you ask it to. It can do only what your Zoho user may do in Bookings. You can revoke access any time in Zoho → Settings → Connected apps.

## Example requests

- Which services can I book in our workspace?
- What free slots does the consultation service have on 30-Apr-2026?
- Book a 30-minute call for Anna Novak on 2 December at 10:00 with our advisor.
- Cancel booking #AN-00014 and tell me the customer's name.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zoho Bookings server only.

## Tools (12)

### Read only (5)

- `zohobookings_list_workspaces`: List workspaces. List the Bookings workspaces this sign-in can see, or one workspace by id. Start here to get the workspace\_id that the services and staff calls need.
- `zohobookings_list_services`: List services. List the bookable services in a workspace (name, duration, price, currency, service type, assigned staff, embed URL). Use a service id for the availability and booking calls.
- `zohobookings_list_staff`: List staff. List the staff members of a workspace (name, email, phone, assigned services). Staff ids feed the availability and booking calls.
- `zohobookings_get_availability`: Get available slots. List the free start times (24-hour, in the workspace time zone) for one service on one day, for one staff member, group or resource. Pass exactly one of staff\_id, group\_id or resource\_id.
- `zohobookings_get_appointment`: Get an appointment. Get one booking: service, staff, start time, time zone, customer name and contact, cost paid, status (upcoming, completed, cancelled, no-show) and the summary URL.

### Changes data (3)

- `zohobookings_book_appointment`: Book an appointment. Create a booking for a customer. It saves the booking in Zoho Bookings and can send the customer and staff their usual notifications. Check the free slots first. Pass staff\_id, group\_id or resource\_id.
- `zohobookings_reschedule_appointment`: Reschedule an appointment. Move an existing booking to a new start time, or to another staff member or staff group at that time. Changes the booking the customer sees.
- `zohobookings_update_appointment_status`: Cancel or change booking status. Set a booking's status: cancel it, mark it completed, or mark the customer a no-show. Cancelling is final in Zoho Bookings.

### Your UsefulAPI plan (4)

- `zohobookings_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zohobookings_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zoho Bookings tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zohobookings_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zoho Bookings (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zohobookings_cancel_subscription`: Cancel the paid plan. Cancel every paid Zoho Bookings subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zohobookings\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zoho Bookings in Claude or ChatGPT?

List the services and staff of a workspace. Find open slots for a service on one day. Read the details of one appointment. Book an appointment for a customer. Move or cancel an appointment. See [what you can do](https://usefulapi.io/zoho-bookings/#uses) for the details.

### Is this an official Zoho Bookings product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zoho Bookings. The server calls the Zoho Bookings API with your own Zoho Bookings access, so it sees only the data that your account can see.

### How do I connect Zoho Bookings to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zoho Bookings by UsefulAPI** and the URL `https://zoho-bookings.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zoho data centre**, then sign in to **Zoho Bookings** and approve the access. Then turn on **Zoho Bookings by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zoho-bookings https://zoho-bookings.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zoho-bookings/#connect).

### How do I connect Zoho Bookings to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zoho Bookings by UsefulAPI** and the URL `https://zoho-bookings.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zoho data centre**, then sign in to **Zoho Bookings** and approve the access. Then install **Zoho Bookings by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zoho Bookings MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Zoho Bookings account. You sign in to Zoho Bookings and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Zoho data centre**, then sign in with your Zoho Bookings account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zoho Bookings credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zoho Bookings API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Zoho Bookings at any time.

### Can the AI change my Zoho Bookings data?

Yes, if you approve it. 3 of the 8 Zoho Bookings tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zohobookings_usage_status` is free). They do not change the limits of the Zoho Bookings API, which still apply. Each subscription covers this Zoho Bookings server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zohobookings_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zohobookings_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zohobookings_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zoho Bookings tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zohobookings_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zoho Bookings MCP server page](https://usefulapi.io/zoho-bookings/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
