# Bookeo MCP server

> Check Bookeo availability and manage bookings, holds and customers; read payments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bookeo).

- Server URL: https://bookeo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bookeo/

## Connect Bookeo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bookeo by UsefulAPI, URL https://bookeo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bookeo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbookeo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bookeo https://bookeo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bookeo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bookeo by UsefulAPI' https://bookeo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bookeo --url https://bookeo.usefulapi.io/mcp`, then `codex mcp login bookeo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bookeo by UsefulAPI, URL https://bookeo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bookeo by UsefulAPI, URL https://bookeo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bookeo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bookeo API key** and **Application secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The Bookeo API needs a paid Bookeo subscription. To get both keys: **1)** create a free Bookeo [developer account](https://www.bookeo.com/api/setup/) and register an application — its **secret key** is shown there; **2)** have the business account owner open the app's **Authorization URL** and grant permissions (e.g. `bookings_rwd_all,customers_rw_all,payments_r_all,availability_r`) — Bookeo then issues the per-account **API key**. Your keys are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which of my tours have open seats next Saturday?
- List all bookings starting this week with the customer names.
- How much payment did we receive last month, split by payment method?
- Find the customer Jane Smith and show her past bookings and any no-shows.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bookeo server only.

## Tools (25)

### Read only (15)

- `bookeo_get_api_key_info`: Get API key info. Show which Bookeo account the credentials belong to and which permissions were granted (e.g. bookings\_rw\_all, customers\_r\_all, availability\_r). A cheap way to confirm the setup works.
- `bookeo_get_business`: Get the business. Get the business's name, contact details, address, website and description.
- `bookeo_list_products`: List products. List the bookable products (tours, classes, courses, appointments) with their ids, type (fixed, fixedCourse, flexibleTime), duration, participant limits per people category, default rates and options.
- `bookeo_list_people_categories`: List people categories. List the participant categories the account uses (default Adults/Children/Infants plus custom ones like Students), with their ids and seats taken. Needed for peopleNumbers.
- `bookeo_list_resources`: List resources. List resource types and their resources (guides, instructors, rooms, boats...) with ids.
- `bookeo_get_availability_slots`: Get availability slots. List available slots (eventId, start/end, seats available) for fixed and fixedCourse products in a time window of at most 31 days. Not for flexibleTime products — use bookeo\_search\_matching\_slots for those.
- `bookeo_search_matching_slots`: Search matching slots. Find slots that can take a given party (participant counts per category, options, resources), with an estimated price. Works for all product types, including flexibleTime appointments. Window max 31 days. To page through results pass only pageNavigationToken (+ pageNumber). Read-only.
- `bookeo_list_bookings`: List bookings. List bookings by start time (startTime+endTime) and/or by last change (lastUpdatedStartTime+lastUpdatedEndTime) — at least one pair is required, each spanning at most 31 days. Optionally filter by product, include canceled bookings, and expand customer/participant details.
- `bookeo_get_booking`: Get a booking. Get one booking by its booking number: product, times, participants, options, price, paid amount, status (canceled/accepted/noShow).
- `bookeo_list_booking_payments`: List a booking's payments. List the payments (and refunds, as negative amounts) received for one booking.
- `bookeo_list_customers`: List customers. List or search customers — by name, firstName, lastName or emailAddress — optionally only members/non-members or those created since a date.
- `bookeo_get_customer`: Get a customer. Get one customer: contact details, next/previous booking, number of bookings, cancellations and no-shows, membership and store credit.
- `bookeo_list_customer_bookings`: List a customer's bookings. List one customer's bookings, optionally between two dates.
- `bookeo_list_payments`: List payments. List payments received in a time period, optionally by payment method. Refunds are included with a negative amount.
- `bookeo_get_payment`: Get a payment. Get one payment: amount, method, reason, received time, customer and gateway transaction id.

### Changes data (6)

- `bookeo_create_hold`: Hold seats (price check). Temporarily reserve the seats/resources for a draft booking (default 300 s, max 600 s) and get the FINAL price, taxes and amount payable. The recommended step before bookeo\_create\_booking: pass the returned hold id as previousHoldId there. Holds expire automatically.
- `bookeo_create_booking`: Create a booking. Create a confirmed booking for an existing customer (customerId) or a new one (customer). fixed/fixedCourse products need an eventId from the availability tools; flexibleTime products take eventId or startTime. Pass previousHoldId to convert a hold. Does NOT record any payment. Reversible with bookeo\_cancel\_booking.
- `bookeo_update_booking`: Update a booking. Change an existing booking — reschedule (eventId or startTime/endTime), change participant counts, options, resources or external reference. Fetches the current booking and sends it back with only your changes applied (Bookeo's PUT takes the full booking). Bookeo: GET then PUT /bookings/{bookingNumber}.
- `bookeo_cancel_booking`: Cancel a booking. Cancel a booking. It stays in the system (visible with includeCanceled) but frees its seats. The account's cancellation policy is NOT applied, so no cancellation fee is charged.
- `bookeo_create_customer`: Create a customer. Create a customer record. Not needed before booking — bookeo\_create\_booking can create the customer inline.
- `bookeo_update_customer`: Update a customer. Update a customer's contact details. Fetches the current record and sends it back with only your changes applied (Bookeo's PUT takes the full customer). Bookeo: GET then PUT /customers/{id}.

### Your UsefulAPI plan (4)

- `bookeo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bookeo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bookeo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bookeo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bookeo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bookeo_cancel_subscription`: Cancel the paid plan. Cancel every paid Bookeo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bookeo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bookeo in Claude or ChatGPT?

Find open seats on tours and classes. List bookings in a date range. Check payments received. Look up a customer and their bookings. Hold seats and create a booking. Reschedule or cancel a booking. See [what you can do](https://usefulapi.io/bookeo/#uses) for the details.

### Is this an official Bookeo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bookeo. The server calls the Bookeo API with your own Bookeo access, so it sees only the data that your account can see.

### How do I connect Bookeo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bookeo by UsefulAPI** and the URL `https://bookeo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bookeo API key** and **Application secret key**. Then turn on **Bookeo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bookeo https://bookeo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bookeo/#connect).

### How do I connect Bookeo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bookeo by UsefulAPI** and the URL `https://bookeo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bookeo API key** and **Application secret key**. Then install **Bookeo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bookeo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bookeo API key** and **Application secret key**. See [Before you connect](https://usefulapi.io/bookeo/#setup) for where to find them.

### Do I put my Bookeo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bookeo API key** and **Application secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bookeo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bookeo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bookeo.

### Can the AI change my Bookeo data?

Yes, if you approve it. 6 of the 21 Bookeo tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bookeo_usage_status` is free). They do not change the limits of the Bookeo API, which still apply. Each subscription covers this Bookeo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bookeo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bookeo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bookeo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bookeo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bookeo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bookeo MCP server page](https://usefulapi.io/bookeo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
