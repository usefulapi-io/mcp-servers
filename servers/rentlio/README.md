# Rentlio MCP server

> Read reservations, guests and folios; check in reservations and add notes in Rentlio. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rentlio).

- Server URL: https://rentlio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rentlio/

## Connect Rentlio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rentlio by UsefulAPI, URL https://rentlio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rentlio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frentlio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rentlio https://rentlio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rentlio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rentlio by UsefulAPI' https://rentlio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rentlio --url https://rentlio.usefulapi.io/mcp`, then `codex mcp login rentlio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rentlio by UsefulAPI, URL https://rentlio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rentlio by UsefulAPI, URL https://rentlio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rentlio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rentlio API key** and **Rentlio property ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy the API key in Rentlio → **Account settings → API keys**. Find the property ID in Rentlio → **Property settings**. Your key is used only to call the Rentlio API on your behalf; it is never shown to anyone.

## Example requests

- Which guests are arriving today, and which units are they in?
- Show the folio balances for reservation 423978438.
- Check in reservation 423978438 and add the note 'late arrival, 22:00'.
- Which guests checked in at the property this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rentlio server only.

## Tools (14)

### Read only (8)

- `rentlio_get_account`: Get account. Get the Rentlio user that owns the API key: name, email, timezone and account type. Good first call to confirm the connection.
- `rentlio_list_properties`: List properties. List the properties (hotels, apartments, camps) this API key can see, with ids, names, addresses and currencies. Use a property id in the other tools.
- `rentlio_list_todays_reservations`: List today's reservations. List the reservations that are active today at a property: arrival and departure dates (UTC unix time), unit name and the guest holder.
- `rentlio_list_reservations`: List reservations. List reservations, filtered by property, unit, status or date range. dateFrom filters by arrival date and dateTo by departure date: give both or neither.
- `rentlio_get_reservation`: Get a reservation. Get one reservation in full: status, dates, unit, rate, prices, payment, sales channel, holder and services.
- `rentlio_list_reservation_guests`: List reservation guests. List the guests on one reservation: names, contact details, nationality and document fields as Rentlio stores them.
- `rentlio_list_folios`: List folios. List the folios (bills) of one reservation: status, balances, billing details and every charge line (accommodation, services, taxes).
- `rentlio_list_checked_in_guests`: List checked-in guests. List the guests checked in at a property between two check-in dates.

### Changes data (2)

- `rentlio_check_in_reservation`: Check in a reservation. Check a reservation in (checkIn true, the default), or annul a check-in (checkIn false). This changes the reservation in Rentlio.
- `rentlio_add_reservation_note`: Add a reservation note. Write a note to a reservation. Each call is a write to Rentlio. The docs do not say whether a note replaces the earlier one, so check the reservation's note after the first call.

### Your UsefulAPI plan (4)

- `rentlio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rentlio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rentlio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rentlio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rentlio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rentlio_cancel_subscription`: Cancel the paid plan. Cancel every paid Rentlio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rentlio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rentlio in Claude or ChatGPT?

See today's arrivals and their units. Check a reservation's folio balance. Find guests checked in this week. Filter reservations by unit or date. Check in a guest and add a note. See [what you can do](https://usefulapi.io/rentlio/#uses) for the details.

### Is this an official Rentlio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rentlio. The server calls the Rentlio API with your own Rentlio access, so it sees only the data that your account can see.

### How do I connect Rentlio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rentlio by UsefulAPI** and the URL `https://rentlio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rentlio API key** and **Rentlio property ID**. Then turn on **Rentlio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rentlio https://rentlio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rentlio/#connect).

### How do I connect Rentlio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rentlio by UsefulAPI** and the URL `https://rentlio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rentlio API key** and **Rentlio property ID**. Then install **Rentlio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rentlio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rentlio API key** and **Rentlio property ID**. See [Before you connect](https://usefulapi.io/rentlio/#setup) for where to find them.

### Do I put my Rentlio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rentlio API key** and **Rentlio property ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rentlio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rentlio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rentlio.

### Can the AI change my Rentlio data?

Yes, if you approve it. 2 of the 10 Rentlio tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rentlio_usage_status` is free). They do not change the limits of the Rentlio API, which still apply. Each subscription covers this Rentlio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rentlio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rentlio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rentlio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rentlio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rentlio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rentlio MCP server page](https://usefulapi.io/rentlio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
