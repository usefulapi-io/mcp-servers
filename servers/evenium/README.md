# Evenium MCP server

> Read Evenium events, guests, contacts and hotels; register guests and update contacts and statuses. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Evenium).

- Server URL: https://evenium.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/evenium/

## Connect Evenium to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Evenium by UsefulAPI, URL https://evenium.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Evenium%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fevenium.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http evenium https://evenium.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install evenium@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Evenium by UsefulAPI' https://evenium.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add evenium --url https://evenium.usefulapi.io/mcp`, then `codex mcp login evenium`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Evenium by UsefulAPI, URL https://evenium.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Evenium by UsefulAPI, URL https://evenium.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://evenium.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Evenium platform** and **Evenium API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your Evenium profile: **My account → API key** (Facility accounts on evenium.com), or **Profile → API key** on the evenium.net platform. The key acts with your account's rights. Your key is used only to call the Evenium API on your behalf; it is never shown to anyone.

## Example requests

- List my upcoming Evenium events.
- Who has not answered the invitation to event 12458?
- Confirm guest 1102365 at event 12458.
- Mark guest 1102365 as present at event 12458.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Evenium server only.

## Tools (23)

### Read only (14)

- `evenium_list_events`: List events. List the events of the Evenium account, with id, title, dates, status and creation date. Filter by title (partial match), status and start/end/creation dates. Use an event id with the guest and session tools. GET /events. Date filters: RFC 3339 date or date-time, UTC preferred, e.g. 2026-10-01Z or 2026-10-01T09:00:00Z (without a timezone Evenium uses Central European Time).
- `evenium_get_event`: Get event. One event by id: title, description, dates, status, site path and its fields (type, your external id, ...).
- `evenium_list_guests`: List guests. List the guests (invited contacts) of an event with name, email, company, registration status (e.g. CONFIRMED, DECLINED, UNANSWERED), category and fields. Filter by status, name, email, company or last update.
- `evenium_get_guest`: Get guest. One guest of an event, by contact id or by guest code: name, email, status, category and fields (event-only fields flagged). Optionally include REGISTRATION (registrations to sessions), PRESENCE and SIGNATURE data.
- `evenium_get_guest_status`: Get guest status. The registration status of one guest at an event (e.g. CONFIRMED, DECLINED, CANCELED).
- `evenium_get_guest_post_status`: Get guest attendance. The attendance (post) status of one guest after the event: UNKNOWN, NO\_SHOW or PRESENT.
- `evenium_get_guest_accommodations`: Get guest accommodations. The hotel room bookings of one guest at an event: room id, check-in and check-out dates, status. Not available on the evenium.net platform.
- `evenium_list_hotels`: List hotels. The hotels of an event with name, group, stars, contact details and, if asked, full location and rooms. Not available on the evenium.net platform.
- `evenium_list_contacts`: List contacts. List the contacts of the address book (id, your custom id, name, email, company and fields). Filter by name, email, company or last update.
- `evenium_get_contact`: Get contact. One contact by Evenium id or `ext:<customId>`: name, gender, email, company and fields.
- `evenium_get_contact_events`: Get contact events. The events a contact is invited to, with the contact's registration (status, post status, category) in each. Filter by event start, end or creation date. GET /contacts/{contactId}/events. Date filters: RFC 3339 date or date-time, UTC preferred, e.g. 2026-10-01Z or 2026-10-01T09:00:00Z (without a timezone Evenium uses Central European Time).
- `evenium_list_event_parts`: List event sessions. List the event parts (sessions, workshops, activities) of an event with title, dates, nature, code and location. Filter by title and start/end/update dates. GET /events/{eventId}/eventParts. Date filters: RFC 3339 date or date-time, UTC preferred, e.g. 2026-10-01Z or 2026-10-01T09:00:00Z (without a timezone Evenium uses Central European Time).
- `evenium_get_event_part`: Get event session. One event part (session) by id: title, dates, nature, code, location and fields.
- `evenium_list_event_part_registrations`: List session registrations. The registrations to one session: contact id, status, attendance, category and dates. With include\_deleted, deleted registrations are returned too (status DELETED).

### Changes data (5)

- `evenium_create_guest`: Create guest. WRITE: invite a person to an event. Either invite an existing contact (contact\_id) or create a guest from scratch (first\_name, last\_name, email, ...), which may also create a new contact. The optional status sets the registration status (the invitation emails of the event may follow Evenium's own rules).
- `evenium_update_guest_status`: Update guest status. WRITE: set the registration status of a guest at an event (e.g. CONFIRMED, DECLINED, CANCELED). Can trigger Evenium's own workflows for that status. Read the current value first with evenium\_get\_guest\_status.
- `evenium_update_guest_post_status`: Update guest attendance. WRITE: set the attendance (post) status of a guest: PRESENT, NO\_SHOW or UNKNOWN (for example after check-in).
- `evenium_create_contact`: Create contact. WRITE: add a contact to the address book (name, email, company, optional custom id and fields). Does not invite them to an event (use evenium\_create\_guest). May create a duplicate of an existing person: search with evenium\_list\_contacts first.
- `evenium_update_contact`: Update contact. WRITE: change a contact's email, company or fields (only what you pass is sent). The change applies to the contact everywhere, including its guest records.

### Your UsefulAPI plan (4)

- `evenium_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `evenium_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Evenium tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `evenium_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Evenium (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `evenium_cancel_subscription`: Cancel the paid plan. Cancel every paid Evenium subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run evenium\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Evenium in Claude or ChatGPT?

See who has not answered an invitation. Update a guest's status after an email reply. Mark attendance after the event. Invite people to an event. Review a session's registrations. Check hotel bookings for guests. See [what you can do](https://usefulapi.io/evenium/#uses) for the details.

### Is this an official Evenium product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Evenium. The server calls the Evenium API with your own Evenium access, so it sees only the data that your account can see.

### How do I connect Evenium to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Evenium by UsefulAPI** and the URL `https://evenium.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Evenium platform** and **Evenium API key**. Then turn on **Evenium by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http evenium https://evenium.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/evenium/#connect).

### How do I connect Evenium to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Evenium by UsefulAPI** and the URL `https://evenium.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Evenium platform** and **Evenium API key**. Then install **Evenium by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Evenium MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Evenium platform** and **Evenium API key**. See [Before you connect](https://usefulapi.io/evenium/#setup) for where to find them.

### Do I put my Evenium key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Evenium platform** and **Evenium API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Evenium credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Evenium API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Evenium.

### Can the AI change my Evenium data?

Yes, if you approve it. 5 of the 19 Evenium tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`evenium_usage_status` is free). They do not change the limits of the Evenium API, which still apply. Each subscription covers this Evenium server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `evenium_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `evenium_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `evenium_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Evenium tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `evenium_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Evenium MCP server page](https://usefulapi.io/evenium/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
