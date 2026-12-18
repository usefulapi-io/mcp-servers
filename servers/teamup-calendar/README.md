# Teamup Calendar MCP server

> Read and search Teamup Calendar events and sub-calendars; create, update, delete and undo events. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Teamup Calendar).

- Server URL: https://teamup-calendar.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teamup-calendar/

## Connect Teamup Calendar to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Teamup Calendar by UsefulAPI, URL https://teamup-calendar.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Teamup%20Calendar%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteamup-calendar.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teamup-calendar https://teamup-calendar.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teamup-calendar@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Teamup Calendar by UsefulAPI' https://teamup-calendar.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teamup-calendar --url https://teamup-calendar.usefulapi.io/mcp`, then `codex mcp login teamup-calendar`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Teamup Calendar by UsefulAPI, URL https://teamup-calendar.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Teamup Calendar by UsefulAPI, URL https://teamup-calendar.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teamup-calendar.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teamup API key** and **Calendar key or link**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The **API key** is free and personal: request your own at [teamup.com/api-keys/request](https://teamup.com/api-keys/request) (Teamup uses it to know who runs an app, it gives no access to a calendar). The **calendar key** is the last part of a calendar link: open the calendar, go to **Settings → Sharing**, create a link with the permission you want the AI to have (read-only, add only, modify or admin), and paste the link or its key (it starts with `ks`). Both are used only to call the Teamup API on your behalf and are never shown to anyone.

## Example requests

- What is on the shared team calendar this week, day by day?
- Find all events mentioning 'inspection' in the next two months.
- Who is signed up for the Saturday workshop?
- Add a team meeting to the shared calendar next Monday from 10:00 to 11:00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per calendar, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per calendar, 100,000 tool calls / month
- Max: $95/mo · $950/yr per calendar, 1,000,000 tool calls / month

Each paid plan covers this Teamup Calendar server only.

## Tools (20)

### Read only (10)

