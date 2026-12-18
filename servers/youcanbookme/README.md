# YouCanBook.me MCP server

> Manage YouCanBook.me bookings, booking pages, appointment types, team members and locations. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by YouCanBook.me).

- Server URL: https://youcanbookme.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/youcanbookme/

## Connect YouCanBook.me to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name YouCanBook.me by UsefulAPI, URL https://youcanbookme.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=YouCanBook.me%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fyoucanbookme.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http youcanbookme https://youcanbookme.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install youcanbookme@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'YouCanBook.me by UsefulAPI' https://youcanbookme.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add youcanbookme --url https://youcanbookme.usefulapi.io/mcp`, then `codex mcp login youcanbookme`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name YouCanBook.me by UsefulAPI, URL https://youcanbookme.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name YouCanBook.me by UsefulAPI, URL https://youcanbookme.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://youcanbookme.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account ID** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in YouCanBook.me → **My Account → Security** (API section; a Team-plan feature). They are used only to call the API on your behalf; the Account ID identifies your tenant and the API key is never shown to anyone.

## Example requests

- Which appointments are booked for this week?
- Show the appointment types and locations on my booking page.
- Who are the team members on my main booking page?
- Show cancelled bookings due to start this month, with customer names.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this YouCanBook.me server only.

## Tools (26)

### Read only (10)

- `youcanbookme_list_bookings`: List bookings. List bookings on your account. Unfiltered reads use GET /v1/{accountId}/bookings (10 per page). Filtered reads use GET /v1/accounts/{accountId}/bookings/query: supply after as the required start of the time range; optionally before, profileId, cancelled, searchText and maxResults (10-500). Pagination uses cursors, not page numbers: params accepts direction plus boundaryStartsAt/boundaryId for unfiltered reads, or fromBookingId for filtered reads. Returns a JSON array of bookings.
- `youcanbookme_get_booking`: Get a booking. Fetch a single booking (appointment) by id. YCBM API: GET /v1/bookings/{bookingId}. Use `fields` to select which fields to return. Returns the booking object.
- `youcanbookme_list_profiles`: List profiles (booking pages). List all profiles (booking pages) on the account. YCBM API: GET /v1/profiles. A profile is a bookable page with its own subdomain, appointment types, team members, and locations. Use `fields` to select fields (e.g. "id,title,subdomain"). Paginated via page (0-based) + maxResults. Returns a JSON array of profiles.
- `youcanbookme_get_profile`: Get a profile (booking page). Fetch a single profile (booking page) by id. YCBM API: GET /v1/profiles/{profileId}. Use `fields` to select fields, including nested sub-resources (appointmentTypes, teamMembers, locations). Returns the profile object.
- `youcanbookme_list_team_members`: List a profile's team members. List the team members configured on a profile (booking page). YCBM API: GET /v1/profiles/{profileId} with a teamMembers field selection. Returns the profile's teamMembers block (each member has id, name, email, description, pic, calendarId).
- `youcanbookme_list_appointment_types`: List a profile's appointment types. List the appointment types configured on a profile (booking page). YCBM API: GET /v1/profiles/{profileId} with an appointmentTypes field selection. Returns the profile's appointmentTypes block (each with id, name, description, slotLength, price).
- `youcanbookme_list_locations`: List a profile's locations. List the locations configured on a profile (booking page). YCBM API: GET /v1/profiles/{profileId} with a locations field selection. Returns the profile's locations block (each with id, kind, value, notes, strategy).
- `youcanbookme_list_available_accounts`: List available accounts (calendars). List the accounts/calendars available to your account — used to find the calendarId for a team member. YCBM API: GET /v1/{accountId}/availableAccounts (accountId is taken from your configured credentials). Paged with limit and offset: returns {accounts, total, returned, next\_offset}; next\_offset is null on the last page.
- `youcanbookme_request`: Raw read request. Power-user escape hatch: GET any YCBM API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Pass the FULL API path after the origin, starting with a slash, INCLUDING any query string, e.g. "/v1/bookings?maxResults=5" or "/v1/profiles". Returns the parsed JSON.
- `youcanbookme_list_booking_webhooks`: List booking webhooks of a booking page. List the booking webhooks of one profile (booking page): for each, its action\_id, event (created, cancelled, rescheduled or another YCBM anchor), the URL's host and last 4 characters (hook URLs often hold a token), HTTP method and header NAMES (values are not shown). Other notification actions (emails, SMS) are counted, not listed.

