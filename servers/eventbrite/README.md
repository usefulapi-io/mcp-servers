# Eventbrite MCP server

> Manage Eventbrite events, ticket classes, venues and discounts; read attendees, orders and reports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Eventbrite).

- Server URL: https://eventbrite.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/eventbrite/

## Connect Eventbrite to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Eventbrite by UsefulAPI, URL https://eventbrite.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Eventbrite%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feventbrite.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http eventbrite https://eventbrite.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install eventbrite@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Eventbrite by UsefulAPI' https://eventbrite.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add eventbrite --url https://eventbrite.usefulapi.io/mcp`, then `codex mcp login eventbrite`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Eventbrite by UsefulAPI, URL https://eventbrite.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Eventbrite by UsefulAPI, URL https://eventbrite.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://eventbrite.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Eventbrite account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

You can remove this access any time in Eventbrite → **Account Settings → Developer Links → API Keys**, or by changing your Eventbrite password.

## Example requests

- How many tickets have I sold for each of my upcoming events?
- Show gross and net sales for my spring workshop over the last month.
- Who has registered for my next event, with their email addresses?
- Which discount codes have been used, and how many times each?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Eventbrite server only.

## Tools (32)

### Read only (17)

- `eventbrite_get_me`: Get my user. Fetch the Eventbrite user the token belongs to (name, emails). A cheap way to confirm the token works.
- `eventbrite_list_organizations`: List my organizations. List the organizations you are a member of. Almost every other tool needs an organization\_id from here.
- `eventbrite_list_events`: List an organization's events. List the events of an organization, filterable by status, name and past/upcoming. Default 25 events per page; follow pagination.continuation for more.
- `eventbrite_get_event`: Get an event. Fetch one event: name, summary, start/end, status, capacity, venue\_id, listing settings. Use expand=venue,ticket\_classes for more.
- `eventbrite_get_event_description`: Get an event's full description. Fetch the fully rendered HTML description of an event (summary plus the page modules).
- `eventbrite_get_structured_content`: Get the long description modules. Read an event's long description as modules (text HTML, image ids, video links) in the exact form eventbrite\_set\_event\_description accepts, plus its version (pass it as based\_on\_version). Use it before changing the long description, because a write replaces all modules. Eventbrite: GET /events/{event\_id}/structured\_content/edit/?purpose=listing (latest working version).
- `eventbrite_list_ticket_classes`: List an event's ticket classes. List the ticket types of an event with price, capacity, quantity\_sold and sales window.
- `eventbrite_list_venues`: List an organization's venues. List the saved venues of an organization, with address and capacity.
- `eventbrite_list_attendees`: List attendees. List attendees (one per sold ticket) of one event OR of all of an organization's events. Each attendee carries checked\_in, cancelled, refunded, status, ticket\_class\_name, profile and barcodes (status unused/used). Pass exactly one of event\_id / organization\_id.
- `eventbrite_get_attendee`: Get an attendee. Fetch one attendee of an event, including check-in state (checked\_in, barcodes\[\].status), answers and cost breakdown.
- `eventbrite_list_orders`: List orders. List orders of one event OR of all of an organization's events: buyer name/email, status, costs. Pass exactly one of event\_id / organization\_id.
- `eventbrite_get_order`: Get an order. Fetch one order. Use expand=attendees,event to include its tickets and event.
- `eventbrite_list_discounts`: List discounts. Search an organization's discounts and access codes, with quantity\_sold. scope=event = one event's discounts (needs event\_id); multi\_events = cross-event discounts (no event\_id); user = discounts that can be used for one event (also needs event\_id: Eventbrite rejects user without it). For all of an organization's codes, query multi\_events plus event for each event.
- `eventbrite_get_capacity`: Get an event's capacity. Fetch the event capacity tier: capacity\_total, capacity\_sold, capacity\_pending, quantity\_total and capacity holds.
- `eventbrite_list_inventory_tiers`: List an event's inventory tiers. List the inventory tiers of a tiered or reserved-seating event, with quantity\_total, quantity\_sold, quantity\_pending and linked ticket\_class\_ids.
- `eventbrite_get_sales_report`: Get a sales report. Sales report for one or more events: gross, net, fees, royalty and quantity per time bucket, optionally grouped (by ticket, payment method, country, ...). Needs the organization\_id that owns the events. Eventbrite: GET /organizations/{organization\_id}/reports/sales/ (the old user-level /reports/sales/ is refused for organization accounts).
- `eventbrite_get_attendee_report`: Get an attendee report. Attendee report for one or more events: number of attendees and orders per time bucket, optionally grouped.

