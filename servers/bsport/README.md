# bsport MCP server

> List clients, classes and bookings, and book clients or record attendance in bsport. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by bsport).

- Server URL: https://bsport.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bsport/

## Connect bsport to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name bsport by UsefulAPI, URL https://bsport.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=bsport%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbsport.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bsport https://bsport.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bsport@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'bsport by UsefulAPI' https://bsport.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bsport --url https://bsport.usefulapi.io/mcp`, then `codex mcp login bsport`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name bsport by UsefulAPI, URL https://bsport.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name bsport by UsefulAPI, URL https://bsport.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bsport.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **bsport API key** and **Client ID (X-Client-ID)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

bsport issues these during its beta on request: ask the bsport team for an API key with its client ID and company ID (franchise keys use a franchisor ID). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which classes are on at the central venue tomorrow morning, and how many spots are left?
- Show the clients booked into the 09:00 class on Friday.
- Find the client with the email anna@example.com and list her current class passes.
- Add the tag 'Returning' to client 4821 and add an internal note that she asked about the timetable.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this bsport server only.

## Tools (31)

### Read only (17)

- `bsport_get_api_key_info`: Show API key info. Show which client, company or franchise the API key uses, its expiry date, and the successful API calls counted per month. Use it to check that the connection works.
- `bsport_list_clients`: List clients. List clients of the company, with optional filters by id, email or archived state.
- `bsport_get_client`: Get a client. Get one client by id, with name, contact details, tags and account balance.
- `bsport_list_client_notes`: List client notes. List internal notes, optionally for one client.
- `bsport_list_client_class_passes`: List client passes. List class passes owned by clients (credits, validity, disabled state), optionally for some clients.
- `bsport_list_client_subscriptions`: List client subscriptions. List subscriptions owned by clients, optionally for one client.
- `bsport_list_bookings`: List bookings. List bookings with filters by client, class, class start window or attendance.
- `bsport_get_booking`: Get a booking. Get one booking by id, with its status, class, client pass and attendance.
- `bsport_list_classes`: List classes. List classes (sessions) with optional filters by start window, teacher, venue or service.
- `bsport_get_class`: Get a class. Get one class by id, with its start time, capacity, bookings, waitlist size and cancellation state.
- `bsport_get_class_waitlist`: Get a class waitlist. List the waitlist of one class in position order.
- `bsport_list_appointments`: List appointments. List one-to-one appointments with filters by client, teacher, venue or start window.
- `bsport_list_teachers`: List teachers. List teachers (staff who lead classes), optionally only active or disabled ones.
- `bsport_list_venues`: List venues. List venues (studios, rooms or locations), with optional filters by city or zip code.
- `bsport_list_tags`: List tags. List client tags, optionally for one tag group.
- `bsport_list_tag_groups`: List tag groups. List tag groups, which hold tags.
- `bsport_list_webhook_registrations`: List webhook registrations. List the webhook registrations of the company (the URLs that receive bsport events).

### Changes data (10)

- `bsport_create_client`: Create a client. Create a client record. This stores personal data and sets no marketing consent.
- `bsport_create_booking`: Book a client into classes. Book one client into one or more classes with a client pass. This uses credits and can notify the client.
- `bsport_cancel_booking`: Cancel a booking. Cancel one booking. Choose whether the client is notified and whether the credit is refunded.
- `bsport_record_attendance`: Record attendance. Mark one booking as attended or not attended. Attendance can trigger no-show rules.
- `bsport_tag_client`: Add a tag to a client. Add one tag to one client. Adding a tag that is already set changes nothing.
- `bsport_untag_client`: Remove a tag from a client. Remove one tag from one client. Removing a tag that is not set changes nothing.
- `bsport_create_client_note`: Add an internal note. Add an internal note to one client. Staff can see it, the client cannot.
- `bsport_create_tag`: Create a tag. Create a tag in a tag group. The name must be unique within the group.
- `bsport_archive_client`: Archive a client. Archive one client, which hides the client from active lists.
- `bsport_set_client_class_pass_enabled`: Enable or disable a client pass. Enable or disable one client pass. A disabled pass cannot pay for bookings.

### Your UsefulAPI plan (4)

- `bsport_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bsport_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the bsport tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bsport_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for bsport (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bsport_cancel_subscription`: Cancel the paid plan. Cancel every paid bsport subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bsport\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with bsport in Claude or ChatGPT?

Check upcoming classes and their capacity. Look up a client and their passes. See who is booked and waiting for a class. Book a client into classes. Record attendance and tag a client. See [what you can do](https://usefulapi.io/bsport/#uses) for the details.

### Is this an official bsport product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by bsport. The server calls the bsport API with your own bsport access, so it sees only the data that your account can see.

### How do I connect bsport to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **bsport by UsefulAPI** and the URL `https://bsport.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **bsport API key** and **Client ID (X-Client-ID)**. Then turn on **bsport by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bsport https://bsport.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bsport/#connect).

### How do I connect bsport to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **bsport by UsefulAPI** and the URL `https://bsport.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **bsport API key** and **Client ID (X-Client-ID)**. Then install **bsport by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted bsport MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **bsport API key** and **Client ID (X-Client-ID)**. See [Before you connect](https://usefulapi.io/bsport/#setup) for where to find them.

### Do I put my bsport key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **bsport API key** and **Client ID (X-Client-ID)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my bsport credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the bsport API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in bsport.

### Can the AI change my bsport data?

Yes, if you approve it. 10 of the 27 bsport tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bsport_usage_status` is free). They do not change the limits of the bsport API, which still apply. Each subscription covers this bsport server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bsport_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bsport_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bsport_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a bsport tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bsport_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [bsport MCP server page](https://usefulapi.io/bsport/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