### Changes data (12)

- `youcanbookme_create_booking`: Create a booking. MUTATES YouCanBookMe data: creates a booking (appointment) on a profile. YCBM API: POST /v1/bookings (JSON). Required: profileId, startsAt, endsAt (ISO 8601 times). Optional: title, timeZone, locale, units. Complex fields like `answers` (form-field answers) and `linkFields` should be passed via the `fields` passthrough. Returns the created booking.
- `youcanbookme_update_booking`: Update a booking. MUTATES YouCanBookMe data: updates an existing booking (reschedule, rename, mark cancelled/no-show). YCBM API: PATCH /v1/bookings/{bookingId} (JSON, partial update). Set any of title/startsAt/endsAt/cancelled/noShow/timeZone/locale/units; use the `fields` passthrough for answers/linkFields or other documented fields. The path id is never sent in the body.
- `youcanbookme_cancel_booking`: Cancel a booking. MUTATES YouCanBookMe data: cancels a booking. Convenience wrapper for PATCH /v1/bookings/{bookingId} with { cancelled: true } — safer and reversible (re-activate via youcanbookme\_update\_booking cancelled=false) versus deleting. Returns the updated booking.
- `youcanbookme_update_profile`: Update a profile (booking page). MUTATES YouCanBookMe data: updates a profile's (booking page) configuration. YCBM API: PATCH /v1/profiles/{profileId} (JSON, partial update). Pass the fields to change via the `fields` passthrough (e.g. { title, subdomain, ... }) — profile fields are numerous and use YCBM's own names. The path id is never sent in the body.
- `youcanbookme_create_appointment_type`: Create an appointment type. MUTATES YouCanBookMe data: adds an appointment type to a profile. YCBM API: POST /v1/profiles/{profileId}/appointmenttypes/items (JSON). Required: name; use the `fields` passthrough for description, slotLength, price, etc. The path profileId is never sent in the body.
- `youcanbookme_update_appointment_type`: Update an appointment type. MUTATES YouCanBookMe data: updates an appointment type on a profile. YCBM API: PATCH /v1/profiles/{profileId}/appointmenttypes/items/{appointmentTypeId} (JSON, partial update). Pass changed fields (name, description, slotLength, price, ...) via the `fields` passthrough. Path ids are never sent in the body.
- `youcanbookme_create_team_member`: Add a team member. MUTATES YouCanBookMe data: adds a team member to a profile. YCBM API: POST /v1/profiles/{profileId}/teammembers/items (JSON). Required: name; calendarId links the member to a calendar (find it via youcanbookme\_list\_available\_accounts). Use the `fields` passthrough for email, description, pic, etc. The path profileId is never sent in the body.
- `youcanbookme_update_team_member`: Update a team member. MUTATES YouCanBookMe data: updates a team member on a profile. YCBM API: PATCH /v1/profiles/{profileId}/teammembers/items/{teamMemberId} (JSON, partial update). Pass changed fields (name, email, description, calendarId, ...) via the `fields` passthrough. Path ids are never sent in the body.
- `youcanbookme_create_location`: Add a location. MUTATES YouCanBookMe data: adds a location to a profile. YCBM API: POST /v1/profiles/{profileId}/locations (JSON). Required: kind (location type) and strategy (how it is assigned). Use the `fields` passthrough for value, notes, and other documented fields. The path profileId is never sent in the body.
- `youcanbookme_create_one_time_link`: Create a one-time booking link. WRITE: creates a one-time booking link (OTBL) for a profile (booking page). YCBM API: POST /v1/profiles/{profileId}/intents. Each call creates a NEW link, valid for up to 180 days. The reply holds the intent id; the customer link is https://book.youcanbook.me?i=\<intent id\>. Ask the user before calling.
- `youcanbookme_add_booking_webhook`: Add a booking webhook to a booking page. WRITE: make YouCanBookMe call a URL (a Zapier, Make or n8n webhook, or your own endpoint) each time a booking on this booking page is created, cancelled or rescheduled. One webhook action per event. YouCanBookMe sends the booking as JSON (id, ref, start, duration, time zone, name, email, phone, appointment type, team member, reschedule and cancel links) unless body\_template is given. YCBM keeps webhooks in the page's action list and replaces the WHOLE list on a change, so this tool reads every action first, sends all of them back unchanged plus the new webhook, reads the list again and checks it one to one; a failed check is reported, not undone. A change made in the YouCanBookMe dashboard in the same second can still be lost. YCBM inserts booking values as they are, so a value with a double quote makes that one JSON payload invalid; the default payload has no free-text fields to keep this rare. Ask the user before calling it. YCBM API: PATCH /v1/profiles/{profileId} {actions}.
- `youcanbookme_remove_booking_webhook`: Remove a booking webhook from a booking page. WRITE: remove ONE webhook action (by its action\_id from youcanbookme\_list\_booking\_webhooks) from a booking page. Only webhook actions can be removed; emails and SMS notifications are refused. The tool sends every other action back unchanged, reads the list again and checks it one to one; a failed check is reported, not undone. Ask the user before calling it. YCBM API: PATCH /v1/profiles/{profileId} {actions}.

