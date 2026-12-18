# Amenitiz MCP server

> Read properties, unit groups, bookings, invoices, rate plans and availability in Amenitiz. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Amenitiz).

- Server URL: https://amenitiz.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/amenitiz/

## Connect Amenitiz to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Amenitiz by UsefulAPI, URL https://amenitiz.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Amenitiz%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Famenitiz.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http amenitiz https://amenitiz.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install amenitiz@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Amenitiz by UsefulAPI' https://amenitiz.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add amenitiz --url https://amenitiz.usefulapi.io/mcp`, then `codex mcp login amenitiz`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Amenitiz by UsefulAPI, URL https://amenitiz.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Amenitiz by UsefulAPI, URL https://amenitiz.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://amenitiz.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Amenitiz API client ID** and **Amenitiz API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The account owner creates the credential in Amenitiz under **Settings → API credentials**. The hotel needs the open API feature enabled. Revoke the credential in Amenitiz to end access. Booking, guest and payment data pass through UsefulAPI to your selected AI assistant and its provider.

## Example requests

- List the properties this Amenitiz connection can read.
- Show the bookings that arrive next week at our main property.
- Which unit groups does this property sell, and how many units does each have?
- Check the availability for the next 14 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Amenitiz server only.

## Tools (19)

### Read only (15)

- `amenitiz_list_properties`: List properties. List the hotel properties this credential can read. Use this first to find property IDs.
- `amenitiz_get_property`: Get a property. Fetch one property by UUID.
- `amenitiz_list_unit_groups`: List unit groups. List the unit groups (room types) of one property, optionally filtered by name.
- `amenitiz_get_unit_group`: Get a unit group. Fetch one unit group by UUID.
- `amenitiz_list_units`: List units. List the physical units inside one unit group.
- `amenitiz_get_unit`: Get a unit. Fetch one unit by UUID.
- `amenitiz_list_bookings`: List bookings. List bookings for one property. Pass a reference, or at least one From date (created, arrival, departure or cancelled). Each date axis spans at most 90 days.
- `amenitiz_get_booking`: Get a booking. Fetch one booking by UUID.
- `amenitiz_get_reservation`: Get a reservation. Fetch one reservation (a room stay inside a booking) by UUID.
- `amenitiz_list_booking_payments`: List booking payments. List the payments recorded against one booking.
- `amenitiz_list_booking_charges`: List booking charges. List the charges on one booking.
- `amenitiz_list_invoices`: List invoices. List invoices for one property, filtered by created date or by booking reference or number.
- `amenitiz_get_invoice`: Get an invoice. Fetch one invoice by UUID.
- `amenitiz_list_rate_plans`: List rate plans. List the rate plans of one property: the sellable price products.
- `amenitiz_get_availability`: Get availability. List how many units are open to sell, per unit group and date, over a date window of at most 31 days (Amenitiz refuses a longer one: split it into several calls).

### Your UsefulAPI plan (4)

- `amenitiz_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `amenitiz_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Amenitiz tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `amenitiz_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Amenitiz (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `amenitiz_cancel_subscription`: Cancel the paid plan. Cancel every paid Amenitiz subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run amenitiz\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Amenitiz in Claude or ChatGPT?

Check the arrivals of the coming week. Review the open room stock for the next two weeks. Compare room types and rate plans. Trace the charges and invoices of a booking. See [what you can do](https://usefulapi.io/amenitiz/#uses) for the details.

### Is this an official Amenitiz product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Amenitiz. The server calls the Amenitiz API with your own Amenitiz access, so it sees only the data that your account can see.

### How do I connect Amenitiz to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Amenitiz by UsefulAPI** and the URL `https://amenitiz.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Amenitiz API client ID** and **Amenitiz API client secret**. Then turn on **Amenitiz by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http amenitiz https://amenitiz.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/amenitiz/#connect).

### How do I connect Amenitiz to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Amenitiz by UsefulAPI** and the URL `https://amenitiz.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Amenitiz API client ID** and **Amenitiz API client secret**. Then install **Amenitiz by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Amenitiz MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Amenitiz API client ID** and **Amenitiz API client secret**. See [Before you connect](https://usefulapi.io/amenitiz/#setup) for where to find them.

### Do I put my Amenitiz key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Amenitiz API client ID** and **Amenitiz API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Amenitiz credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Amenitiz API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Amenitiz.

### Can the AI change my Amenitiz data?

All 15 Amenitiz tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`amenitiz_usage_status` is free). They do not change the limits of the Amenitiz API, which still apply. Each subscription covers this Amenitiz server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `amenitiz_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `amenitiz_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `amenitiz_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Amenitiz tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `amenitiz_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Amenitiz MCP server page](https://usefulapi.io/amenitiz/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
