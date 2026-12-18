# AddEvent MCP server

> Read AddEvent calendars, events, RSVPs and subscribers; create and update calendars and events. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AddEvent).

- Server URL: https://addevent.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/addevent/

## Connect AddEvent to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AddEvent by UsefulAPI, URL https://addevent.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AddEvent%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faddevent.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http addevent https://addevent.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install addevent@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AddEvent by UsefulAPI' https://addevent.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add addevent --url https://addevent.usefulapi.io/mcp`, then `codex mcp login addevent`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AddEvent by UsefulAPI, URL https://addevent.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AddEvent by UsefulAPI, URL https://addevent.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://addevent.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AddEvent API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the AddEvent dashboard under **Account settings**. API access needs a paid AddEvent plan. The key gives full access to your account's calendars and events; it is used only to call the AddEvent API on your behalf and is never shown to anyone.

## Example requests

- Which events do I have scheduled next month?
- List all the calendars in my account with their titles.
- Who has RSVP'd so far to my open house event, and what did they answer?
- Show the dates and times of the open house events in my account.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this AddEvent server only.

## Tools (23)

### Read only (13)

- `addevent_list_calendars`: List calendars. List the account's calendars (newest first by default) with id, title, timezone, whether it is the default calendar, landing-page links and counts of events and subscribers.
- `addevent_get_calendar`: Get calendar. One calendar by id: title, timezone, week start, template ids, subscriber and event counts, links, custom data.
- `addevent_list_events`: List events. Search the account's events (newest created first; by start time when a date filter is used): title, start/end, timezone, location, RSVP settings and stats, landing-page links. Filter by calendar, event ids, text, date window or a custom\_data pair.
- `addevent_get_event`: Get event. One event by id (evt-...): all fields incl. description, organizer, reminder, recurring rule, RSVP settings and stats, custom data and share links.
- `addevent_list_rsvp_attendees`: List RSVP attendees. List RSVP attendees (personal data: e-mail addresses and the answers they gave on the RSVP form). Filter by calendar, event or response (going/maybe/not-going). Paged, 20 at most per page: read only what the task needs. IP address and coordinates are removed from the reply.
- `addevent_get_rsvp_attendee`: Get RSVP attendee. One RSVP attendee by id (personal data: e-mail and form answers; IP address and coordinates removed).
- `addevent_list_calendar_subscribers`: List calendar subscribers. List people subscribed to the account's calendars (personal data: the form answers they gave, such as name and e-mail; calendar app type, sync status). Paged, 20 at most per page. IP address and coordinates are removed.
- `addevent_get_calendar_subscriber`: Get calendar subscriber. One calendar subscriber by id (personal data; IP address and coordinates removed).
- `addevent_list_rsvp_forms`: List RSVP forms. The account's RSVP forms (id, name), newest first. Use the id as rsvp\_form\_id on an event.
- `addevent_list_event_templates`: List event landing page templates. The account's event landing page templates (id, name), newest first. Use the id as landing\_page\_template\_id on an event.
- `addevent_list_calendar_templates`: List calendar templates. The account's calendar landing page templates or embeddable calendar templates (id, name), newest first. Use the id as landing\_page\_template\_id / embeddable\_calendar\_template\_id on a calendar.
- `addevent_list_timezones`: List timezones. Timezone names AddEvent supports (use them as the timezone of events and calendars), with current UTC offset. Optional text filter on the name.
- `addevent_build_add_to_calendar_link`: Build Add to Calendar link. Build a public dynamic Add to Calendar link for one event (dynamic.addevent.com/dir/). No AddEvent request is made. Without service the link opens the event page; with service the guest goes to that calendar service, or downloads the event file, to add it. client is the account client ID from the AddEvent dashboard (Account section), not the API key.

### Changes data (6)

- `addevent_create_calendar`: Create calendar. WRITE: creates a new calendar in the AddEvent account (a new, empty calendar; nothing existing is changed and nobody is notified). Needs a title.
- `addevent_update_calendar`: Update calendar. WRITE: changes fields of an existing calendar (only the fields you pass; the rest stay). Title, description and timezone changes show on its landing page and can reach people who subscribe to the calendar feed. Not reversible by this server (no previous values are kept), so read the calendar first.
- `addevent_create_event`: Create event. WRITE: creates a new event on a calendar (the account's default calendar if calendar\_id is omitted). Creates a public event landing page and share links; it does not e-mail anyone, though people subscribed to that calendar's feed will see the event on their next sync. Needs title and datetime\_start.
- `addevent_update_event`: Update event. WRITE: changes fields of an existing event (only the fields you pass; the rest stay). The change goes live on its landing page and share links, and people who subscribed to the calendar or added the event with a live link are updated on their next calendar sync, so a time or location change can notify real people. No previous values are kept: read the event first.
- `addevent_create_rsvp_attendee`: Create RSVP attendee. WRITE: adds ONE RSVP attendee (one e-mail address, personal data) to an event. This server never asks AddEvent to send the confirmation or organizer notification e-mails, but the event's own reminder and follow-up e-mails (if the event has them) will later go to this address, so only add someone who really RSVP'd. The e-mail must be unique per event.
- `addevent_update_rsvp_attendee`: Update RSVP attendee. WRITE: changes ONE RSVP attendee (email, response or form answers; only the fields you pass). The event's reminder and update e-mails go to the e-mail address stored here, so changing it redirects those e-mails to that person. This server never triggers the confirmation or organizer notification e-mails.

### Your UsefulAPI plan (4)

- `addevent_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `addevent_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AddEvent tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `addevent_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AddEvent (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `addevent_cancel_subscription`: Cancel the paid plan. Cancel every paid AddEvent subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run addevent\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AddEvent in Claude or ChatGPT?

List upcoming events and their dates. See who has RSVP'd to an event. Check our calendars and their subscribers. Create or update an event. Create or update a calendar. Add or update an RSVP attendee. See [what you can do](https://usefulapi.io/addevent/#uses) for the details.

### Is this an official AddEvent product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AddEvent. The server calls the AddEvent API with your own AddEvent access, so it sees only the data that your account can see.

### How do I connect AddEvent to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AddEvent by UsefulAPI** and the URL `https://addevent.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AddEvent API key**. Then turn on **AddEvent by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http addevent https://addevent.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/addevent/#connect).

### How do I connect AddEvent to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AddEvent by UsefulAPI** and the URL `https://addevent.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AddEvent API key**. Then install **AddEvent by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AddEvent MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AddEvent API key**. See [Before you connect](https://usefulapi.io/addevent/#setup) for where to find it.

### Do I put my AddEvent key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AddEvent API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AddEvent credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AddEvent API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AddEvent.

### Can the AI change my AddEvent data?

Yes, if you approve it. 6 of the 19 AddEvent tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`addevent_usage_status` is free). They do not change the limits of the AddEvent API, which still apply. Each subscription covers this AddEvent server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `addevent_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `addevent_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `addevent_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AddEvent tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `addevent_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AddEvent MCP server page](https://usefulapi.io/addevent/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
