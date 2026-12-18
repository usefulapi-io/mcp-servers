# CXT Software MCP server

> Track and search CXT courier orders, check drivers, propose and save order and route plans. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CXT Software).

- Server URL: https://cxt-software.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cxt-software/

## Connect CXT Software to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CXT Software by UsefulAPI, URL https://cxt-software.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CXT%20Software%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcxt-software.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cxt-software https://cxt-software.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cxt-software@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CXT Software by UsefulAPI' https://cxt-software.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cxt-software --url https://cxt-software.usefulapi.io/mcp`, then `codex mcp login cxt-software`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CXT Software by UsefulAPI, URL https://cxt-software.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CXT Software by UsefulAPI, URL https://cxt-software.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cxt-software.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **User type**, **User name** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your account id is the 4 digits in your CXT address: for **09870.cxtsoftware.net** it is **0987** (drop the trailing 0). If X Dispatch runs on your own domain, leave it empty and fill in the server address. Type the user name without the XDISPATCH- or INET- prefix. An **Operations App user** can look up orders and plan routes (route planning needs the Itinerary Planning permission); an **internet user** (with "Allow Web Service API" on) sees the orders of its customer account. A dedicated user with only the permissions you want makes its activity easy to track. CXT bills API calls to your account (the first 5,000 credits a month are free) and the web service needs the integrations option on your plan. Your password is used only to call the CXT Software API on your behalf; it is never shown to anyone.

## Example requests

- Track shipment ABC123 and tell me when it was picked up and delivered.
- Show all orders for postal code 10001 between October 1 and October 7.
- Validate drivers 101, 102 and 103 for planning and tell me who is unavailable.
- Plan orders 900001 to 900010 onto drivers 101 and 102 for today, 8am to 6pm, and show me the proposal.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CXT Software server only.

## Tools (18)

### Read only (12)

- `cxt_track_shipments`: Track shipments. Track orders and route stops by tracking number: matches a parcel reference, a parcel item barcode, or Reference1/Reference2 of an order or route stop. Returns shipment summaries with status events and proof of delivery as far as the caller's permissions allow: an INET login sees the most detail; with an Operations App login this endpoint is called without credentials (CXT lists only internet users and anonymous callers for it), which returns the limited public tracking view. Costs 1 API credit with the vendor.
- `cxt_search_shipments`: Search orders and route stops. Search orders and route stops by place, address, city, state, postal code, order template, or only by date range. tracking\_type says which field search\_criteria is matched against: Location (origin/destination or stop name), Address, City, State, Postal (zip or zip+4), Template (order template name), Tracking (references/barcodes) or DateOnly (no criteria: everything between begin\_date and end\_date). Returns shipment summaries, up to 1000 per page. An INET login sees the most detail; with an Operations App login this endpoint is called without credentials (CXT lists only internet users and anonymous callers for it), so the view is limited. Costs 1 API credit with the vendor.
- `cxt_list_recent_orders`: List recent orders. The most recent orders of the signed-in INTERNET user (user type INET; the orders of their account). Costs 1 API credit with the vendor. POST /v2/Shipments/Summaries with numRecentOrders.
- `cxt_get_order`: Get order (internet user). One on-demand order with its status, confirmation, pickup, delivery and proof-of-delivery details, as an INTERNET user sees it (sign in with user type INET). Optionally with the itemized charges. Operations App users should use cxt\_get\_dispatch\_order. Costs 1 API credit with the vendor.
- `cxt_get_dispatch_order`: Get order (Operations App user). One on-demand order with itemized charges, as an OPERATIONS APP (X Dispatch) user sees it (sign in with user type XDISPATCH): addresses, times, driver, status events, proof of delivery. Costs 1 API credit with the vendor.
- `cxt_get_planning_limits`: Get itinerary planning limits. The itinerary planning limits of this X Dispatch system: maxAllowedStops (shipments x 2), maxAllowedLocations and maxAllowedPlaceholders. Needs an Operations App user with the ITINERARY\_PLANNING\_ACCESS permission.
- `cxt_validate_drivers`: Validate drivers for planning. Check whether drivers are available to be planned: for each driver id, vehicle violations (for example an expired inspection) and HR violations (for example not scheduled), each with isBypassable. Changes nothing. Needs ITINERARY\_PLANNING\_ACCESS.
- `cxt_validate_driver_for_orders`: Validate a driver for orders. Check one driver against specific orders: vehicle violations, HR violations and capability violations (for example Hazmat or Lift Gate that the driver lacks). Changes nothing. Needs ITINERARY\_PLANNING\_ACCESS.
- `cxt_plan_orders`: Plan orders onto drivers. Generate a proposed itinerary that assigns on-demand orders to drivers (pickup and delivery stops in sequence, with times, distance and unassigned stops). This only PROPOSES a plan: nothing is dispatched until cxt\_save\_order\_plan is called. Needs ITINERARY\_PLANNING\_ACCESS. Check the limits with cxt\_get\_planning\_limits first.
- `cxt_optimize_order_plan`: Re-optimize one driver's order plan. Re-optimize a single driver's plan after manual changes (proposal only: nothing is dispatched until cxt\_save\_order\_plan). Needs ITINERARY\_PLANNING\_ACCESS.
- `cxt_plan_routes`: Plan route stops. Generate a proposed re-sequencing of the stops of existing routes for one route date (stops move between the output routes, with times, distance and unassigned stops). Proposal only: nothing changes until cxt\_save\_route\_plan is called. Needs ITINERARY\_PLANNING\_ACCESS.
- `cxt_optimize_route_plan`: Re-optimize one route. Re-optimize a single route after manual changes (proposal only: nothing changes until cxt\_save\_route\_plan). Needs ITINERARY\_PLANNING\_ACCESS.

