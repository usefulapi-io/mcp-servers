# Tito MCP server

> Look up events, releases, tickets, registrations and discount codes, and edit tickets and codes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tito).

- Server URL: https://tito.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tito/

## Connect Tito to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tito by UsefulAPI, URL https://tito.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tito%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftito.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tito https://tito.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tito@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tito by UsefulAPI' https://tito.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tito --url https://tito.usefulapi.io/mcp`, then `codex mcp login tito`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tito by UsefulAPI, URL https://tito.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tito by UsefulAPI, URL https://tito.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tito.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tito Admin API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token at [id.tito.io](https://id.tito.io) → **API access → Generate New Token** and copy the **secret** token. A token is either **live** or **test** mode and only sees tickets and registrations of that mode. The account slug is the first part of your event URL `ti.to/<account>/<event>`; set it so tools can omit `account_slug`. Your token is used only to call the Tito API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many tickets have we sold so far for our next upcoming event?
- List the ticket types for my next event with how many of each are sold.
- Which discount codes have been used the most for my upcoming event?
- Show the latest 10 registrations for my next event with buyer names and emails.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tito server only.

## Tools (24)

### Read only (16)

- `tito_whoami`: Check the API token. Confirm the API token works and list the account slugs it can reach, plus its lookup mode (live or test — a token only sees tickets and registrations of its own mode). Call this first to discover account\_slug.
- `tito_list_events`: List events. List an account's events: upcoming (default), past or archived. Each has its slug, title, dates, location, currency, live/test\_mode flags and public URL.
- `tito_get_event`: Get one event. Fetch a single event by slug: title, description, dates and times, time zone, location, currency, live/test\_mode, and its releases.
- `tito_list_releases`: List releases (ticket types). List an event's releases — Tito's ticket types — with price, quantity, tickets\_count sold, sold\_out / off\_sale / secret flags, sale window and share\_url.
- `tito_get_release`: Get one release. Fetch a single release (ticket type) by slug, with pricing, capacity, sales counts (full-price, discounted, free, voided), questions and activities.
- `tito_list_tickets`: List tickets (attendees). List an event's tickets — one per attendee — newest first, with name, email, company, reference, release, price paid and state. Filter by free text (name, email, phone, reference, company, tag), state, type, release, activity, and created/updated time. Void tickets are excluded unless states includes 'void'.
- `tito_get_ticket`: Get one ticket. Fetch a single ticket by slug (ti\_...), with the attendee, registration, release, question answers, tags and amounts paid.
- `tito_list_registrations`: List registrations (orders). List an event's registrations — Tito's orders — newest first, with buyer name/email, reference, total, state, paid/refunded flags, discount code and ticket quantities. Filter by free text (email, name, slug, reference, company, discount code), state, and created/updated time. Cancelled ones are excluded unless states includes 'cancelled'.
- `tito_get_registration`: Get one registration. Fetch a single registration (order) by slug (reg\_...), with its tickets, receipts, refunds, line items, billing address and payment details.
- `tito_list_discount_codes`: List discount codes. List an event's discount codes with code, type (PercentOffDiscountCode / MoneyOffDiscountCode), value, quantity and quantity\_used, validity window and attached releases.
- `tito_get_discount_code`: Get one discount code. Fetch a single discount code by its numeric id, including how many times it has been used.
- `tito_list_activities`: List activities. List an event's activities — sessions, workshops or dinners beyond the ticket itself — with capacity, allocation\_count, sold\_out, date/times and attached releases.
- `tito_list_questions`: List questions. List the custom questions an event asks attendees (e.g. dietary requirements, t-shirt size) with slug, field\_type, required flag and answers\_count. Use a question's slug with tito\_list\_answers.
- `tito_list_answers`: List answers to a question. List every attendee's answer to one question, each with its ticket\_id and the response text.
- `tito_list_checkin_lists`: List check-in lists. List an event's check-in lists (the door lists used at the venue) with title, slug, the releases/activities they cover and which attendee fields they show.
- `tito_list_refunds`: List refunds. List the refunds recorded for an event, each with amount, created\_at, whether it was manual, and the registration it belongs to. Read-only: this server never issues refunds.

### Changes data (4)

- `tito_create_discount_code`: Create a discount code. Create a discount code for an event. type is PercentOffDiscountCode (value = percent) or MoneyOffDiscountCode (value = flat amount off per ticket, in the event currency). Undo by editing it (e.g. quantity or end\_at) with tito\_update\_discount\_code.
- `tito_update_discount_code`: Update a discount code. Change an existing discount code — its code, value, quantity, validity window or attached releases. Only the fields you pass are sent. To retire a code without deleting it, set end\_at to now.
- `tito_create_ticket`: Issue a ticket manually. Issue a ticket for a release without a checkout — e.g. a speaker, sponsor or comp ticket. Tito creates a manual registration for it. This creates a real ticket that counts against the release's capacity (undo only by voiding it in the Tito dashboard).
- `tito_update_ticket`: Update a ticket's attendee details. Correct a ticket's attendee details — name, email, company, phone, tags or metadata. Only the fields you pass are sent, and no email is sent to anyone (unlike a reassignment, which this server does not do).

### Your UsefulAPI plan (4)

- `tito_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tito_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tito tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tito_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tito (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tito_cancel_subscription`: Cancel the paid plan. Cancel every paid Tito subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tito\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tito in Claude or ChatGPT?

Check ticket sales per ticket type. Review the latest registrations, orders and refunds. Find an attendee's ticket. Read attendees' answers to event questions. Check discount code use, or create and change a code. Issue a ticket by hand or fix attendee details. See [what you can do](https://usefulapi.io/tito/#uses) for the details.

### Is this an official Tito product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tito. The server calls the Tito API with your own Tito access, so it sees only the data that your account can see.

### How do I connect Tito to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tito by UsefulAPI** and the URL `https://tito.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tito Admin API token**. Then turn on **Tito by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tito https://tito.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tito/#connect).

### How do I connect Tito to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tito by UsefulAPI** and the URL `https://tito.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tito Admin API token**. Then install **Tito by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tito MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tito Admin API token**. See [Before you connect](https://usefulapi.io/tito/#setup) for where to find it.

### Do I put my Tito key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tito Admin API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tito credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tito API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tito.

### Can the AI change my Tito data?

Yes, if you approve it. 4 of the 20 Tito tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tito_usage_status` is free). They do not change the limits of the Tito API, which still apply. Each subscription covers this Tito server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tito_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tito_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tito_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tito tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tito_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tito MCP server page](https://usefulapi.io/tito/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