### Your UsefulAPI plan (4)

- `youcanbookme_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `youcanbookme_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the YouCanBook.me tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `youcanbookme_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for YouCanBook.me (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `youcanbookme_cancel_subscription`: Cancel the paid plan. Cancel every paid YouCanBook.me subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run youcanbookme\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with YouCanBook.me in Claude or ChatGPT?

Find bookings by booking page, period or text. Check the setup of a booking page. Create a booking on a booking page. Update, reschedule, cancel or reactivate a booking. Add or change an appointment type. Add team members and locations, or update a team member. See [what you can do](https://usefulapi.io/youcanbookme/#uses) for the details.

### Is this an official YouCanBook.me product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by YouCanBook.me. The server calls the YouCanBook.me API with your own YouCanBook.me access, so it sees only the data that your account can see.

### How do I connect YouCanBook.me to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **YouCanBook.me by UsefulAPI** and the URL `https://youcanbookme.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account ID** and **API key**. Then turn on **YouCanBook.me by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http youcanbookme https://youcanbookme.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/youcanbookme/#connect).

### How do I connect YouCanBook.me to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **YouCanBook.me by UsefulAPI** and the URL `https://youcanbookme.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account ID** and **API key**. Then install **YouCanBook.me by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted YouCanBook.me MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account ID** and **API key**. See [Before you connect](https://usefulapi.io/youcanbookme/#setup) for where to find them.

### Do I put my YouCanBook.me key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account ID** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my YouCanBook.me credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the YouCanBook.me API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in YouCanBook.me.

### Can the AI change my YouCanBook.me data?

Yes, if you approve it. 12 of the 22 YouCanBook.me tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`youcanbookme_usage_status` is free). They do not change the limits of the YouCanBook.me API, which still apply. Each subscription covers this YouCanBook.me server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `youcanbookme_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `youcanbookme_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `youcanbookme_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a YouCanBook.me tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `youcanbookme_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [YouCanBook.me MCP server page](https://usefulapi.io/youcanbookme/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
