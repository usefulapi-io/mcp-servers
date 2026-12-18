# Eventee MCP server

> Read an Eventee event's program, participants and reviews; create sessions, speakers; invite. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Eventee).

- Server URL: https://eventee.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/eventee/

## Connect Eventee to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Eventee by UsefulAPI, URL https://eventee.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Eventee%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feventee.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http eventee https://eventee.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install eventee@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Eventee by UsefulAPI' https://eventee.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add eventee --url https://eventee.usefulapi.io/mcp`, then `codex mcp login eventee`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Eventee by UsefulAPI, URL https://eventee.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Eventee by UsefulAPI, URL https://eventee.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://eventee.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Eventee event API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Eventee admin, in the **settings of the event** (API access is part of selected plans). Every event has its own token, so connect one event at a time; generating a new token invalidates the old one. The token can read and change that event: it is used only to call the Eventee API on your behalf and is never shown to anyone.

## Example requests

- Show me the program for the second day of the conference.
- Which sessions got the best ratings, and what did people comment on the lowest-rated ones?
- Who has registered but is still pending, and who has not checked in yet?
- Add a workshop on Friday 14:00-15:30 in the Main Hall with 30 seats.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Eventee server only.

## Tools (22)

### Read only (6)

- `eventee_get_program`: Get event program. The whole program of the event the API token belongs to: halls, event days, sessions (`lectures`, type 0), workshops (type 1, with capacity and bookings), breaks (`pauses`), speakers and labels (`tracks`). Use it to read back ids (hall\_id, speaker ids, label ids, session ids) before changing anything. Replies are compact: long texts are clipped (description\_max), each part is paged (limit/offset, `more` maps each part with further rows to the offset to continue from; the reply is cut to a size budget, so for big events read one part at a time with `parts`) and `parts` selects what to read. Times are in the event's time zone.
- `eventee_list_participants`: List participants. Participants of the event (attendees, speakers, moderators, admins) with role, group, tickets, check-in time and registration time. `role`: a = admin, m = moderator, l = speaker, e = attendee. `checked_at` is null until checked in. Anonymous participants and deleted accounts have a placeholder email without '@'. The personal app link of each participant is not returned. Filters apply after the full list is read; use limit/offset for large events.
- `eventee_list_registrations`: List registrations. Registrations of the event (people who registered or were pre-registered) with status (pending / confirmed / declined), group, contact details and registration-form answers. Filters apply after the full list is read; use limit/offset for large events.
- `eventee_list_groups`: List attendee groups. Attendee groups of the event with the app features enabled for each (agenda, questions, polling, networking, ratings, ...), the ticket names that put people into the group automatically, and which group is the default. Use the ids as group\_id when inviting or registering people.
- `eventee_list_reviews`: List session reviews. Session ratings left by attendees (1-5 stars with optional comment), each with the rated session, plus a per-session summary (count and average stars; the 50 most reviewed sessions, `summary_truncated` says if more exist: use session\_id for a specific one). Filters apply after the full list is read.
- `eventee_list_partners`: List partners. Partners (sponsors and exhibitors) of the event with company details, contact data, code and page sections.

### Changes data (12)

