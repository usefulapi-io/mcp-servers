# Spacebring MCP server

> Read members, bookings, invoices and tickets; comment on and set ticket status in Spacebring. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Spacebring).

- Server URL: https://spacebring.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spacebring/

## Connect Spacebring to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Spacebring by UsefulAPI, URL https://spacebring.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Spacebring%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspacebring.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spacebring https://spacebring.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spacebring@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Spacebring by UsefulAPI' https://spacebring.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spacebring --url https://spacebring.usefulapi.io/mcp`, then `codex mcp login spacebring`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Spacebring by UsefulAPI, URL https://spacebring.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Spacebring by UsefulAPI, URL https://spacebring.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spacebring.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spacebring Client ID** and **Spacebring Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find them in Spacebring → **Network settings → Developers → API** (an owner creates them with Generate credentials). The API & webhooks add-on must be active. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which members have an invoice that is still unpaid this month?
- Show the bookings for meeting room 2 tomorrow and who booked them.
- List the events this week at our main location with their attendee counts.
- Set support ticket 1234 to in progress and add a comment that we are on it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Spacebring server only.

## Tools (26)

### Read only (20)

- `spacebring_list_locations`: List locations. List the locations (spaces) of the network, with their id, title, timezone and currency. Good first call: other tools filter by location id.
- `spacebring_get_location`: Get a location. Get one location by id: address, business address, timezone, currency and opening schedule.
- `spacebring_list_memberships`: List memberships. List members and memberships with status, type, role, company, location and credits. Filter by status, location, company, user or email.
- `spacebring_get_membership`: Get a membership. Get one membership by id: user, company, status, role, credits, day passes, notes and subscription link.
- `spacebring_list_companies`: List companies. List companies (teams and organisations) with their title, types and location.
- `spacebring_list_events`: List events. List events with their title, start and end, location, price, attendee count and visibility. Filter by location and date range.
- `spacebring_get_event`: Get an event. Get one event by id: description, dates, venue, price, tickets, attendees (when shown) and hosts.
- `spacebring_list_resources`: List resources. List bookable resources (desks, offices, meeting rooms and similar) with their type and location.
- `spacebring_list_bookings`: List bookings. List resource bookings with their resource, user, status, start and end, filtered by location, resource, user, status and date range.
- `spacebring_get_booking`: Get a booking. Get one resource booking by id: resource, user, status, start, end and price.
- `spacebring_list_invoices`: List invoices. List invoices with their status, number, issue date and customer. Filter by status, location, customer, company, membership and issue date.
- `spacebring_get_invoice`: Get an invoice. Get one invoice by id: status, line items, amounts, taxes, dates and payments.
- `spacebring_list_subscriptions`: List subscriptions. List subscriptions with their status, plan, customer and location. Filter by status, customer, plan and creation date.
- `spacebring_get_subscription`: Get a subscription. Get one subscription by id: plan, items, status, billing period and customer.
- `spacebring_list_plans`: List plans. List membership and rental plans with their price, period and location.
- `spacebring_list_shop_orders`: List shop orders. List shop orders with their status, customer, product and creation date. Filter by location, status, customer, user and product.
- `spacebring_list_check_ins`: List check-ins. List member check-ins and check-outs with the user, location, type, status and time.
- `spacebring_list_visits`: List visitor visits. List visitor visits with the host, the visitor, the location, the status and the visit time.
- `spacebring_list_support_tickets`: List support tickets. List support tickets with their number, type, status, requester and assignee. Filter by location, requester membership or company, and assignee.
- `spacebring_get_support_ticket`: Get a support ticket. Get one support ticket by id: number, type, status, description, requester, assignee and dates.

### Changes data (2)

- `spacebring_create_support_ticket_comment`: Add a comment to a support ticket. WRITE: add a text comment to a support ticket. The comment is visible to the people who can see the ticket.
- `spacebring_set_support_ticket_status`: Set a support ticket status. WRITE: set the status of a support ticket to new, inProgress, solved or closed. Setting the same status again changes nothing.

### Your UsefulAPI plan (4)

- `spacebring_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spacebring_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Spacebring tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spacebring_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Spacebring (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spacebring_cancel_subscription`: Cancel the paid plan. Cancel every paid Spacebring subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spacebring\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Spacebring in Claude or ChatGPT?

Find invoices that are still open. Check the bookings for a meeting room. List events and attendee counts for a location. Review member check-ins and visitor visits. Comment on and update a support ticket. See [what you can do](https://usefulapi.io/spacebring/#uses) for the details.

### Is this an official Spacebring product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Spacebring. The server calls the Spacebring API with your own Spacebring access, so it sees only the data that your account can see.

### How do I connect Spacebring to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Spacebring by UsefulAPI** and the URL `https://spacebring.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Spacebring Client ID** and **Spacebring Client Secret**. Then turn on **Spacebring by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spacebring https://spacebring.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spacebring/#connect).

### How do I connect Spacebring to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Spacebring by UsefulAPI** and the URL `https://spacebring.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Spacebring Client ID** and **Spacebring Client Secret**. Then install **Spacebring by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Spacebring MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Spacebring Client ID** and **Spacebring Client Secret**. See [Before you connect](https://usefulapi.io/spacebring/#setup) for where to find them.

### Do I put my Spacebring key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spacebring Client ID** and **Spacebring Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Spacebring credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Spacebring API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Spacebring.

### Can the AI change my Spacebring data?

Yes, if you approve it. 2 of the 22 Spacebring tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spacebring_usage_status` is free). They do not change the limits of the Spacebring API, which still apply. Each subscription covers this Spacebring server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spacebring_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spacebring_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spacebring_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Spacebring tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spacebring_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Spacebring MCP server page](https://usefulapi.io/spacebring/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
