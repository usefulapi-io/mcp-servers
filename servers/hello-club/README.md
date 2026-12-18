# Hello Club MCP server

> Read Hello Club members, events, bookings and transactions; add members and charges. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hello Club).

- Server URL: https://hello-club.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hello-club/

## Connect Hello Club to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hello Club by UsefulAPI, URL https://hello-club.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hello%20Club%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhello-club.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hello-club https://hello-club.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hello-club@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hello Club by UsefulAPI' https://hello-club.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hello-club --url https://hello-club.usefulapi.io/mcp`, then `codex mcp login hello-club`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hello Club by UsefulAPI, URL https://hello-club.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hello Club by UsefulAPI, URL https://hello-club.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hello-club.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hello Club API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Hello Club under **Integrations → API keys** (the card at the bottom of the page; API access needs the Business plan). A key has full access to your club's data, so use a key made just for this connection and switch it off in Hello Club to revoke it. Your key is used only to call the Hello Club API on your behalf; it is never shown to anyone.

## Example requests

- Which members have an unpaid balance, and how much do they owe in total?
- Whose membership ends in the next week?
- Show next week's classes that still have spaces left.
- Who checked in to the club today?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per club, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per club, 100,000 tool calls / month
- Max: $95/mo · $950/yr per club, 1,000,000 tool calls / month

Each paid plan covers this Hello Club server only.

## Tools (18)

### Read only (12)

- `hello_club_list_members`: List members. List or search the club's members (people and staff) with contact details, roles, memberships (subscriptions), account credit and amount owing. Filter by free text, gender, role, staff, money owing, account credit, current subscription state, ending subscriptions or a membership type.
- `hello_club_get_member`: Get member. One member by id: profile, contact details, roles, subscriptions, account credit, amount owing, custom fields. Password hashes and payment-provider data are not returned.
- `hello_club_list_membership_types`: List membership types. The membership types (plans) the club sells: name, fee, term, age limits, renewal rules and access.
- `hello_club_get_membership_type`: Get membership type. One membership type by id.
- `hello_club_list_events`: List events. List or search events and classes (sessions, courses, tournaments) with dates, activity, area, organiser, capacity and attendance rules. Filter by date range, recurring, hidden, public, has attendees, has spaces left, rule type, activity, area or organiser.
- `hello_club_get_event`: Get event. One event by id: dates, recurrence, activity, area, organiser, capacity, attendance rules, questions.
- `hello_club_list_event_attendees`: List event attendees. List who is signed up to events: member or guest, event, sign-up date, paid state, whether they attended. Filter by event, member or guest.
- `hello_club_list_bookings`: List bookings. List resource bookings (courts, rooms, lanes): owner, activity, area, start/end, paid state, recurrence. Filter by date range, member, activity, mode, area, recurring, paid or removed.
- `hello_club_list_transactions`: List transactions. List the club's financial transactions (invoices, charges, credits): member, type, amount, tax, due and payment dates, paid state. Filter by member, type, paid, credit or a date range on date / dueDate / paymentDate.
- `hello_club_get_transaction`: Get transaction. One transaction by id: member, type, amount, tax, details, dates, paid state.
- `hello_club_list_check_ins`: List check-ins. List check-in logs (members arriving at the club): who, when, how (type). Filter by member or type, or only unknown people.
- `hello_club_list_access_logs`: List door access logs. List door / access-control logs in a date range: member, door, event, whether it was an override or an unknown person.

### Changes data (2)

- `hello_club_create_member`: Create member. WRITE: create a new member in the club (first and last name required; email, mobile, phone and gender optional). Creates a real member record in the club's database; it does not assign a membership or send an invoice. Not idempotent: calling twice creates two members, so search with hello\_club\_list\_members first.
- `hello_club_create_transaction`: Create transaction. WRITE: create a financial transaction for a member (a charge, or a credit when is\_credit is true), e.g. an invoice line or a manual adjustment. This changes the member's amount owing / account credit in the club's books and, with notify\_by\_email, emails the member. Not idempotent: calling twice creates two transactions. Confirm member, amount and type with the user first.

### Your UsefulAPI plan (4)

- `hello_club_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hello_club_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hello Club tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hello_club_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hello Club (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hello_club_cancel_subscription`: Cancel the paid plan. Cancel every paid Hello Club subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hello\_club\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hello Club in Claude or ChatGPT?

Find members who owe money. See upcoming events and classes and who signed up. Check court, room and lane bookings. Review who checked in and door access logs. Add a member, a charge or a credit. See [what you can do](https://usefulapi.io/hello-club/#uses) for the details.

### Is this an official Hello Club product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hello Club. The server calls the Hello Club API with your own Hello Club access, so it sees only the data that your account can see.

### How do I connect Hello Club to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hello Club by UsefulAPI** and the URL `https://hello-club.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hello Club API key**. Then turn on **Hello Club by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hello-club https://hello-club.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hello-club/#connect).

### How do I connect Hello Club to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hello Club by UsefulAPI** and the URL `https://hello-club.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hello Club API key**. Then install **Hello Club by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hello Club MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hello Club API key**. See [Before you connect](https://usefulapi.io/hello-club/#setup) for where to find it.

### Do I put my Hello Club key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hello Club API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hello Club credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hello Club API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hello Club.

### Can the AI change my Hello Club data?

Yes, if you approve it. 2 of the 14 Hello Club tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hello_club_usage_status` is free). They do not change the limits of the Hello Club API, which still apply. Each subscription covers this Hello Club server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hello_club_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hello_club_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hello_club_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hello Club tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hello_club_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hello Club MCP server page](https://usefulapi.io/hello-club/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
