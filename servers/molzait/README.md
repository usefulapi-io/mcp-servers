# Molzait MCP server

> Read reservations, guests, slots and gift cards; create and change reservations in Molzait. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Molzait).

- Server URL: https://molzait.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/molzait/

## Connect Molzait to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Molzait by UsefulAPI, URL https://molzait.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Molzait%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmolzait.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http molzait https://molzait.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install molzait@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Molzait by UsefulAPI' https://molzait.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add molzait --url https://molzait.usefulapi.io/mcp`, then `codex mcp login molzait`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Molzait by UsefulAPI, URL https://molzait.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Molzait by UsefulAPI, URL https://molzait.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://molzait.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Molzait API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Molzait issues API keys on request: ask Molzait for a key for your restaurant. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who is booked at our restaurant tomorrow evening, and how many guests?
- Find free slots for a party of four on Saturday for our dinner experience.
- Show me the guests who visited the most in the last year.
- Cancel the no-show reservation for Anna Berger on Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Molzait server only.

## Tools (17)

### Read only (11)

- `molzait_get_restaurant`: Get restaurant details. Get the restaurant this API key belongs to: name, address, timezone, contact details and branding. Good first call to confirm which restaurant is connected.
- `molzait_list_labels`: List restaurant labels. List the labels the restaurant uses to tag reservations and guests (VIP, allergy, and so on). Use the label ids when you filter guests or set labels on a reservation.
- `molzait_list_floor_plans`: List floor plans. List the floor plans of the restaurant with their tables, table combinations and elements. Use table ids from here when you pin tables to a reservation.
- `molzait_search_guests`: Search guests. Search the guest directory by name, email, phone or company, with visit counts and labels. Use it to find a guest id before you list their reservations.
- `molzait_list_reservations`: List reservations. List reservations in a date range, optionally for one guest or one status. Each reservation has its experience, times, tables, guest and labels.
- `molzait_get_reservation`: Get a reservation. Get one reservation by id: status, times, attendees, experience, guest, pinned tables, notes and labels.
- `molzait_list_receipts`: List receipts of a reservation. List the point-of-sale receipts of one reservation: products, waiters and table.
- `molzait_list_experiences`: List experiences. List the bookable experiences of the restaurant (for example lunch or dinner menus) with their party-size limits. Use the experience id when you check slots or book.
- `molzait_list_available_slots`: List available slots. List the bookable time slots for one experience, day and party size, with open spots per slot.
- `molzait_list_gift_card_templates`: List gift card templates. List the gift card templates the restaurant sells, with amounts, variations and expiry rules.
- `molzait_get_gift_card`: Get a gift card. Get one gift card by id: amount, remaining amount, template, expiry day and locale.

### Changes data (2)

- `molzait_create_reservation`: Create a reservation. Book a reservation for one experience, day, time and party size. The guest is found or created from the name, email and phone. Creates a real booking that the restaurant sees.
- `molzait_update_reservation`: Update a reservation. Change one reservation: its status (for example cancelled or no\_show), day, start time, party size or tables. Only the fields you pass are sent. Changes the live booking.

### Your UsefulAPI plan (4)

- `molzait_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `molzait_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Molzait tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `molzait_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Molzait (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `molzait_cancel_subscription`: Cancel the paid plan. Cancel every paid Molzait subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run molzait\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Molzait in Claude or ChatGPT?

Check the bookings for a day. Find open slots for a party. Review the guests who visit most often. Read the receipts of a past visit. Check a gift card balance. Book a table for a new guest. See [what you can do](https://usefulapi.io/molzait/#uses) for the details.

### Is this an official Molzait product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Molzait. The server calls the Molzait API with your own Molzait access, so it sees only the data that your account can see.

### How do I connect Molzait to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Molzait by UsefulAPI** and the URL `https://molzait.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Molzait API key**. Then turn on **Molzait by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http molzait https://molzait.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/molzait/#connect).

### How do I connect Molzait to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Molzait by UsefulAPI** and the URL `https://molzait.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Molzait API key**. Then install **Molzait by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Molzait MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Molzait API key**. See [Before you connect](https://usefulapi.io/molzait/#setup) for where to find it.

### Do I put my Molzait key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Molzait API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Molzait credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Molzait API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Molzait.

### Can the AI change my Molzait data?

Yes, if you approve it. 2 of the 13 Molzait tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`molzait_usage_status` is free). They do not change the limits of the Molzait API, which still apply. Each subscription covers this Molzait server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `molzait_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `molzait_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `molzait_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Molzait tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `molzait_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Molzait MCP server page](https://usefulapi.io/molzait/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
