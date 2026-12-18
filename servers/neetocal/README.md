# NeetoCal MCP server

> Read bookings, slots, payments and team; reschedule or cancel bookings in NeetoCal. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NeetoCal).

- Server URL: https://neetocal.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/neetocal/

## Connect NeetoCal to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NeetoCal by UsefulAPI, URL https://neetocal.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NeetoCal%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fneetocal.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http neetocal https://neetocal.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install neetocal@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NeetoCal by UsefulAPI' https://neetocal.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add neetocal --url https://neetocal.usefulapi.io/mcp`, then `codex mcp login neetocal`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NeetoCal by UsefulAPI, URL https://neetocal.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NeetoCal by UsefulAPI, URL https://neetocal.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://neetocal.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NeetoCal workspace subdomain** and **NeetoCal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in NeetoCal → **Admin panel → API keys** (type General). Your key is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- Which of my NeetoCal bookings are still unconfirmed for this week?
- Show the free slots on my 30-minute discovery call for next Tuesday in Europe/Prague.
- List payments from last month and show which ones were refunded.
- Reschedule the booking for the Acme review to Friday at 2:00 PM.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this NeetoCal server only.

## Tools (15)

### Read only (10)

- `neetocal_list_scheduling_links`: List scheduling links. List the workspace's scheduling links (meeting types with their booking pages): name, type, host and status. Start here to find a meeting\_sid.
- `neetocal_get_scheduling_link`: Get a scheduling link. Get one scheduling link by meeting\_sid: its settings, hosts, booking rules and status.
- `neetocal_list_meeting_durations`: List meeting durations. List the duration options of a scheduling link. Use a duration value when you ask for slots.
- `neetocal_list_available_slots`: List available slots. List the open booking slots of a scheduling link for one month, in the given time zone. Pass day to narrow to one date.
- `neetocal_list_bookings`: List bookings. List bookings in the workspace. Filter by client email, host email, booking type or parent booking. Results are paged.
- `neetocal_get_booking`: Get a booking. Get one booking by booking\_sid: client, host, slot time, status, payment and meeting outcome.
- `neetocal_list_payments`: List payments. List payments for bookings and package purchases, newest first, optionally in a time range. Use it for payment reports.
- `neetocal_list_team_members`: List team members. List the team members (hosts) of the workspace. Filter by email.
- `neetocal_list_availabilities`: List availabilities. List the weekly availabilities and date overrides of one or more team members, by email.
- `neetocal_list_holidays`: List holidays. List the workspace holidays. On a holiday no host can be booked for the whole day, unless the availability has a date override.

### Changes data (1)

- `neetocal_update_booking`: Update a booking. Change one booking by booking\_sid. Set status to cancelled, approved or rejected; or reschedule it with slot\_date and slot\_start\_time. Cancelling or rejecting changes what the client sees.

### Your UsefulAPI plan (4)

- `neetocal_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `neetocal_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NeetoCal tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `neetocal_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NeetoCal (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `neetocal_cancel_subscription`: Cancel the paid plan. Cancel every paid NeetoCal subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run neetocal\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NeetoCal in Claude or ChatGPT?

Review upcoming bookings. Check open slots for a meeting type. Read payments for a period. Check team members and holidays. Reschedule or cancel a booking. See [what you can do](https://usefulapi.io/neetocal/#uses) for the details.

### Is this an official NeetoCal product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NeetoCal. The server calls the NeetoCal API with your own NeetoCal access, so it sees only the data that your account can see.

### How do I connect NeetoCal to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NeetoCal by UsefulAPI** and the URL `https://neetocal.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **NeetoCal workspace subdomain** and **NeetoCal API key**. Then turn on **NeetoCal by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http neetocal https://neetocal.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/neetocal/#connect).

### How do I connect NeetoCal to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NeetoCal by UsefulAPI** and the URL `https://neetocal.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **NeetoCal workspace subdomain** and **NeetoCal API key**. Then install **NeetoCal by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NeetoCal MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **NeetoCal workspace subdomain** and **NeetoCal API key**. See [Before you connect](https://usefulapi.io/neetocal/#setup) for where to find them.

### Do I put my NeetoCal key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NeetoCal workspace subdomain** and **NeetoCal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NeetoCal credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NeetoCal API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NeetoCal.

### Can the AI change my NeetoCal data?

Yes, if you approve it. 1 of the 11 NeetoCal tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`neetocal_usage_status` is free). They do not change the limits of the NeetoCal API, which still apply. Each subscription covers this NeetoCal server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `neetocal_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `neetocal_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `neetocal_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NeetoCal tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `neetocal_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NeetoCal MCP server page](https://usefulapi.io/neetocal/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
