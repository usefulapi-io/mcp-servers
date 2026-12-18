# Calendly MCP server

> List meetings, invitees and open times; cancel meetings and create scheduling links in Calendly. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Calendly).

- Server URL: https://calendly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/calendly/

## Connect Calendly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Calendly by UsefulAPI, URL https://calendly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Calendly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcalendly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http calendly https://calendly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install calendly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Calendly by UsefulAPI' https://calendly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add calendly --url https://calendly.usefulapi.io/mcp`, then `codex mcp login calendly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Calendly by UsefulAPI, URL https://calendly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Calendly by UsefulAPI, URL https://calendly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://calendly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Calendly account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your event types, availability, scheduled meetings and invitees, and can cancel a meeting or create a single-use scheduling link when you ask it to. You can revoke access any time in your Calendly account settings.

## Example requests

- What meetings do I have booked for next week?
- Who is invited to my 3pm call today, and have they answered the booking questions?
- Which times are free for my 30 minute discovery call on Tuesday?
- Create a single-use scheduling link for my 30 minute call.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Calendly server only.

## Tools (16)

### Read only (10)

- `calendly_get_current_user`: Get the current user. Return the signed-in Calendly user: name, email, timezone, scheduling URL and current organization URI. Call this first to get the user URI that other tools need.
- `calendly_list_organization_memberships`: List organization memberships. List the members of an organization, with their roles. Filter by organization, user or email. Calendly API: GET /organization\_memberships. Needs the organizations:read scope.
- `calendly_list_event_types`: List event types. List the event types (meeting templates such as '30 min call') of a user or organization, with their durations, URLs and active state. Calendly API: GET /event\_types. Needs the event\_types:read scope.
- `calendly_get_event_type`: Get an event type. Return one event type: name, duration, kind, scheduling URL and location settings. Calendly API: GET /event\_types/{uuid}. Needs the event\_types:read scope.
- `calendly_list_event_type_available_times`: List available times for an event type. List the bookable start times of an event type between two timestamps. The range can be at most 31 days. Calendly API: GET /event\_type\_available\_times. Needs the event\_types:read scope.
- `calendly_list_user_availability_schedules`: List availability schedules. List the weekly availability schedules of a user (working hours and time zone). Calendly API: GET /user\_availability\_schedules. Needs the availability:read scope.
- `calendly_list_user_busy_times`: List busy times for a user. List the calendar events that block a user between two timestamps. The range can be at most 7 days. Calendly API: GET /user\_busy\_times. Needs the availability:read scope.
- `calendly_list_scheduled_events`: List scheduled events. List meetings booked for a user or organization, filtered by status and time range. Calendly API: GET /scheduled\_events. Needs the scheduled\_events:read scope.
- `calendly_get_scheduled_event`: Get a scheduled event. Return one booked meeting: start and end time, event type, location, status and cancellation details. Calendly API: GET /scheduled\_events/{uuid}. Needs the scheduled\_events:read scope.
- `calendly_list_event_invitees`: List invitees of a scheduled event. List the people invited to one booked meeting: name, email, status and answers to booking questions. Calendly API: GET /scheduled\_events/{uuid}/invitees. Needs the scheduled\_events:read scope.

### Changes data (2)

- `calendly_cancel_scheduled_event`: Cancel a scheduled event. Cancel a booked meeting. Calendly notifies the invitees. This cannot be undone from this tool. Call it only when the user asks to cancel that meeting. Calendly API: POST /scheduled\_events/{uuid}/cancellation. Needs the scheduled\_events:write scope.
- `calendly_create_scheduling_link`: Create a single-use scheduling link. Create a single-use booking link for one event type. Anyone who opens the link can book one meeting. Calendly API: POST /scheduling\_links. Needs the scheduling\_links:write scope.

### Your UsefulAPI plan (4)

- `calendly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `calendly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Calendly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `calendly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Calendly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `calendly_cancel_subscription`: Cancel the paid plan. Cancel every paid Calendly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run calendly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Calendly in Claude or ChatGPT?

Review the meetings booked for next week. See who is invited to a meeting. Find open times for an event type. Cancel a booked meeting. Create a single-use scheduling link. See [what you can do](https://usefulapi.io/calendly/#uses) for the details.

### Is this an official Calendly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Calendly. The server calls the Calendly API with your own Calendly access, so it sees only the data that your account can see.

### How do I connect Calendly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Calendly by UsefulAPI** and the URL `https://calendly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Calendly** login page: sign in and approve the access. Then turn on **Calendly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http calendly https://calendly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/calendly/#connect).

### How do I connect Calendly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Calendly by UsefulAPI** and the URL `https://calendly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Calendly** login page: sign in and approve the access. Then install **Calendly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Calendly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Calendly account. You sign in to Calendly and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Calendly account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Calendly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Calendly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Calendly at any time.

### Can the AI change my Calendly data?

Yes, if you approve it. 2 of the 12 Calendly tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`calendly_usage_status` is free). They do not change the limits of the Calendly API, which still apply. Each subscription covers this Calendly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `calendly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `calendly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `calendly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Calendly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `calendly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Calendly MCP server page](https://usefulapi.io/calendly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
