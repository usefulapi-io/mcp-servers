# Gingr MCP server

> Read Gingr reservations, owners, pets, check-ins, invoices and timeclock for your pet-care business. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gingr).

- Server URL: https://gingr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gingr/

## Connect Gingr to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gingr by UsefulAPI, URL https://gingr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gingr%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgingr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gingr https://gingr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gingr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gingr by UsefulAPI' https://gingr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gingr --url https://gingr.usefulapi.io/mcp`, then `codex mcp login gingr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gingr by UsefulAPI, URL https://gingr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gingr by UsefulAPI, URL https://gingr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gingr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gingr subdomain** and **Gingr API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the first part of the address you sign in to Gingr at (`acme` for `https://acme.gingrapp.com`). Find the key in Gingr → **Reports & More → Users → Edit User → API Keys**; the user's group needs the **Can Access API** permission. The API only sees the location that user is logged into. Your key is used only to call the Gingr API on your behalf; it is never shown to anyone.

## Example requests

- Which pets are checked in at our facility right now, and who owns them?
- How many check-ins and check-outs do we have today?
- Show all boarding reservations for next week.
- Which reservations were cancelled in the last two weeks?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Gingr business, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Gingr business, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Gingr business, 1,000,000 tool calls / month

Each paid plan covers this Gingr server only.

## Tools (29)

### Read only (25)

