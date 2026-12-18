# Boulevard MCP server

> Look up appointments, clients, services, staff and orders, and update clients in Boulevard. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Boulevard).

- Server URL: https://boulevard.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/boulevard/

## Connect Boulevard to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Boulevard by UsefulAPI, URL https://boulevard.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Boulevard%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fboulevard.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http boulevard https://boulevard.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install boulevard@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Boulevard by UsefulAPI' https://boulevard.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add boulevard --url https://boulevard.usefulapi.io/mcp`, then `codex mcp login boulevard`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Boulevard by UsefulAPI, URL https://boulevard.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Boulevard by UsefulAPI, URL https://boulevard.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://boulevard.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Business ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an **offline (machine-to-machine) app** in the [Boulevard Developer Portal](https://developers.joinblvd.com) and install it on your business. The portal shows the app's **client ID** and **client secret** (copy the secret as shown — it is already Base64); the **business ID** is the UUID of the business the app is installed on (a `urn:blvd:Business:…` id works too).

## Example requests

- What appointments do we have tomorrow at our downtown location?
- List client memberships with their status and next payment date.
- Show me last week's checkout orders and the totals.
- Add a note to Jane Smith's profile that she prefers the 10am chair.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Boulevard server only.

## Tools (25)

### Read only (15)

- `boulevard_get_business`: Get the business. Fetch the Boulevard business the credentials act for — name, timezone, address, phone, website. A cheap way to confirm the setup works. GraphQL: business.
- `boulevard_list_locations`: List locations. List the business's locations with id, name, timezone and address. Most other tools need a location id from here. GraphQL: locations.
- `boulevard_list_appointments`: List appointments. List appointments at one location, optionally for one client and filtered by a query such as a date range or staff member. Each appointment includes its client, services, staff, state and cancellation. GraphQL: appointments.
- `boulevard_get_appointment`: Get one appointment. Fetch one appointment by id — time, state, notes, client, each booked service with its staff and price (in cents), cancellation details and tags. GraphQL: appointment.
- `boulevard_list_clients`: List or search clients. List the business's clients, or find them by email, id list, or a query (e.g. name = 'Jane Doe', mobilePhone = '+15551234567'). GraphQL: clients.
- `boulevard_get_client`: Get one client. Fetch one client by id, including contact details, appointment count, account balance (cents), scheduling alert, tags and notes. GraphQL: client.
- `boulevard_list_services`: List services. List the service menu — name, category, default duration (minutes) and default price (cents), and whether it is an add-on. GraphQL: services.
- `boulevard_list_staff`: List staff. List staff members with their role, locations, contact details and whether they are bookable online, optionally filtered by a query. GraphQL: staff.
- `boulevard_list_shifts`: List staff shifts. List staff working shifts at one location for a date range — clock-in/out times, weekday, availability and recurrence. GraphQL: shifts.
- `boulevard_list_timeblocks`: List timeblocks. List blocked time on staff calendars at one location (breaks, meetings, personal time). GraphQL: timeblocks.
- `boulevard_list_orders`: List orders. List checkout orders at one location with totals (cents: subtotal, discount, tax, gratuity, total, refunds), optionally filtered e.g. by closedAt range or clientId. GraphQL: orders.
- `boulevard_get_order`: Get one order. Fetch one order by id with its totals and line items (services, products, gratuity, gift cards), amounts in cents. GraphQL: order.
- `boulevard_list_products`: List products. List retail products — brand, SKU, barcode, unit price and cost (cents), category. Set include\_inactive to include retired products. GraphQL: products.
- `boulevard_list_memberships`: List memberships. List client memberships sold by the business — status (ACTIVE, PAUSED, PAST\_DUE, CANCELLED), client, price (cents), interval, term and next charge date. GraphQL: memberships.
- `boulevard_list_tags`: List tags. List the tags defined for the business (ids to use with boulevard\_add\_tag). GraphQL: tags.

### Changes data (6)

- `boulevard_create_client`: Create a client. Create a new client profile. Check boulevard\_list\_clients by email or phone first to avoid a duplicate. GraphQL: createClient.
- `boulevard_update_client`: Update a client. Change a client's name, email, mobile phone, date of birth, pronoun or external id. Only the fields you pass change. GraphQL: updateClient.
- `boulevard_create_client_note`: Add a client note. Add an internal note to a client's profile (visible to staff, e.g. formulas, preferences, allergies). GraphQL: createClientNote.
- `boulevard_update_appointment`: Update an appointment. Replace an appointment's internal notes and/or move its state to BOOKED, CONFIRMED, ARRIVED or ACTIVE (e.g. confirm, or check the client in). Does not cancel or reschedule. GraphQL: updateAppointment.
- `boulevard_create_timeblock`: Block staff time. Block time on one staff member's calendar at a location (a break, meeting or personal time) so it cannot be booked. One-off only. GraphQL: createTimeblock.
- `boulevard_add_tag`: Apply a tag. Apply an existing tag (from boulevard\_list\_tags) to a taggable record such as a client or appointment. GraphQL: addTag.

### Your UsefulAPI plan (4)

- `boulevard_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `boulevard_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Boulevard tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `boulevard_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Boulevard (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `boulevard_cancel_subscription`: Cancel the paid plan. Cancel every paid Boulevard subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run boulevard\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Boulevard in Claude or ChatGPT?

Look at appointments at a location. Check staff shifts and blocked time. Review checkout orders and totals. Check memberships and their next charge. Find, create or update a client, or add a note. See [what you can do](https://usefulapi.io/boulevard/#uses) for the details.

### Is this an official Boulevard product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Boulevard. The server calls the Boulevard API with your own Boulevard access, so it sees only the data that your account can see.

### How do I connect Boulevard to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Boulevard by UsefulAPI** and the URL `https://boulevard.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID**, **Client secret** and **Business ID**. Then turn on **Boulevard by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http boulevard https://boulevard.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/boulevard/#connect).

### How do I connect Boulevard to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Boulevard by UsefulAPI** and the URL `https://boulevard.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID**, **Client secret** and **Business ID**. Then install **Boulevard by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Boulevard MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID**, **Client secret** and **Business ID**. See [Before you connect](https://usefulapi.io/boulevard/#setup) for where to find them.

### Do I put my Boulevard key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Business ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Boulevard credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Boulevard API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Boulevard.

### Can the AI change my Boulevard data?

Yes, if you approve it. 6 of the 21 Boulevard tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`boulevard_usage_status` is free). They do not change the limits of the Boulevard API, which still apply. Each subscription covers this Boulevard server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `boulevard_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `boulevard_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `boulevard_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Boulevard tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `boulevard_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Boulevard MCP server page](https://usefulapi.io/boulevard/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
