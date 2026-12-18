# ROLLER MCP server

> Search bookings, check availability, and read guests, waivers and payments in ROLLER. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ROLLER).

- Server URL: https://roller.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/roller/

## Connect ROLLER to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ROLLER by UsefulAPI, URL https://roller.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ROLLER%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Froller.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http roller https://roller.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install roller@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ROLLER by UsefulAPI' https://roller.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add roller --url https://roller.usefulapi.io/mcp`, then `codex mcp login roller`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ROLLER by UsefulAPI, URL https://roller.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ROLLER by UsefulAPI, URL https://roller.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://roller.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API client ID**, **API client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in ROLLER Venue Manager under **Settings → Integrations → API keys → Create client key**. The ROLLER API add-on must be active for your venue. One key belongs to one venue: connect each venue with its own key. Keys from the Playground test venue only work with the Playground choice. This server reads data only and never changes anything in ROLLER.

## Example requests

- Which bookings do we have on Saturday, and how many guests are booked in?
- Is the Birthday Party product available on 14 March, and how many spots are left?
- Show yesterday's payments and revenue entries.
- Find the booking for Andrew Smith and show its tickets and what he paid.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ROLLER server only.

## Tools (46)

### Read only (42)

- `roller_get_venue`: Get venue. Get the venue the API key belongs to: name, time zone, currency, country, taxes, fees and venue groups. Read only.
- `roller_search_bookings`: Search bookings. Search the 100 most recent bookings by keywords (name, ticket id, guest name, email or phone), by booking date, by session start time, by product ids or by resource ids. At least one filter is required. Product ids and resource ids need a date. Read only.
- `roller_get_booking`: Get booking. Get one booking: status, guest, items, tickets, modifiers, totals and payments. Read only.
- `roller_get_booking_form_responses`: Get booking form responses. Get the form questions and answers captured on a booking. Read only.
- `roller_get_company`: Get company. Get a company profile of the venue: contact, address, tax and registration numbers. Read only.
- `roller_list_products`: List products. List the products of the venue with prices, dates and settings. The data changes rarely: ask for it sparingly. Read only.
- `roller_get_product_availability`: Get product availability. Get the products that are available on one date, with capacity and session times. Read only.
- `roller_get_product_availability_calendar`: Get product availability calendar. Get the availability status of each day of one month for one product: available, filling, soldOut, notAvailable or onlineSalesClosed. Read only.
- `roller_get_price_rules`: Get price rules. List the active time-based price rules of the venue: the price tiers and when each tier applies. Read only.
- `roller_list_segments`: List guest segments. List the guest segments set up for the venue (id and name). Read only.
- `roller_get_guest`: Get guest. Get one guest record: name, email, phone, address, marketing consent and flags. Read only.
- `roller_get_guest_multi_passes`: Get guest multi-passes. Get the multi-pass balances of one guest: uses remaining, expiry and exhaustion status. Read only.
- `roller_get_signed_waiver`: Get signed waiver. Get one waiver signed by a guest: signer, validity and dates. Read only.
- `roller_get_signed_waiver_form_responses`: Get signed waiver form responses. Get the form questions and answers captured on a signed waiver. Read only.
- `roller_get_discount`: Get discount. Get one discount configuration: amount or percent off, products, channels, dates and usage limit. Read only.
- `roller_list_modifier_groups`: List modifier groups. List the modifier groups of the venue with their modifiers. Filter by group name text or by a stock product. Read only.
- `roller_get_modifier_group`: Get modifier group. Get one modifier group with its modifiers and linked products. Read only.
- `roller_get_gift_card_balance`: Get gift card balance. Get the balance, initial value and expiry date of a gift card by its number. This sends a read request and changes nothing. Read only.
- `roller_report_bookings`: Report bookings. List the bookings and their items whose booking was created or modified on one day (the filter is the booking modified date). Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_tickets`: Report tickets. List the tickets (passes, session passes, recurring passes and memberships) of bookings that were created or modified on one day (the filter is the booking modified date, not the ticket date). Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_gift_cards`: Report gift cards. List the gift cards created or modified on one day (the filter is the modified date). Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_guests`: Report guests. List the guest records created or modified on one day (the filter is the modified date). Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_attendance`: Report attendance. List the attendance records of one day: check-ins when a booking item is redeemed. Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_signed_waivers`: Report signed waivers. List the signed waiver records created or modified on one day (the filter is the modified date, so an older waiver can appear when it changes). Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_booking_signed_waivers`: Report booking signed waivers. List which signed waivers belong to which bookings and tickets, for records created or modified on one day (the filter is the modified date). Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_payments`: Report payments. List the payments made against bookings on one day. Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_revenue_entries`: Report revenue entries. List the revenue entries of one day (funds received and recognised revenue, by entry date). The page size is fixed at 100 by ROLLER. Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_gx_scores`: Report guest experience scores. List the guest experience (GX) score responses created or modified on one day (the filter is the modified date). Reporting API: one day per call (the daily batch export). Not for real-time use. Read only.
- `roller_report_till_reconciliations`: Report till reconciliations. List the point of sale till reconciliations closed on one day. Reporting API: one day per call. Read only.
- `roller_report_membership_redemptions`: Report membership redemptions. List the membership redemptions of one day, optionally for one booking. Reporting API: one day per call. Not for real-time use. Read only.
- `roller_report_membership_statuses`: Report membership statuses. List the membership status changes of one day, optionally for one booking. Reporting API: one day per call. Not for real-time use. Read only.
- `roller_report_membership_credits`: Report membership credits. List the credits issued against memberships on one day, optionally for one booking. Reporting API: one day per call. Not for real-time use. Read only.
- `roller_report_guest_segment_members`: Report guest segment members. List the guests whose membership of one segment changed on one day. Reporting API: one day per call. Read only.
- `roller_report_products`: Report products. List all products, parent and variation products together. Reporting API: all records, in pages. Read only.
- `roller_report_modifiers`: Report modifiers. List all modifiers with their group and amount. Reporting API: all records, in pages. Read only.
- `roller_report_discounts`: Report discounts. List all discounts the venue offers (the setup, not the usage). Reporting API: all records, in pages. Read only.
- `roller_report_resources`: Report resources. List all resources (formerly locations). Reporting API: all records, in pages. Read only.
- `roller_report_devices`: Report devices. List the point of sale, kiosk and check-in scanner devices. Reporting API: all records, in pages. Read only.
- `roller_report_staff`: Report staff. List the active staff accounts (name, email, role, lock status). Reporting API: all records, in pages. Read only.
- `roller_report_roles`: Report roles. List the staff roles. Reporting API: all records, in pages. Read only.
- `roller_report_waivers`: Report waivers. List the waiver terms and settings, active and past (not the signed waivers). Reporting API: all records, in pages. Read only.
- `roller_report_reporting_categories`: Report reporting categories. List the reporting categories with their general ledger codes and product ids. Reporting API. Read only.

### Your UsefulAPI plan (4)

- `roller_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `roller_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ROLLER tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `roller_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ROLLER (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `roller_cancel_subscription`: Cancel the paid plan. Cancel every paid ROLLER subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run roller\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ROLLER in Claude or ChatGPT?

Find the bookings for a day or a guest. Check what is available on a date. Review yesterday's payments and revenue. Check a guest's form answers and multi-pass balance. Check a signed waiver before a session. Check a gift card balance. See [what you can do](https://usefulapi.io/roller/#uses) for the details.

### Is this an official ROLLER product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ROLLER. The server calls the ROLLER API with your own ROLLER access, so it sees only the data that your account can see.

### How do I connect ROLLER to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ROLLER by UsefulAPI** and the URL `https://roller.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API client ID**, **API client secret** and **Environment**. Then turn on **ROLLER by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http roller https://roller.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/roller/#connect).

### How do I connect ROLLER to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ROLLER by UsefulAPI** and the URL `https://roller.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API client ID**, **API client secret** and **Environment**. Then install **ROLLER by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ROLLER MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API client ID**, **API client secret** and **Environment**. See [Before you connect](https://usefulapi.io/roller/#setup) for where to find them.

### Do I put my ROLLER key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API client ID**, **API client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ROLLER credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ROLLER API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ROLLER.

### Can the AI change my ROLLER data?

All 42 ROLLER tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`roller_usage_status` is free). They do not change the limits of the ROLLER API, which still apply. Each subscription covers this ROLLER server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `roller_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `roller_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `roller_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ROLLER tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `roller_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ROLLER MCP server page](https://usefulapi.io/roller/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