- `gingr_list_locations`: List locations. List the locations (facilities) of this Gingr app, as id (value) + name (label). Good first call: most other tools take a location\_id.
- `gingr_list_reservation_types`: List reservation types. List the reservation types (services such as boarding, daycare, grooming, training) with their ids. Use the ids to filter reservations or to read a type's add-on services.
- `gingr_list_services_by_type`: List add-on services of a reservation type. List the additional services (add-ons) allowed for a reservation type, e.g. baths or nail trims on a boarding stay.
- `gingr_list_reference`: List reference data. List one kind of reference data of this Gingr app: species, breeds, temperaments, vets (veterinarians with details), retail\_items (retail items for sale) or immunization\_types (of one species; needs species\_id). Paged. Gingr: GET /api/v1/get\_species | get\_breeds | get\_temperaments | get\_vets | get\_all\_retail\_items | get\_immunization\_types.
- `gingr_list_reservations`: List reservations in a date range. List all reservations (boarding, daycare, grooming, training…) between two dates, at most 30 days apart (Gingr's limit). Paged: total, next\_offset, items. Gingr: POST /api/v1/reservations (checked\_in=false).
- `gingr_list_checked_in`: List pets checked in now. List the reservations that are checked in right now (the pets currently on site). Paged. Gingr: POST /api/v1/reservations (checked\_in=true).
- `gingr_get_daily_summary`: Get the day's check-in / check-out summary. Get the summary of reservations for one date: number of check-ins, check-outs and overnights (the widget at the top of the Gingr dashboard).
- `gingr_get_whiteboard`: Get today's arrivals and departures (whiteboard). Get the pets checking in and checking out today at a location, by reservation type, with owner/pet names, times, run and status (Gingr's Digital Whiteboard).
- `gingr_list_owner_reservations`: List an owner's reservations. List the reservations of one owner (customer), optionally only pending requests, current, future, past or wait-listed ones, by dates, types or pets. Only the location the API user is logged into is included (Gingr).
- `gingr_list_animal_reservations`: List a pet's reservations. List the reservations of one animal (pet), optionally only pending requests, current, future, past or wait-listed ones, by dates or types. Only the location the API user is logged into is included (Gingr).
- `gingr_list_cancelled_reservations`: List recently cancelled reservations. List the reservations that were cancelled between two dates (at most 31 days apart). Paged.
- `gingr_get_reservation_estimate`: Get a reservation's cost estimate. Get the estimated cost of an existing (future) reservation.
- `gingr_list_owners`: List owners (customers). List owners (pet parents / customers) with contact details, balance and reservation counts, optionally filtered by exact first/last name, email, cell phone, ZIP or home location. Paged. Gingr: GET /api/v1/owners (filters as params\[\<field\>\]). Passwords and payment-card references are removed.
- `gingr_get_owner`: Get an owner. Get one owner (customer) record by exactly one of: owner id, one of their pets' id, one of their reservations' id, cell phone or email. Gingr: GET /api/v1/owner. Passwords and payment-card references are removed.
- `gingr_list_new_modified_owners`: List new or changed owners. List the owners (customers) created or modified between two dates (at most 366 days apart). Paged.
- `gingr_list_animals`: List animals (pets). List animals (pets) with species, breed, birthday, weight, owner and notes, optionally filtered by owner, exact name, species or breed. Paged. Gingr: GET /api/v1/animals (filters as params\[\<field\>\]).
- `gingr_get_animal_immunizations`: Get a pet's immunization records. Get the immunization (vaccination) records of one animal, with expiration dates.
- `gingr_get_animal_feeding`: Get a pet's feeding instructions. Get the feeding information of one animal (food, amounts, schedule).
- `gingr_get_animal_medications`: Get a pet's medications. Get the medication information of one animal (medications, doses, schedule).
- `gingr_list_invoices`: List invoices or estimates. List invoices (complete=true) or estimates (complete=false, Gingr's default) created on or after 2019-08-01, optionally closed only and by date range. Paged by Gingr: per\_page + start (the 1-based number of the first result; the next page starts at start + per\_page).
- `gingr_get_transaction`: Get a POS transaction. Get one point-of-sale transaction with its items and payment details (card numbers, processor references and auth codes are removed).
- `gingr_list_subscriptions`: List subscriptions (packages). List recurring subscriptions (membership packages), optionally of one owner, location or package, by billing day, including cancelled ones if asked. Paged by Gingr (limit + offset).
- `gingr_get_subscription`: Get a subscription. Get one subscription (membership package) by id.
- `gingr_get_timeclock_report`: Get the staff timeclock report. Get staff timeclock records (clock-ins/outs, hours) at a location between two dates (at most 31 days apart).
- `gingr_list_report_card_files`: List recent report card files. List recently uploaded report card files (photos and videos shared with pet parents), newest first.

### Your UsefulAPI plan (4)

- `gingr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gingr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gingr tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gingr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gingr (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gingr_cancel_subscription`: Cancel the paid plan. Cancel every paid Gingr subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gingr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gingr in Claude or ChatGPT?

See which pets are on site and today's arrivals. List reservations for a period or cancelled ones. Look up an owner, their pets and reservations. Check a pet's vaccinations, feeding and medications. Review invoices, estimates and package subscriptions. Check staff hours on the timeclock. See [what you can do](https://usefulapi.io/gingr/#uses) for the details.

### Is this an official Gingr product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gingr. The server calls the Gingr API with your own Gingr access, so it sees only the data that your account can see.

### How do I connect Gingr to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gingr by UsefulAPI** and the URL `https://gingr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gingr subdomain** and **Gingr API key**. Then turn on **Gingr by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gingr https://gingr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gingr/#connect).

### How do I connect Gingr to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gingr by UsefulAPI** and the URL `https://gingr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gingr subdomain** and **Gingr API key**. Then install **Gingr by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gingr MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gingr subdomain** and **Gingr API key**. See [Before you connect](https://usefulapi.io/gingr/#setup) for where to find them.

### Do I put my Gingr key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gingr subdomain** and **Gingr API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gingr credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gingr API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gingr.

### Can the AI change my Gingr data?

All 25 Gingr tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gingr_usage_status` is free). They do not change the limits of the Gingr API, which still apply. Each subscription covers this Gingr server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gingr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gingr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gingr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gingr tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gingr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gingr MCP server page](https://usefulapi.io/gingr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
