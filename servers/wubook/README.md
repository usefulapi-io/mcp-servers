# WuBook MCP server

> Read WuBook ZaK rooms, availability and reservations; manage inventory and guest check-in. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WuBook).

- Server URL: https://wubook.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wubook/

## Connect WuBook to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WuBook by UsefulAPI, URL https://wubook.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WuBook%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwubook.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wubook https://wubook.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wubook@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WuBook by UsefulAPI' https://wubook.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wubook --url https://wubook.usefulapi.io/mcp`, then `codex mcp login wubook`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WuBook by UsefulAPI, URL https://wubook.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WuBook by UsefulAPI, URL https://wubook.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wubook.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WuBook ZaK API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In ZaK open **Settings → Configurations → ZaK API** and generate the key (it starts with `wb_`). The ZaK API needs the Essentials Module and must be switched on by WuBook staff first. If you set an IP allow-list on the key, leave it empty or calls from this server are refused. Your key is used only to call the WuBook API on your behalf; it is never shown to anyone.

## Example requests

- Which rooms are available from 12 to 15 November?
- Show today's arrivals and departures.
- What is the reservation XY-0123 and how much has been paid?
- Close the Double room type for sale on 24 and 25 December.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this WuBook server only.

## Tools (23)

### Read only (13)

- `wubook_list_rooms`: List rooms. List the physical rooms of the property (id, room type id, name, tags).
- `wubook_list_room_types`: List room types. List the room types (id, name, short name, default price, default occupancy).
- `wubook_list_rates`: List rates. List the rates of the property (id, name, board, currency, standard flag). Use a rate id for prices and restrictions.
- `wubook_list_products`: List products. List the products (a room type sold on a board basis: id, room type id, name, default price, occupancy). Product ids are the keys of prices and availability.
- `wubook_list_meal_boards`: List meal boards. List the meal rules and meal prices per board type (fb, hb, bb, ai) for adults, teens, children and babies.
- `wubook_list_extras`: List extras. List the extras the property sells (id, name, price, VAT percentage, cost, tags).
- `wubook_get_inventory_symbols`: Get inventory symbols. The meaning of the short keys in prices and restrictions (p price, a availability, m MinStay, M MaxStay, c closure, ...).
- `wubook_get_room_availability`: Get room availability. Availability for a stay: for each room type id, the number of rooms available and the ids of the available physical rooms. The availability count can be lower than the number of listed physical rooms when a reservation has no physical room assigned yet; use the availability count when assessing bookable capacity.
- `wubook_get_rate_values`: Get rate values. Daily prices, availability and restrictions of one rate, starting at a date: for each product id a list with one object per day (p price, a availability, m/M min/max stay, c closed, ...; see wubook\_get\_inventory\_symbols).
- `wubook_get_reservation`: Get reservation. One reservation by id or by reservation code (XY-0001): status, booker customer id, origin channel, board, dates, price split (rooms, extras, meals), payment, taxes and rooms with occupancy and customer ids.
- `wubook_list_reservations`: List reservations. List reservations, optionally filtered by creation, arrival or departure date ranges (inclusive). Newest first is not guaranteed; page with offset. Returns the page plus next\_offset (null when the last page was reached).
- `wubook_list_todays_reservations`: List today's reservations. Reservations of the property for today (arrivals, departures and stays in house).
- `wubook_get_customer`: Get customer (guest). One guest record by customer id (from a reservation's booker or room customers): name, country, address, contact, birth data, billing info. Personal data. Identity documents (type, number, expiry) are left out unless include\_documents is true.

### Changes data (6)

- `wubook_update_inventory`: Update prices, availability and restrictions. WRITE: overwrite daily prices, availability and stay restrictions of one rate. `products` maps a product id to a list of day objects; the first object is the day `from`, the next the following day, and so on. Only the fields you send per day change. Changes can be pushed to connected channels (OTAs) and affect live bookings, so confirm the values with the user first.
- `wubook_create_reservation`: Create reservation. WRITE: create a reservation in ZaK for one guest. Give rooms (room type and optionally the physical room id, with price and currency) and/or products (product id with price and currency). Set assign\_rooms to let ZaK pick the physical rooms. This books inventory and is NOT idempotent: calling it twice creates two reservations, so check wubook\_get\_room\_availability first and do not retry on an error without looking the reservation up.
- `wubook_check_in`: Check in. WRITE: check in the guests of a reservation in ZaK. Applies to every guest of the reservation unless room\_customer\_ids is given.
- `wubook_check_out`: Check out. WRITE: check out the guests of a reservation in ZaK. Applies to every guest of the reservation unless room\_customer\_ids is given.
- `wubook_undo_check_in`: Undo check-in. WRITE: revert the check-in of a reservation in ZaK.
- `wubook_undo_check_out`: Undo check-out. WRITE: revert the check-out of a reservation in ZaK.

### Your UsefulAPI plan (4)

- `wubook_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wubook_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WuBook tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wubook_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WuBook (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wubook_cancel_subscription`: Cancel the paid plan. Cancel every paid WuBook subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wubook\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WuBook in Claude or ChatGPT?

Check availability before taking a booking. Review arrivals and reservation details. Change prices or close dates for sale. Check guests in or out. See [what you can do](https://usefulapi.io/wubook/#uses) for the details.

### Is this an official WuBook product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WuBook. The server calls the WuBook API with your own WuBook access, so it sees only the data that your account can see.

### How do I connect WuBook to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WuBook by UsefulAPI** and the URL `https://wubook.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **WuBook ZaK API key**. Then turn on **WuBook by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wubook https://wubook.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wubook/#connect).

### How do I connect WuBook to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WuBook by UsefulAPI** and the URL `https://wubook.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **WuBook ZaK API key**. Then install **WuBook by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WuBook MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **WuBook ZaK API key**. See [Before you connect](https://usefulapi.io/wubook/#setup) for where to find it.

### Do I put my WuBook key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WuBook ZaK API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WuBook credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WuBook API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WuBook.

### Can the AI change my WuBook data?

Yes, if you approve it. 6 of the 19 WuBook tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wubook_usage_status` is free). They do not change the limits of the WuBook API, which still apply. Each subscription covers this WuBook server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wubook_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wubook_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wubook_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WuBook tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wubook_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WuBook MCP server page](https://usefulapi.io/wubook/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
