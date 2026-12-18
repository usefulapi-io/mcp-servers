# Clearooms MCP server

> List desks, rooms and bookings, book a desk and cancel bookings in Clearooms. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clearooms).

- Server URL: https://clearooms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clearooms/

## Connect Clearooms to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clearooms by UsefulAPI, URL https://clearooms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clearooms%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclearooms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clearooms https://clearooms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clearooms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clearooms by UsefulAPI' https://clearooms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clearooms --url https://clearooms.usefulapi.io/mcp`, then `codex mcp login clearooms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clearooms by UsefulAPI, URL https://clearooms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clearooms by UsefulAPI, URL https://clearooms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clearooms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clearooms personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Clearooms → **Settings → APIs** and give it the scopes the tools need (for example read, meetings.read, bookings.view). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which meeting rooms are free tomorrow afternoon at 14:00 to 15:00?
- Show me who has a desk booked on the third floor next Monday.
- List my desk bookings for this week and cancel the one on Friday.
- Give me a bookings report for October for the whole office.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clearooms server only.

## Tools (18)

### Read only (12)

- `clearooms_get_current_user`: Get current user. Get the Clearooms user that owns this API token: name, email, role and office. No scope needed.
- `clearooms_list_offices`: List offices. List the offices this token may access, ordered by display order. Use the office ids with the desk and room tools. Scope: read.
- `clearooms_list_rooms`: List meeting rooms. List meeting rooms in the organisation. Give date and office\_id to include each room's availability for that day. Scope: read.
- `clearooms_get_room`: Get a meeting room. Get one meeting room by id: name, capacity, office and settings. Scope: read.
- `clearooms_check_room_availability`: Check room availability. Check whether a meeting room can be booked at the given times on each date in a range, applying the room's rules. Extra rooms must all be free. Scope: meetings.manage.
- `clearooms_list_meetings`: List meetings. List meetings on one date or across a date range. Dates are whole days in UTC, or in the office's timezone when office\_id is given. Not paginated. Scope: meetings.read.
- `clearooms_list_bookings`: List desk bookings. List desk and parking bookings in the organisation for one day, a date range, or every booking active on a day. Bookings in disabled offices are left out unless the token is an admin's. Clearooms API: GET /bookings.
- `clearooms_get_booking`: Get a booking. Get one desk or parking booking by id, with its times, desk, user and status.
- `clearooms_list_my_bookings`: List my bookings. List the bookings of the user who owns this token. Give date, or a from and to date-time range. Set unconfirmed to list only unconfirmed bookings. Scope: bookings.view.
- `clearooms_list_desks`: List desks. List desks and parking spaces in the organisation. Give office\_id and date to get each desk's availability that day (this turns off search and sorting). Scope: bookings.view.
- `clearooms_check_desk_availability`: Check desk availability. Check whether a desk can be booked on each date from `from` to `to`, using the office's working hours unless start\_time and end\_time are given. Scope: bookings.view.
- `clearooms_get_bookings_report`: Get a bookings report. Get every booking that starts or ends between two dates, for reporting. Both dates may be the same day. Not paginated. Scope: reports.view.

### Changes data (2)

- `clearooms_create_desk_booking`: Book a desk. Book a desk for the token's user, or for another user with user\_id. Give date and end\_date for consecutive days, or dates for specific slots. Clearooms only books dates that pass the availability checks; it returns HTTP 422 when none do. Scope: bookings.create.own (or bookings.create.others).
- `clearooms_cancel_booking`: Cancel a booking. Cancel a desk or parking booking by id, along with any bookings linked to it. Some offices require a cancellation\_reason id. Scope: bookings.create.own (own bookings) or bookings.delete.others.

### Your UsefulAPI plan (4)

- `clearooms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clearooms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clearooms tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clearooms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clearooms (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clearooms_cancel_subscription`: Cancel the paid plan. Cancel every paid Clearooms subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clearooms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clearooms in Claude or ChatGPT?

Find a meeting room available at a set time. See who has a desk on a given day. Review my desk bookings for the week. Book a desk for several days. Cancel a booking when plans change. Build a bookings report for a month. See [what you can do](https://usefulapi.io/clearooms/#uses) for the details.

### Is this an official Clearooms product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clearooms. The server calls the Clearooms API with your own Clearooms access, so it sees only the data that your account can see.

### How do I connect Clearooms to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clearooms by UsefulAPI** and the URL `https://clearooms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Clearooms personal access token**. Then turn on **Clearooms by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clearooms https://clearooms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clearooms/#connect).

### How do I connect Clearooms to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clearooms by UsefulAPI** and the URL `https://clearooms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Clearooms personal access token**. Then install **Clearooms by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clearooms MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Clearooms personal access token**. See [Before you connect](https://usefulapi.io/clearooms/#setup) for where to find it.

### Do I put my Clearooms key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clearooms personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clearooms credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clearooms API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clearooms.

### Can the AI change my Clearooms data?

Yes, if you approve it. 2 of the 14 Clearooms tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clearooms_usage_status` is free). They do not change the limits of the Clearooms API, which still apply. Each subscription covers this Clearooms server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clearooms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clearooms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clearooms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clearooms tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clearooms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clearooms MCP server page](https://usefulapi.io/clearooms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
