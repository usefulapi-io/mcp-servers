# OwnerRez MCP server

> Manage OwnerRez properties, bookings, guests, quotes and inquiries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OwnerRez).

- Server URL: https://ownerrez.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ownerrez/

## Connect OwnerRez to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OwnerRez by UsefulAPI, URL https://ownerrez.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OwnerRez%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fownerrez.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ownerrez https://ownerrez.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ownerrez@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OwnerRez by UsefulAPI' https://ownerrez.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ownerrez --url https://ownerrez.usefulapi.io/mcp`, then `codex mcp login ownerrez`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OwnerRez by UsefulAPI, URL https://ownerrez.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OwnerRez by UsefulAPI, URL https://ownerrez.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ownerrez.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OwnerRez Personal Access Token** and **OwnerRez login email**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a Personal Access Token in OwnerRez → **Settings → API Access**. Pair it with the login email that owns it.

## Example requests

- Which bookings are arriving at our rental properties in the next 7 days?
- List the most recent payments received, with amounts and dates.
- Show the most recent guest inquiries and which property each is for.
- Create a quote for the Lake Cabin from June 5 to June 10 for Jane Smith.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this OwnerRez server only.

## Tools (29)

### Read only (19)

- `ownerrez_get_me`: Get current user. Return the authenticated OwnerRez user (verifies your credentials).
- `ownerrez_list_properties`: List properties. List rental properties. OwnerRez API: GET /v2/properties. Returns the pageable envelope { items, count, limit, offset, next\_page\_url }.
- `ownerrez_get_property`: Get a property. Fetch a single property by id (includes time\_zone).
- `ownerrez_list_bookings`: List bookings. List bookings (reservations). OwnerRez API: GET /v2/bookings. Filter by property, date range, changed-since, and status; opt into embedded charges/guest/tags. Returns { items, count, limit, offset, next\_page\_url }.
- `ownerrez_get_booking`: Get a booking. Fetch a single booking by id. OwnerRez API: GET /v2/bookings/{id}. Opt into embedded charges/guest/tags.
- `ownerrez_list_guests`: List guests. List guests (contacts). OwnerRez API: GET /v2/guests. NOTE: OwnerRez REQUIRES either `q` (search) or `created_since_utc` on this endpoint. Returns { items, count, limit, offset, next\_page\_url }.
- `ownerrez_get_guest`: Get a guest. Fetch a single guest (contact) by id.
- `ownerrez_list_quotes`: List quotes. List quotes. OwnerRez API: GET /v2/quotes. Returns { items, count, limit, offset, next\_page\_url }. Use the `params` passthrough for documented filters (e.g. property\_id, guest\_id).
- `ownerrez_get_quote`: Get a quote. Fetch a single quote by id.
- `ownerrez_list_listings`: List listings. List channel listings (a property's presence on a listing site such as Airbnb/Vrbo). OwnerRez API: GET /v2/listings. Returns { items, count, limit, offset, next\_page\_url }.
- `ownerrez_get_listing`: Get a listing. Fetch a single channel listing by id.
- `ownerrez_list_listing_sites`: List listing sites. List the listing sites (channels, e.g. Airbnb, Vrbo) known to OwnerRez.
- `ownerrez_list_owners`: List owners. List property owners. OwnerRez API: GET /v2/owners. Returns { items, count, limit, offset, next\_page\_url }.
- `ownerrez_list_inquiries`: List inquiries. List guest inquiries (pre-booking leads). OwnerRez API: GET /v2/inquiries. Use `params` for documented filters.
- `ownerrez_list_messages`: List messages. List messages from guest-communication threads. OwnerRez API: GET /v2/messages. Use `params` for documented filters (e.g. booking\_id).
- `ownerrez_list_payments`: List payments. List payments. OwnerRez API: GET /v2/payments. Use `params` for documented filters (e.g. booking\_id, since\_utc).
- `ownerrez_get_payment`: Get a payment. Fetch a single payment by id.
- `ownerrez_list_field_definitions`: List custom-field definitions. List custom-field definitions available in the account (the schema for custom fields on properties/bookings/guests).
- `ownerrez_request`: Raw read request. Power-user escape hatch: GET any OwnerRez API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Pass the FULL API path after the host, starting with a slash, INCLUDING any query string, e.g. "/v2/propertysearch?query=beach" or "/v2/bookings/123". Returns the parsed JSON.

### Changes data (6)

- `ownerrez_create_guest`: Create a guest. MUTATES OwnerRez data: creates a new guest (contact). OwnerRez API: POST /v2/guests (JSON). Emails/phones/addresses are arrays of objects — pass them via the `fields` passthrough (e.g. email\_addresses:\[{address:"a@b.com"}\]). Returns the created guest.
- `ownerrez_update_guest`: Update a guest. MUTATES OwnerRez data: updates an existing guest. OwnerRez API: PATCH /v2/guests/{id} (JSON — only included fields change). Use the `fields` passthrough for arrays (email\_addresses/phones/addresses) and any other documented field.
- `ownerrez_create_booking`: Create a booking. MUTATES OwnerRez data: creates a new booking (reservation). OwnerRez API: POST /v2/bookings (JSON). A booking ties a guest to a property for a date range; the exact charge/quote shape is account-specific, so pass extra documented fields via `fields`. Returns the created booking.
- `ownerrez_update_booking`: Update a booking. MUTATES OwnerRez data: updates an existing booking. OwnerRez API: PATCH /v2/bookings/{id} (JSON — only included fields change). Use the `fields` passthrough for any documented field (dates, guest counts, notes, status).
- `ownerrez_create_quote`: Create a quote. MUTATES OwnerRez data: creates a quote for a property + date range (the pre-booking pricing document). OwnerRez API: POST /v2/quotes (JSON). The full quote/charge shape is account-specific — pass extra documented fields via `fields`. Returns the created quote.
- `ownerrez_create_message`: Create a message. MUTATES OwnerRez data: posts a message into a guest-communication thread. OwnerRez API: POST /v2/messages (JSON). The exact thread/booking linkage is account-specific — pass extra documented fields (e.g. thread\_id, booking\_id) via `fields`. Returns the created message.

### Your UsefulAPI plan (4)

- `ownerrez_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ownerrez_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OwnerRez tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ownerrez_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OwnerRez (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ownerrez_cancel_subscription`: Cancel the paid plan. Cancel every paid OwnerRez subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ownerrez\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OwnerRez in Claude or ChatGPT?

See upcoming arrivals and booking details. Review guest inquiries and messages. Check recent payments and quotes. Create quotes or bookings and add or update guests. Update a booking or reply in a guest thread. See [what you can do](https://usefulapi.io/ownerrez/#uses) for the details.

### Is this an official OwnerRez product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OwnerRez. The server calls the OwnerRez API with your own OwnerRez access, so it sees only the data that your account can see.

### How do I connect OwnerRez to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OwnerRez by UsefulAPI** and the URL `https://ownerrez.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **OwnerRez Personal Access Token** and **OwnerRez login email**. Then turn on **OwnerRez by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ownerrez https://ownerrez.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ownerrez/#connect).

### How do I connect OwnerRez to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OwnerRez by UsefulAPI** and the URL `https://ownerrez.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **OwnerRez Personal Access Token** and **OwnerRez login email**. Then install **OwnerRez by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OwnerRez MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **OwnerRez Personal Access Token** and **OwnerRez login email**. See [Before you connect](https://usefulapi.io/ownerrez/#setup) for where to find them.

### Do I put my OwnerRez key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OwnerRez Personal Access Token** and **OwnerRez login email**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OwnerRez credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OwnerRez API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OwnerRez.

### Can the AI change my OwnerRez data?

Yes, if you approve it. 6 of the 25 OwnerRez tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ownerrez_usage_status` is free). They do not change the limits of the OwnerRez API, which still apply. Each subscription covers this OwnerRez server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ownerrez_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ownerrez_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ownerrez_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OwnerRez tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ownerrez_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OwnerRez MCP server page](https://usefulapi.io/ownerrez/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