### Changes data (2)

- `cxt_save_order_plan`: Save order plan (dispatch orders to drivers). COMMIT an order plan: assigns the orders to the drivers and DISPATCHES them (drivers receive the work in the driver app; customers may be notified by the system's own status rules). Use only after the user has seen and approved the plan from cxt\_plan\_orders / cxt\_optimize\_order\_plan. Pass each driver's stops from the plan reply: id, type (PICKUP or DELIVERY), sequence and from (the scheduled time). Response is empty on success (204). Needs ITINERARY\_PLANNING\_ACCESS.
- `cxt_save_route_plan`: Save route plan (reassign route stops). COMMIT a route plan for one route date: moves and re-sequences route stops as in the plan and DISPATCHES the changed routes to drivers. Use only after the user has seen and approved the plan from cxt\_plan\_routes / cxt\_optimize\_route\_plan. Pass each route's stops from the plan reply: id, sequence and from (the scheduled time). Response is empty on success (204). Needs ITINERARY\_PLANNING\_ACCESS.

### Your UsefulAPI plan (4)

- `cxt_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cxt_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CXT Software (X Dispatch) tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cxt_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CXT Software (X Dispatch) (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cxt_cancel_subscription`: Cancel the paid plan. Cancel every paid CXT Software (X Dispatch) subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cxt\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CXT Software in Claude or ChatGPT?

Track a shipment by tracking number. Search orders and route stops by place or date. Check whether drivers can be planned. Propose a plan for orders or routes. Dispatch an approved order or route plan. See [what you can do](https://usefulapi.io/cxt-software/#uses) for the details.

### Is this an official CXT Software product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CXT Software. The server calls the CXT Software API with your own CXT Software access, so it sees only the data that your account can see.

### How do I connect CXT Software to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CXT Software by UsefulAPI** and the URL `https://cxt-software.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **User type**, **User name** and **Password**. Then turn on **CXT Software by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cxt-software https://cxt-software.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cxt-software/#connect).

### How do I connect CXT Software to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CXT Software by UsefulAPI** and the URL `https://cxt-software.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **User type**, **User name** and **Password**. Then install **CXT Software by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CXT Software MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **User type**, **User name** and **Password**. See [Before you connect](https://usefulapi.io/cxt-software/#setup) for where to find them.

### Do I put my CXT Software key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **User type**, **User name** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CXT Software credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CXT Software API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CXT Software.

### Can the AI change my CXT Software data?

Yes, if you approve it. 2 of the 14 CXT Software tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cxt_usage_status` is free). They do not change the limits of the CXT Software API, which still apply. Each subscription covers this CXT Software server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cxt_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cxt_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cxt_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CXT Software tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cxt_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CXT Software MCP server page](https://usefulapi.io/cxt-software/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
