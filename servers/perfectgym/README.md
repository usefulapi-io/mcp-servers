# PerfectGym MCP server

> Read classes, members and contracts, book or cancel classes, and add notes in PerfectGym. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PerfectGym).

- Server URL: https://perfectgym.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/perfectgym/

## Connect PerfectGym to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PerfectGym by UsefulAPI, URL https://perfectgym.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PerfectGym%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fperfectgym.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http perfectgym https://perfectgym.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install perfectgym@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PerfectGym by UsefulAPI' https://perfectgym.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add perfectgym --url https://perfectgym.usefulapi.io/mcp`, then `codex mcp login perfectgym`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PerfectGym by UsefulAPI, URL https://perfectgym.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PerfectGym by UsefulAPI, URL https://perfectgym.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://perfectgym.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PerfectGym company**, **API client ID** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In PGM, open **Settings → API clients** and create a client. Copy the Client ID and Client Secret now: the secret cannot be shown again. The client acts as the employee who created it, so use an employee with only the API permissions. Your key is used only to call the API on your behalf.

## Example requests

- Which classes run tomorrow at our Downtown club, and which still have free spots?
- Find the member named Smith and show me their active contracts.
- Book member 42 into class 7 and tell me if the class is full.
- Add a note to member 42 that they asked about a family plan.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PerfectGym server only.

## Tools (18)

### Read only (10)

- `perfectgym_list_clubs`: List clubs. List the studio's clubs (locations) with name, address, and opening details. Good first call to get the clubId values used by other tools.
- `perfectgym_list_classes`: List classes. List scheduled classes with start and end dates, capacity, attendee count, instructor and club. Use filter (for example "clubId eq 3") to narrow the schedule.
- `perfectgym_get_class`: Get a class. Get one scheduled class by id, including its attendee count and limit.
- `perfectgym_list_class_bookings`: List class bookings. List class bookings, including whether each one is a standby or canceled booking. Use filter (for example "classId eq 7" or "memberId eq 42").
- `perfectgym_search_members`: Search members. Search members with an OData filter, for example "contains(lastName,'Smith')" or "homeClubId eq 3". Returns contact, club and status fields.
- `perfectgym_get_member`: Get a member. Get one member by id, including contracts, tags, notes and member balance.
- `perfectgym_list_contracts`: List contracts. List membership contracts with status, start and end dates, club and payment plan. Use filter (for example "memberId eq 42").
- `perfectgym_list_contract_payments`: List contract payments. List payments made against contracts, with amounts and dates. Use filter (for example "contractId eq 9").
- `perfectgym_get_contract_payment_schedule`: Get contract payment schedule. Get the upcoming payment schedule for one contract. Read only.
- `perfectgym_list_membership_types`: List membership types. List the membership types (products) the studio sells, with names and club availability.

### Changes data (4)

- `perfectgym_book_class`: Book a class for a member. WRITE: book one class for one member. Changes the studio's bookings and may charge the member.
- `perfectgym_cancel_class_booking`: Cancel one class booking. WRITE: cancel one class booking by its booking id. The member may lose the class and may be charged a late-cancellation fee.
- `perfectgym_add_member_note`: Add a member note. WRITE: add a note to a member's record. Notes are visible to staff.
- `perfectgym_add_lead`: Add a CRM lead. WRITE: create a sales lead (prospect) in a club's CRM. Creates a new record in the studio.

### Your UsefulAPI plan (4)

- `perfectgym_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `perfectgym_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PerfectGym tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `perfectgym_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PerfectGym (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `perfectgym_cancel_subscription`: Cancel the paid plan. Cancel every paid PerfectGym subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run perfectgym\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PerfectGym in Claude or ChatGPT?

See the class schedule and bookings of a club. Find a member and review the contracts. Check contract payments and the upcoming schedule. Book a class for a member. Cancel one class booking. Add a member note or a sales lead. See [what you can do](https://usefulapi.io/perfectgym/#uses) for the details.

### Is this an official PerfectGym product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PerfectGym. The server calls the PerfectGym API with your own PerfectGym access, so it sees only the data that your account can see.

### How do I connect PerfectGym to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PerfectGym by UsefulAPI** and the URL `https://perfectgym.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PerfectGym company**, **API client ID** and **API client secret**. Then turn on **PerfectGym by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http perfectgym https://perfectgym.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/perfectgym/#connect).

### How do I connect PerfectGym to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PerfectGym by UsefulAPI** and the URL `https://perfectgym.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PerfectGym company**, **API client ID** and **API client secret**. Then install **PerfectGym by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PerfectGym MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PerfectGym company**, **API client ID** and **API client secret**. See [Before you connect](https://usefulapi.io/perfectgym/#setup) for where to find them.

### Do I put my PerfectGym key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PerfectGym company**, **API client ID** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PerfectGym credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PerfectGym API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PerfectGym.

### Can the AI change my PerfectGym data?

Yes, if you approve it. 4 of the 14 PerfectGym tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`perfectgym_usage_status` is free). They do not change the limits of the PerfectGym API, which still apply. Each subscription covers this PerfectGym server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `perfectgym_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `perfectgym_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `perfectgym_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PerfectGym tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `perfectgym_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PerfectGym MCP server page](https://usefulapi.io/perfectgym/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