- `eventee_create_session`: Create session. WRITE: add a session (lecture or workshop) to the event program. It appears in the event app for attendees. The event day is taken from `start` and created if missing. The hall, speakers and labels must already exist (create them first and pass their ids).
- `eventee_update_session`: Update session. WRITE: replace a session (full update, not a patch). Eventee RESETS what is omitted: speakers, labels, type, capacity and the Q&A / moderation / polling switches, so `type`, `speaker_ids`, `label_ids`, `capacity`, `discussion`, `moderating` and `polling` are required here; read the session first with eventee\_get\_program and pass its current values (an empty list removes all). The hall and live stream are kept when omitted. `start` must fall on an existing day of the event.
- `eventee_delete_session`: Delete session. WRITE, IRREVERSIBLE: delete a session (lecture or workshop) together with its questions, polls, workshop bookings and ratings. Needs confirm: true (without it: a preview, nothing deleted).
- `eventee_create_hall`: Create hall. WRITE: add a hall (room, stage or virtual space) to the event. Use the returned id as hall\_id for sessions.
- `eventee_create_break`: Create break. WRITE: add a break (coffee, lunch...) to the event program on the day of `start` (created if missing).
- `eventee_create_label`: Create label. WRITE: add a label (track) for sessions, with a colour. Use the returned id in label\_ids of a session.
- `eventee_create_speaker`: Create speaker. WRITE: add a speaker profile to the event (shown in the event app). Use the returned id in speaker\_ids of a session. The photo, if given, is downloaded by Eventee from the URL.
- `eventee_invite_attendees`: Invite attendees. WRITE: add up to 100 people to the event as attendees, optionally with a group and tickets. People who already have an Eventee account are added directly; others get a profile that links when they sign up with the same email. With send\_email=true Eventee SENDS AN INVITATION EMAIL to every person listed (default false: no email); sending needs confirm: true (without it: a preview, nothing sent or added). Invalid entries and the event's admins/moderators are skipped silently by Eventee, so re-read eventee\_list\_participants to confirm. The first 25 are processed immediately, the rest in the background. Tickets replace the person's existing tickets.
- `eventee_register_people`: Pre-register people. WRITE: pre-register up to 100 people for the event (an existing registration with the same email is updated, not duplicated). With send\_email=true Eventee SENDS A REGISTRATION EMAIL to every person listed (default false: no email); sending needs confirm: true (without it: a preview, nothing sent or registered). Invalid entries are skipped silently by Eventee, so re-read eventee\_list\_registrations to confirm.
- `eventee_check_in_attendee`: Check in attendee. WRITE: check a participant in at the event (sets checked\_at to now) or undo the check-in. Use the participant `id` from eventee\_list\_participants. Fails if the person is not a participant of the event.
- `eventee_remove_attendee`: Remove attendee. WRITE, IRREVERSIBLE: remove the person with this email from the event: their participation, invitation and tickets for this event are deleted (their Eventee account is not). Eventee reports success even when nobody had that email. Needs confirm: true (without it: a preview, nothing removed).
- `eventee_remove_registration`: Remove registration. WRITE, IRREVERSIBLE: delete the registration with this email. Eventee reports success even when no such registration exists. Needs confirm: true (without it: a preview, nothing deleted).

### Your UsefulAPI plan (4)

- `eventee_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `eventee_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Eventee tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `eventee_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Eventee (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `eventee_cancel_subscription`: Cancel the paid plan. Cancel every paid Eventee subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run eventee\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Eventee in Claude or ChatGPT?

Review the event program. See who registered and who has checked in. Read session ratings and comments. Add a session and create its hall, speaker or label. Invite or pre-register people for the event. Check in an attendee or undo a check-in. See [what you can do](https://usefulapi.io/eventee/#uses) for the details.

### Is this an official Eventee product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Eventee. The server calls the Eventee API with your own Eventee access, so it sees only the data that your account can see.

### How do I connect Eventee to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Eventee by UsefulAPI** and the URL `https://eventee.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Eventee event API token**. Then turn on **Eventee by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http eventee https://eventee.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/eventee/#connect).

### How do I connect Eventee to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Eventee by UsefulAPI** and the URL `https://eventee.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Eventee event API token**. Then install **Eventee by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Eventee MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Eventee event API token**. See [Before you connect](https://usefulapi.io/eventee/#setup) for where to find it.

### Do I put my Eventee key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Eventee event API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Eventee credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Eventee API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Eventee.

### Can the AI change my Eventee data?

Yes, if you approve it. 12 of the 18 Eventee tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`eventee_usage_status` is free). They do not change the limits of the Eventee API, which still apply. Each subscription covers this Eventee server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `eventee_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `eventee_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `eventee_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Eventee tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `eventee_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Eventee MCP server page](https://usefulapi.io/eventee/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