### Changes data (11)

- `eventbrite_create_event`: Create a draft event. Create a new event as a DRAFT (not visible or on sale until eventbrite\_publish\_event). Add tickets with eventbrite\_create\_ticket\_class before publishing. summary is the 140-character summary; set the long description afterwards with eventbrite\_set\_event\_description.
- `eventbrite_update_event`: Update an event. Change fields of an existing event; only the fields you pass are sent. Changing start/end needs timezone too. The long description is set with eventbrite\_set\_event\_description.
- `eventbrite_set_event_description`: Set the long event description. Set an event's long description (the page content below the 140-character summary): text with simple HTML, images and YouTube/Vimeo videos. It REPLACES the whole long description with the modules you pass and publishes it at once (also on a live event), so first read the current modules with eventbrite\_get\_structured\_content and pass back the ones to keep. The short summary stays eventbrite\_update\_event's summary. Eventbrite: POST /events/{event\_id}/structured\_content/{next version}/ (publish=true, purpose=listing).
- `eventbrite_copy_event`: Copy an event. Duplicate an event (tickets, payment options, refund policy, tax settings) into a new event with a new ID, optionally with a new name and dates.
- `eventbrite_publish_event`: Publish an event. Make a draft event live so tickets go on sale. Needs a name, organizer, at least one ticket class and valid payment options. Undo with eventbrite\_unpublish\_event while there are no orders.
- `eventbrite_unpublish_event`: Unpublish an event. Take a published event back to unpublished. Only allowed while it has no pending or completed orders (or, for paid events, once completed and paid out).
- `eventbrite_create_ticket_class`: Create a ticket class. Add a ticket type to an event. Paid: set cost like "USD,2500" and capacity. Free: free=true and capacity.
- `eventbrite_update_ticket_class`: Update a ticket class. Change a ticket type (name, price, capacity, sales window, visibility); only the fields you pass are sent. The price cannot change after tickets are sold.
- `eventbrite_create_venue`: Create a venue. Save a new venue under an organization, to use as an event's venue\_id.
- `eventbrite_create_discount`: Create a discount or access code. Create a promo code (type=coded), a public discount (type=public, single event) or an access code that unlocks hidden tickets (type=access). Scope: event\_id (+ticket\_class\_ids) for one event, ticket\_group\_id for a group, neither for all the organization's events.
- `eventbrite_update_discount`: Update a discount. Change a discount or access code (amount, uses, dates, scope); only the fields you pass are sent.

### Your UsefulAPI plan (4)

- `eventbrite_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `eventbrite_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Eventbrite tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `eventbrite_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Eventbrite (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `eventbrite_cancel_subscription`: Cancel the paid plan. Cancel every paid Eventbrite subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run eventbrite\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Eventbrite in Claude or ChatGPT?

Check ticket sales and capacity of events. See who registered and who checked in. Review orders and buyers. Check, create or change discount codes. Create a draft event with tickets and publish it. Copy or change an existing event. See [what you can do](https://usefulapi.io/eventbrite/#uses) for the details.

### Is this an official Eventbrite product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Eventbrite. The server calls the Eventbrite API with your own Eventbrite access, so it sees only the data that your account can see.

### How do I connect Eventbrite to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Eventbrite by UsefulAPI** and the URL `https://eventbrite.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Eventbrite** login page: sign in and approve the access. Then turn on **Eventbrite by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http eventbrite https://eventbrite.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/eventbrite/#connect).

### How do I connect Eventbrite to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Eventbrite by UsefulAPI** and the URL `https://eventbrite.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Eventbrite** login page: sign in and approve the access. Then install **Eventbrite by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Eventbrite MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An Eventbrite account. You sign in to Eventbrite and approve the access. You do not need an API key, but you can enter your **Eventbrite private token** instead.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Eventbrite account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Eventbrite credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Eventbrite API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Eventbrite at any time.

### Can the AI change my Eventbrite data?

Yes, if you approve it. 11 of the 28 Eventbrite tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`eventbrite_usage_status` is free). They do not change the limits of the Eventbrite API, which still apply. Each subscription covers this Eventbrite server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `eventbrite_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `eventbrite_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `eventbrite_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Eventbrite tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `eventbrite_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Eventbrite MCP server page](https://usefulapi.io/eventbrite/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
