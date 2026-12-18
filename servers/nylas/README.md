# Nylas MCP server

> Read email, calendars, events and contacts, and send email or create events. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nylas).

- Server URL: https://nylas.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nylas/

## Connect Nylas to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nylas by UsefulAPI, URL https://nylas.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nylas%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnylas.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nylas https://nylas.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nylas@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nylas by UsefulAPI' https://nylas.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nylas --url https://nylas.usefulapi.io/mcp`, then `codex mcp login nylas`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nylas by UsefulAPI, URL https://nylas.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nylas by UsefulAPI, URL https://nylas.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nylas.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nylas API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your API key in the Nylas dashboard → **API keys**, and pick the region your Nylas application lives in. A default grant id is optional — you can set one now or pass `grant_id` per call (list connected accounts with `nylas_list_grants`). Your API key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me the emails that I received in my inbox today.
- What meetings do I have on my calendar this week?
- Show the latest emails from jane@acme.example and summarize what she wants.
- Draft an email to jane@acme.example confirming our meeting on Thursday at 2pm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Nylas server only.

## Tools (25)

### Read only (15)

- `nylas_list_grants`: List grants (connected accounts). List the connected accounts (grants) on this Nylas application, each with a grant\_id used to scope other tools. Not grant-scoped.
- `nylas_get_grant`: Get a grant. Get details for a single connected account (grant).
- `nylas_list_messages`: List messages. List email messages for the connected account, with optional filters. Replies with full message bodies are large and get cut off: pass select (e.g. id,thread\_id,subject,from,to,date,snippet,unread,folders) and a limit of about 20 (the default is 10 when no limit is given), then read single messages with nylas\_get\_message. Narrow by date with received\_after / received\_before rather than search\_query\_native: native search runs in the mail provider and can take over a minute on a large mailbox. For Google and Microsoft accounts, search\_query\_native can be combined only with in, limit and page\_token (other filters return HTTP 400).
- `nylas_get_message`: Get a message. Get a single email message by id.
- `nylas_list_folders`: List folders. List mail folders/labels for the connected account.
- `nylas_list_calendars`: List calendars. List calendars for the connected account (each has a calendar\_id used by the events tools).
- `nylas_get_calendar`: Get a calendar. Get a single calendar by id.
- `nylas_list_events`: List events. List calendar events. Requires calendar\_id (sent as a query param).
- `nylas_get_event`: Get an event. Get a single calendar event by id. Requires calendar\_id (sent as a query param).
- `nylas_list_contacts`: List contacts. List contacts for the connected account, with optional email/phone filters.
- `nylas_get_contact`: Get a contact. Get a single contact by id.
- `nylas_list_drafts`: List drafts. List draft emails for the connected account.
- `nylas_list_notetakers`: List notetakers. List Nylas Notetaker bots on the connected account (meetings a bot joined or will join). Default 20 rows. Filter by state, e.g. media\_available. Read a bot's media links with nylas\_get\_notetaker\_media.
- `nylas_get_notetaker`: Get a notetaker. Get one Notetaker bot by id: its meeting link, join time and state.
- `nylas_get_notetaker_media`: Get notetaker media links. Get download links for a Notetaker bot's recording, transcript, summary and action items, when Nylas made them. Links expire 60 minutes after they are generated; the files expire after their ttl.

### Changes data (6)

- `nylas_send_message`: Send an email. SENDS a real email via the connected account. This dispatches an actual message.
- `nylas_create_event`: Create a calendar event. Creates a calendar event (may send invites to participants). Requires calendar\_id (sent as a query param).
- `nylas_create_draft`: Create a draft email. Creates a draft email (does NOT send — safe/additive).
- `nylas_update_event`: Update a calendar event. WRITE: changes a calendar event. Ask the user before calling. Only the fields you pass change. Give start\_time and end\_time together. A reschedule reads the event first: it refuses all-day events and keeps the current time zones unless you pass start\_timezone and end\_timezone. description, when given, must contain the event's meeting URL and dial-in details (PIN, passcode, phone, meeting code) if the event has them, or the call is refused (Nylas clears them otherwise). participants, when given, replaces the whole list. Participants get update emails unless notify\_participants is false (Microsoft rejects false with HTTP 400; iCloud always notifies). Requires calendar\_id.
- `nylas_delete_event`: Delete a calendar event. WRITE: deletes a calendar event. Without confirm: true it only reads the event and returns it as a preview; nothing is deleted. Show the preview to the user and ask before calling with confirm: true. Requires calendar\_id. notify\_participants false is rejected on Microsoft (HTTP 400) and ignored on iCloud, which always notifies. If the event is deleted but its Zoom meeting cleanup fails, the reply still says deleted, with a note. Nylas v3: GET, then DELETE /v3/grants/{grant\_id}/events/{event\_id}.
- `nylas_invite_notetaker`: Invite a notetaker to a meeting. WRITE: sends a Nylas Notetaker bot into a meeting (Google Meet, Microsoft Teams or Zoom). The bot records and transcribes the meeting. By default it posts a recording notice in the meeting chat; a custom announcement from the grant configuration can replace that notice. Without confirm: true it only returns the request; nothing is sent. Ask the user before calling with confirm: true.

### Your UsefulAPI plan (4)

- `nylas_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nylas_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nylas tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nylas_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nylas (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nylas_cancel_subscription`: Cancel the paid plan. Cancel every paid Nylas subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nylas\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nylas in Claude or ChatGPT?

Read and summarize recent emails from a sender. Check what is on your calendar this week. Find a contact by email or phone. Write a draft email and leave it unsent. Send an email or create a calendar event. See [what you can do](https://usefulapi.io/nylas/#uses) for the details.

### Is this an official Nylas product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nylas. The server calls the Nylas API with your own Nylas access, so it sees only the data that your account can see.

### How do I connect Nylas to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nylas by UsefulAPI** and the URL `https://nylas.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nylas API key** and **Region**. Then turn on **Nylas by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nylas https://nylas.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nylas/#connect).

### How do I connect Nylas to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nylas by UsefulAPI** and the URL `https://nylas.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nylas API key** and **Region**. Then install **Nylas by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nylas MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nylas API key** and **Region**. See [Before you connect](https://usefulapi.io/nylas/#setup) for where to find them.

### Do I put my Nylas key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nylas API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nylas credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nylas API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nylas.

### Can the AI change my Nylas data?

Yes, if you approve it. 6 of the 21 Nylas tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nylas_usage_status` is free). They do not change the limits of the Nylas API, which still apply. Each subscription covers this Nylas server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nylas_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nylas_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nylas_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nylas tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nylas_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nylas MCP server page](https://usefulapi.io/nylas/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