- `teamup_get_calendar`: Get calendar. The calendar this connection points at: title, timezone and date settings, custom event fields, sub-calendars, the permission of the calendar key in use and the plan's features. Call this first to learn the sub-calendar ids and the timezone. The calendar key itself is never returned.
- `teamup_list_subcalendars`: List sub-calendars. List the sub-calendars (the colored lanes that events belong to, such as people, rooms or resources). A key with admin permission also sees inactive ones.
- `teamup_get_subcalendar`: Get sub-calendar. One sub-calendar by id: name, color, overlap rule, active state and which links may use it.
- `teamup_list_access_keys`: List access keys. List the calendar's access keys (sharing links and user accesses) with name, role, active state and per-sub-calendar permission. Needs a key with admin permission. The secret key values are never returned (they are secrets); use the id and name to tell links apart.
- `teamup_list_events`: List events. List the events in a date range, optionally only on some sub-calendars. Recurring events are expanded: every occurrence in the range is returned with its own id (series id + -rid- + start). Notes come as markdown. Times use the calendar's timezone unless tz is set.
- `teamup_search_events`: Search events. Search events by keyword (2-100 characters, at most 8 search terms) within a date range (default: today only, so always pass the range you mean). Recurring events are expanded. Paged with limit and offset.
- `teamup_get_event`: Get event. One event by id: title, times, sub-calendars, location, who, notes (markdown), recurrence rule, custom fields, signups, comments, attachments (metadata), version, change history and reminders. For a recurring event pass an occurrence id (123-rid-\<unix start\>, from teamup\_list\_events); a bare series id or series\_id can return 404.
- `teamup_list_changed_events`: List changed events. Events created, changed or deleted since a Unix timestamp (at most 30 days back), for syncing. A recurring event comes back once, as its series, not as occurrences. Deleted events carry delete\_dt. Pass the reply's timestamp as since\_timestamp next time so nothing is missed.
- `teamup_utilization_report`: Utilization report. How busy each sub-calendar (room, person, vehicle, resource) is in a date range of at most 366 days, computed here from every event of the range in ONE call: events, booked hours (sum of event lengths), busy hours (time covered by at least one event; overlaps count once, the difference is overlap\_hours = double bookings), all-day events and days, and utilization % = busy hours / open hours when you give open\_hours\_per\_day (and open\_weekdays). Rows per sub-calendar (busiest first, also empty ones), or per weekday, start hour or month (with the 5 busiest sub-calendars). An event counts in full on the day it starts (in the calendar's timezone, or tz); events that started before start\_date are left out; recurring events count per occurrence; an event on several sub-calendars counts on each, once in the total. Teamup: GET /{calendarKey}/configuration and GET /{calendarKey}/events. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `teamup_list_event_signups`: List event signups. The people signed up for an event (name, email, id). Signups must be enabled on the event.

### Changes data (6)

- `teamup_create_event`: Create event. WRITE: create an event. Needs a calendar key with add or modify permission. Give at least subcalendar\_ids, start and end. Not idempotent: a repeated call creates a second event. The reply holds the new event (use its event.id for later calls; read it back with teamup\_get\_event only for history and reminders) and an undo\_id; teamup\_undo\_event\_action removes the event again within one hour.
- `teamup_update_event`: Update event. WRITE: change fields of an event; fields you leave out keep their value (the event is read first and sent back with its version, so a concurrent edit is refused instead of overwritten; an event without a version is not changed). Needs modify permission. For a recurring event pass redit and the occurrence id (123-rid-\<unix start\>, from teamup\_list\_events), also with redit all: Teamup addresses recurring events that way, and a bare series id or series\_id can return 404. Attachments are not touched. The reply holds the event and an undo\_id for one hour (teamup\_undo\_event\_action).
- `teamup_delete_event`: Delete event. WRITE, DESTRUCTIVE: delete an event, or for a recurring event the chosen occurrences. Needs modify permission. Not retried. The reply holds an undo\_id; teamup\_undo\_event\_action restores the event within one hour, after that the deletion is permanent. For a recurring event pass an occurrence id (123-rid-\<unix start\>, from teamup\_list\_events), also to delete the whole series: a bare series id or series\_id can return 404. redit single (the default) deletes that occurrence; redit all deletes the whole series.
- `teamup_undo_event_action`: Undo event change. WRITE: undo a recent event creation, update or deletion with the undo\_id from that call. Works for one hour only and is refused if someone else changed the event since.
- `teamup_create_subcalendar`: Create sub-calendar. WRITE: create a sub-calendar. Needs a calendar key with admin permission, and the plan may limit how many exist. Not idempotent: a repeated call creates a second one.
- `teamup_update_subcalendar`: Update sub-calendar. WRITE: change a sub-calendar's name, color, overlap rule or active state; fields you leave out keep their value. Needs admin permission. Making a sub-calendar inactive hides it from users without admin rights.

### Your UsefulAPI plan (4)

- `teamup_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teamup_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Teamup Calendar tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teamup_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Teamup Calendar (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teamup_cancel_subscription`: Cancel the paid plan. Cancel every paid Teamup Calendar subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teamup\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Teamup Calendar in Claude or ChatGPT?

See what is on the calendar for a date range. Find events that mention a keyword. See who signed up for an event. List sub-calendars for people, rooms or resources. Add an event to the shared calendar. Change or delete an event. See [what you can do](https://usefulapi.io/teamup-calendar/#uses) for the details.

### Is this an official Teamup Calendar product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Teamup Calendar. The server calls the Teamup Calendar API with your own Teamup Calendar access, so it sees only the data that your account can see.

### How do I connect Teamup Calendar to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Teamup Calendar by UsefulAPI** and the URL `https://teamup-calendar.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Teamup API key** and **Calendar key or link**. Then turn on **Teamup Calendar by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teamup-calendar https://teamup-calendar.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teamup-calendar/#connect).

### How do I connect Teamup Calendar to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Teamup Calendar by UsefulAPI** and the URL `https://teamup-calendar.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Teamup API key** and **Calendar key or link**. Then install **Teamup Calendar by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Teamup Calendar MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Teamup API key** and **Calendar key or link**. See [Before you connect](https://usefulapi.io/teamup-calendar/#setup) for where to find them.

### Do I put my Teamup Calendar key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teamup API key** and **Calendar key or link**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Teamup Calendar credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Teamup Calendar API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Teamup Calendar.

### Can the AI change my Teamup Calendar data?

Yes, if you approve it. 6 of the 16 Teamup Calendar tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teamup_usage_status` is free). They do not change the limits of the Teamup Calendar API, which still apply. Each subscription covers this Teamup Calendar server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teamup_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teamup_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teamup_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Teamup Calendar tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teamup_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Teamup Calendar MCP server page](https://usefulapi.io/teamup-calendar/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
