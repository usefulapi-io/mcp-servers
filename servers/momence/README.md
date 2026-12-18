# Momence MCP server

> Look up Momence members, class schedules, bookings and memberships, and handle front-desk actions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Momence).

- Server URL: https://momence.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/momence/

## Connect Momence to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Momence by UsefulAPI, URL https://momence.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Momence%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmomence.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http momence https://momence.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install momence@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Momence by UsefulAPI' https://momence.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add momence --url https://momence.usefulapi.io/mcp`, then `codex mcp login momence`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Momence by UsefulAPI, URL https://momence.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Momence by UsefulAPI, URL https://momence.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://momence.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API client id**, **API client secret**, **Staff email** and **Staff password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your client id, client secret, email and password are stored **encrypted** in this connection's authorization grant and used **only** to sign in to Momence and call the Momence API on your behalf. They are never shown to anyone; the client id and email are also hashed into a private account id for usage metering.

## Example requests

- Who is booked into this evening's class?
- What classes are on the schedule this week and how full are they?
- Which memberships does Jane Smith have, and when do they end?
- Check Jane Smith in for this morning's class.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Momence server only.

## Tools (27)

### Read only (16)

- `momence_get_current_user`: Get the logged-in user. Return the staff user the API is acting as (userId, email, name). A cheap way to confirm the credentials work.
- `momence_list_members`: List members. List or search the studio's customers (members), with visit counts, custom fields and tags. Search by name, email or phone with `query`; use filterPreset=with-active-membership for current members.
- `momence_get_member`: Get one member. Fetch one customer by id: contact details, first/last seen, visit counts, custom fields and tags.
- `momence_list_member_session_bookings`: List a member's class bookings. List the class/session bookings of one member, with the session details and check-in state.
- `momence_list_member_appointments`: List a member's appointments. List the appointment reservations (1:1 services) of one member.
- `momence_list_member_notes`: List a member's notes. List the staff notes (regular and SOAP) recorded on one member.
- `momence_list_member_memberships`: List a member's active memberships. List one member's active subscriptions and class packs (bought memberships): type, dates, credits left, usage limits and freeze state.
- `momence_list_sessions`: List sessions (classes). List the studio's scheduled sessions — classes, events, courses — with time, teacher, location, capacity and booking count. Filter by date window, type, teacher or location.
- `momence_get_session`: Get one session. Fetch one session's detail: times, capacity and booking count, waitlist capacity and count, teachers, location, online stream details and tags.
- `momence_list_session_bookings`: List a session's bookings (roster). List who is booked into one session — the class roster — with each booking's id, member, check-in state and recurring-booking id.
- `momence_list_appointments`: List appointment reservations. List all appointment reservations across the studio (service, teacher, time, price, paid state, attendees).
- `momence_list_memberships`: List membership plans. List the membership plans the studio sells (subscriptions, class packs, money packs): pricing, duration, credits, usage limits, trial and intro-offer flags. Optionally only plans usable for a given session or appointment.
- `momence_list_tags`: List customer tags. List the customer tags defined for the studio (ids for momence\_set\_member\_tag).
- `momence_list_customer_leads`: List customer leads. List the studio's sales leads, open and converted (a non-null memberId means converted). Filter by search text, lead source or pipeline stage; resolve the ids with momence\_list\_lead\_sources / momence\_list\_lead\_stages.
- `momence_list_lead_sources`: List lead sources. List lead sources (resolves the sourceId on customer leads).
- `momence_list_lead_stages`: List lead stages. List lead pipeline stages (resolves the stageId on customer leads).

### Changes data (7)

- `momence_create_member`: Add a member. Add a new customer to the studio. Returns the new memberId.
- `momence_update_member`: Update a member's name, email or phone. Correct a customer's contact details. Give firstName+lastName together to rename, and/or email, and/or phoneNumber; each is a separate Momence call (PUT /api/v2/host/members/{memberId}/name, /email, /phone-number) and they run in that order, stopping at the first failure.
- `momence_set_member_tag`: Tag or untag a member. Assign a customer tag to a member (assigned=true) or remove it (assigned=false). Fully reversible. Tag ids come from momence\_list\_tags. Momence: POST / DELETE /api/v2/host/members/{memberId}/tags/{tagId}.
- `momence_book_member_free`: Book a member into a session for free. Add a member to a session at no charge (a comp booking), optionally as a recurring booking for every occurrence of a recurring class. Returns the sessionBookingId. Undo with momence\_cancel\_session\_booking.
- `momence_add_member_to_waitlist`: Add a member to a session waitlist. Put a member on a session's waitlist. If a spot opens and they are booked from the waitlist, Momence uses the best matching bought membership unless you name specific ones in useBoughtMembershipIds. Returns the waitlistBookingId.
- `momence_set_booking_check_in`: Check a booking in or out. Mark a session booking as checked in (checkedIn=true) or undo the check-in (checkedIn=false). Booking ids come from momence\_list\_session\_bookings. Momence: POST / DELETE /api/v2/host/session-bookings/{bookingId}/check-in.
- `momence_cancel_session_booking`: Cancel one session booking. Cancel a SINGLE session booking (not a recurring series). By default: NO refund, NOT treated as a late cancellation (no penalty), and the member IS notified. Set refund=true only to return the member's payment or credit; isLateCancellation=true applies the studio's late-cancel policy. Not undoable except by re-booking.

### Your UsefulAPI plan (4)

- `momence_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `momence_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Momence tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `momence_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Momence (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `momence_cancel_subscription`: Cancel the paid plan. Cancel every paid Momence subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run momence\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Momence in Claude or ChatGPT?

See the class schedule and how full each class is. Check who is booked into a class. Look up a member's bookings and memberships. Review sales leads and membership plans. Check in, book, waitlist or cancel a class spot. See [what you can do](https://usefulapi.io/momence/#uses) for the details.

### Is this an official Momence product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Momence. The server calls the Momence API with your own Momence access, so it sees only the data that your account can see.

### How do I connect Momence to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Momence by UsefulAPI** and the URL `https://momence.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API client id**, **API client secret**, **Staff email** and **Staff password**. Then turn on **Momence by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http momence https://momence.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/momence/#connect).

### How do I connect Momence to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Momence by UsefulAPI** and the URL `https://momence.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API client id**, **API client secret**, **Staff email** and **Staff password**. Then install **Momence by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Momence MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API client id**, **API client secret**, **Staff email** and **Staff password**. See [Before you connect](https://usefulapi.io/momence/#setup) for where to find them.

### Do I put my Momence key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API client id**, **API client secret**, **Staff email** and **Staff password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Momence credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Momence API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Momence.

### Can the AI change my Momence data?

Yes, if you approve it. 7 of the 23 Momence tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`momence_usage_status` is free). They do not change the limits of the Momence API, which still apply. Each subscription covers this Momence server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `momence_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `momence_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `momence_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Momence tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `momence_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Momence MCP server page](https://usefulapi.io/momence/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
