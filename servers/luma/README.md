# Luma MCP server

> Read events, guests, tickets, coupons and contacts; set guest status in Luma. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Luma).

- Server URL: https://luma.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/luma/

## Connect Luma to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Luma by UsefulAPI, URL https://luma.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Luma%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fluma.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http luma https://luma.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install luma@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Luma by UsefulAPI' https://luma.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add luma --url https://luma.usefulapi.io/mcp`, then `codex mcp login luma`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Luma by UsefulAPI, URL https://luma.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Luma by UsefulAPI, URL https://luma.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://luma.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Luma calendar API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it at **luma.com/calendar/manage/api-keys** after you select the calendar. The calendar needs Luma Plus. One key covers one calendar. The key gives full access to that calendar, so keep it private. It is used only to call the API for you, and to derive a private account id.

## Example requests

- Which events on our calendar are coming up in the next 30 days?
- How many guests are approved for Thursday's dinner, and how many are waitlisted?
- Show the event submissions that are waiting for approval.
- Approve guest gst-123 for the workshop without sending them an email.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Luma server only.

## Tools (25)

### Read only (20)

- `luma_get_api_key`: Get the API key details. Return the details of the calendar API key in use: its name, scope, calendar and last-used time. Good first call to confirm the key works.
- `luma_get_calendar`: Get the calendar. Return the calendar that the API key manages: name, slug, launch status and settings.
- `luma_list_calendar_events`: List calendar events. List the events on the calendar, approved by default, with upcoming or past filters and cursor paging. Set status to pending to see submissions waiting for approval.
- `luma_lookup_event`: Look up an event. Find an event by its Luma event\_id or by its lu.ma / luma.com URL.
- `luma_get_event`: Get an event. Return one event's full details, for an event you manage or can see.
- `luma_list_guests`: List guests. List the guests registered for an event, optionally filtered by approval status, with cursor paging.
- `luma_get_guest`: Get a guest. Return one guest's registration, status, tickets and check-in state for an event.
- `luma_list_ticket_types`: List ticket types. List the ticket types of an event. Set include\_hidden to true to add hidden ticket types.
- `luma_get_ticket_type`: Get a ticket type. Return one ticket type by its id.
- `luma_list_event_coupons`: List event coupons. List the discount coupons that apply to one event.
- `luma_list_calendar_coupons`: List calendar coupons. List the discount coupons of the calendar.
- `luma_list_blasts`: List email blasts. List the email blasts sent to the guests of one event.
- `luma_get_blast`: Get an email blast. Return one email blast with its subject, body and send status.
- `luma_list_contacts`: List contacts. Search the calendar's audience by name or email, filter by contact tags or membership status, and sort by activity.
- `luma_list_contact_tags`: List contact tags. List the contact tags defined on the calendar.
- `luma_list_event_tags`: List event tags. List the event tags defined on the calendar.
- `luma_list_calendar_admins`: List calendar admins. List the admins of the calendar.
- `luma_list_membership_tiers`: List membership tiers. List the membership tiers of the calendar.
- `luma_list_webhooks`: List webhooks. List the webhooks registered for the account.
- `luma_search_places`: Search places. Search for a venue or address by text.

### Changes data (1)

- `luma_update_guest_status`: Update a guest's status. Set a guest's status for an event: approved, declined, waitlist or pending\_approval. No email is sent unless send\_email is true.

### Your UsefulAPI plan (4)

- `luma_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `luma_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Luma tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `luma_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Luma (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `luma_cancel_subscription`: Cancel the paid plan. Cancel every paid Luma subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run luma\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Luma in Claude or ChatGPT?

Check upcoming events and their guest counts. Review event submissions waiting for approval. Approve or decline a guest registration. Review email blasts and coupons for an event. Look up an event from its Luma link. See [what you can do](https://usefulapi.io/luma/#uses) for the details.

### Is this an official Luma product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Luma. The server calls the Luma API with your own Luma access, so it sees only the data that your account can see.

### How do I connect Luma to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Luma by UsefulAPI** and the URL `https://luma.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Luma calendar API key**. Then turn on **Luma by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http luma https://luma.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/luma/#connect).

### How do I connect Luma to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Luma by UsefulAPI** and the URL `https://luma.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Luma calendar API key**. Then install **Luma by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Luma MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Luma calendar API key**. See [Before you connect](https://usefulapi.io/luma/#setup) for where to find it.

### Do I put my Luma key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Luma calendar API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Luma credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Luma API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Luma.

### Can the AI change my Luma data?

Yes, if you approve it. 1 of the 21 Luma tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`luma_usage_status` is free). They do not change the limits of the Luma API, which still apply. Each subscription covers this Luma server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `luma_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `luma_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `luma_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Luma tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `luma_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Luma MCP server page](https://usefulapi.io/luma/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
