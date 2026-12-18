# pretix MCP server

> Read pretix events, tickets and orders; check attendees in or out with your own account. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by pretix).

- Server URL: https://pretix.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pretix/

## Connect pretix to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name pretix by UsefulAPI, URL https://pretix.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=pretix%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpretix.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pretix https://pretix.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pretix@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'pretix by UsefulAPI' https://pretix.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pretix --url https://pretix.usefulapi.io/mcp`, then `codex mcp login pretix`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name pretix by UsefulAPI, URL https://pretix.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name pretix by UsefulAPI, URL https://pretix.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pretix.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your pretix account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Only accounts on the hosted pretix service are supported. Allow read, write and profile access; the profile identifies your account, and write access enables attendee check-in and adding waiting-list entries when you explicitly request it. This server does not create orders, take payments or publish events. Attendee information passes to the AI client you choose. You can revoke access in pretix user settings → Authorized applications. Changing your pretix login email changes this server's billing identity.

## Example requests

- List my upcoming events.
- How many tickets remain for my event?
- Show paid orders for my event.
- Show the check-in counts for my event.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per pretix user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per pretix user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per pretix user, 1,000,000 tool calls / month

Each paid plan covers this pretix server only.

## Tools (23)

### Read only (17)

- `pretix_list_organizers`: List organizers. List the organizer accounts this API token can access (slug, name, public URL). A team token sees its own organizer.
- `pretix_get_organizer`: Get organizer. One organizer account: slug, name, public URL.
- `pretix_list_events`: List events. List the events of an organizer (name, slug, dates, live/test mode, currency, location, whether it is an event series). Filter by search text, live state or date.
- `pretix_get_event`: Get event. One event in full: name, dates, location, currency, live/test mode, presale window, meta data, enabled plugins.
- `pretix_list_subevents`: List event series dates. List the dates (sub-events) of an event series, for one event or across all series of the organizer. Each has id, name, dates, location, presale window and price overrides.
- `pretix_get_subevent`: Get event series date. One date (sub-event) of an event series.
- `pretix_list_items`: List products. List the products (ticket types, merchandise) of an event with id, name, default price, tax, active flag, category and variations.
- `pretix_get_item`: Get product. One product with its variations, add-ons and bundles.
- `pretix_list_quotas`: List quotas. List the quotas (capacity pools) of an event: size, the products they cover, closed state and, with with\_availability, how many are still available.
- `pretix_get_quota_availability`: Get quota availability. How much of a quota is left: available, available\_number, total\_size and what is using it (pending and paid orders, cart positions, blocking vouchers, waiting list). Values can lag slightly.
- `pretix_list_orders`: List orders. List orders of one event, or of all events of the organizer when no event is given: code, status, email, total, dates, positions, payments, invoice address. Contains customer personal data. Order secrets, order links and payment details are removed.
- `pretix_get_order`: Get order. One order by its code (e.g. ABC12): status, customer email and phone, total, positions (tickets), fees, payments, refunds as recorded, invoice address, check-in flags. Contains customer personal data. Secrets, order link and payment details are removed.
- `pretix_list_order_positions`: List tickets (order positions). List the individual tickets (order positions) of one event, or of all events of the organizer when no event is given: attendee name and email, product, variation, price, order code, check-ins, answers. Contains attendee personal data. Ticket secrets are removed.
- `pretix_list_checkin_lists`: List check-in lists. List the check-in lists of an event (id, name, the products they admit, event series date, rule settings). Use the list id for check-in status, attendee lists and check-in.
- `pretix_get_checkin_list_status`: Get check-in status. Live check-in numbers of a check-in list: how many tickets exist, how many are checked in, how many are inside now, broken down per product and variation.
- `pretix_list_checkin_list_positions`: List attendees of a check-in list. The attendee list of a check-in list: tickets with attendee name, product, order code, check-in history and whether the ticket needs attention. Contains attendee personal data. Ticket secrets are removed; check in by position id.
- `pretix_list_waiting_list`: List waiting list. List the waiting list entries of an event: who waits for which product, since when, and whether a voucher was already sent. Contains personal data (name, email, phone). Read-only: no voucher is sent.

### Changes data (2)

- `pretix_add_waiting_list_entry`: Add waiting list entry. WRITE: add one e-mail address to the waiting list of a product, for one variation and one event series date if given. Ask the user before adding anyone. If that address already waits for the same product, variation and date, nothing is added and the existing entry is returned. Pass the same nonce and the same access token when you retry the same call. pretix's own rules decide later whether a voucher is sent.
- `pretix_checkin_position`: Check in a ticket. WRITE: check one ticket in (or out) on a check-in list. Records a real check-in in pretix and cannot be undone from here. Identify the ticket by position\_id (from pretix\_list\_checkin\_list\_positions) or by ticket\_secret (the scanned QR code content). pretix applies its own rules: the call is refused for unpaid, canceled, blocked, already-used or wrong-product tickets (the reason is returned), and it never forces a check-in. A required question that is unanswered comes back as incomplete with the question list; answer it with `answers`. One ticket per call.

### Your UsefulAPI plan (4)

- `pretix_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pretix_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the pretix tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pretix_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for pretix (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pretix_cancel_subscription`: Cancel the paid plan. Cancel every paid pretix subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pretix\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with pretix in Claude or ChatGPT?

Review upcoming events and ticket availability. Find an order and its attendee tickets. Check attendance and waiting lists. Check an attendee in or out. See [what you can do](https://usefulapi.io/pretix/#uses) for the details.

### Is this an official pretix product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by pretix. The server calls the pretix API with your own pretix access, so it sees only the data that your account can see.

### How do I connect pretix to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **pretix by UsefulAPI** and the URL `https://pretix.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **pretix** login page: sign in and approve the access. Then turn on **pretix by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pretix https://pretix.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pretix/#connect).

### How do I connect pretix to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **pretix by UsefulAPI** and the URL `https://pretix.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **pretix** login page: sign in and approve the access. Then install **pretix by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted pretix MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A pretix account. You sign in to pretix and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your pretix account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my pretix credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the pretix API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in pretix at any time.

### Can the AI change my pretix data?

Yes, if you approve it. 2 of the 19 pretix tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pretix_usage_status` is free). They do not change the limits of the pretix API, which still apply. Each subscription covers this pretix server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pretix_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pretix_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pretix_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a pretix tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pretix_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [pretix MCP server page](https://usefulapi.io/pretix/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
