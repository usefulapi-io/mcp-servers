# Shipcloud MCP server

> Track shipments and quote shipping; prepare shipments, buy labels and request carrier pickups. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shipcloud).

- Server URL: https://shipcloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shipcloud/

## Connect Shipcloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shipcloud by UsefulAPI, URL https://shipcloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shipcloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshipcloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shipcloud https://shipcloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shipcloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shipcloud by UsefulAPI' https://shipcloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shipcloud --url https://shipcloud.usefulapi.io/mcp`, then `codex mcp login shipcloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shipcloud by UsefulAPI, URL https://shipcloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shipcloud by UsefulAPI, URL https://shipcloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shipcloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **shipcloud API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Shipcloud click your email address → API Key. Use the sandbox key for tests; a live key can buy labels and request billable carrier pickups. Only connect a key whose use you authorize and control under UsefulAPI’s terms and your processing instructions. The key is encrypted. Requested shipping addresses, orders and tracking reach your AI client/provider. Revoke the key in Shipcloud to stop access; disconnect UsefulAPI to stop this connection. Label purchases require explicit confirmation; after a timeout, check Shipcloud before repeating. Reference checks reduce duplicates but cannot prevent simultaneous purchases across Worker instances. Vendor plans, carrier eligibility and charges are separate. Billing follows customer number, so sandbox/live keys and rotations normally retain the same subscription.

## Example requests

- Track our recent shipments and show delayed parcels.
- Find a saved customer address before preparing a shipment.
- Quote a shipment before I decide whether to buy its label.
- Show the carrier pickup requests for our warehouse.

## Pricing

- Free: $0 per Shipcloud customer, 50 tool calls / month
- Pro: $15/mo · $150/yr per Shipcloud customer, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Shipcloud customer, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Shipcloud customer, 1,000,000 tool calls / month

Each paid plan covers this Shipcloud server only.

## Tools (26)

### Read only (16)

- `shipcloud_get_account`: Get account. The shipcloud user behind this API key: id, email, customer number, plan, and the ENVIRONMENT of the key (production = real labels and charges, sandbox = free test labels). Check this before creating labels.
- `shipcloud_list_carriers`: List carriers. The carriers this account can use, each with its services, package types, additional services and label formats per service. Use the values when creating shipments.
- `shipcloud_get_default_address`: Get a default address. One of the account's saved default addresses: shipping (the default sender), returns (the default recipient of return shipments) or invoice (the invoice address).
- `shipcloud_list_shipments`: List shipments. List shipments (newest first as shipcloud returns them) with carrier, service, price, tracking number, tracking URL, label URL, addresses and tracking events. Filters can be combined. Paged: pass the previous reply's next\_page. shipcloud sends no totals, so next\_page is a guess (a full page suggests more).
- `shipcloud_get_shipment`: Get shipment. One shipment by id: addresses, packages with tracking events, price, label URL, tracking URL. Sandbox shipments have no tracking events and price 0.
- `shipcloud_get_shipment_quote`: Quote a shipment price. What shipcloud would charge for a shipment (price in EUR excl. VAT). Read-only: nothing is created and nothing is charged. Only works for carrier contracts owned by shipcloud. Use it before shipcloud\_create\_shipment\_with\_label.
- `shipcloud_list_trackers`: List trackers. List trackers: shipments created OUTSIDE shipcloud that shipcloud tracks by the carrier's tracking number (only for your own carrier contracts), with status and tracking events.
- `shipcloud_get_tracker`: Get tracker. One tracker by id, with status and tracking events.
- `shipcloud_list_pickup_requests`: List pickup requests. List carrier pickup requests with carrier, pickup time window, address and the shipments included.
- `shipcloud_get_pickup_request`: Get pickup request. One pickup request by id.
- `shipcloud_find_dropoff_locations`: Find pickup and drop-off points. Search a carrier's parcel shops, lockers and drop-off points near an address or coordinates (opening hours, distance). Give an address (street, zip\_code, city, country) or latitude + longitude.
- `shipcloud_list_addresses`: List saved addresses. List the address book (saved addresses with ids usable as `to` / `from`). Filter by any field. Paged.
- `shipcloud_get_address`: Get saved address. One saved address by id.
- `shipcloud_list_orders`: List orders. List orders sent to shipcloud (order data with line items, used by the Return Portal and linked to shipments by order\_id).
- `shipcloud_get_order`: Get order. One order by id, with delivery address and line items.
- `shipcloud_list_webhooks`: List webhooks. List the webhooks configured in the account: target URL, subscribed event types, deactivated flag. Credentials of a webhook are never shown.

### Changes data (6)

- `shipcloud_create_prepared_shipment`: Create a prepared shipment (no label). WRITE: save a shipment in shipcloud WITHOUT buying a label (create\_shipping\_label=false). Nothing is charged and no carrier is contacted; a prepared shipment can be deleted any time. Returns the shipment id. To buy the label use shipcloud\_create\_shipment\_with\_label.
- `shipcloud_create_shipment_with_label`: Buy a shipping label (costs money). WRITE, COSTS MONEY: create a shipment AND buy its shipping label at the carrier (create\_shipping\_label=true). With a LIVE key this charges the shipcloud account (price in EUR excl. VAT; get it first from shipcloud\_get\_shipment\_quote) and creates a real label; with the sandbox key it is free and fake. A label can only be cancelled before the carrier's cut-off (about 17:00-20:00) with shipcloud\_delete\_shipment. The request is sent ONCE and never retried: if it times out or fails with a server error, the label may still exist, so check shipcloud\_list\_shipments with the same reference\_number before trying again. An existing-label lookup and same-instance guard reduce duplicates but are not atomic or global: simultaneous requests across Worker instances can buy duplicate labels. Serialize purchases for each reference and check shipcloud after an uncertain result. Requires confirm=true after the user agreed to the purchase; give a unique reference\_number. Shipments needing customs papers are not supported here.
- `shipcloud_delete_shipment`: Delete a shipment / cancel its label. WRITE, DESTRUCTIVE: delete a shipment. A prepared shipment (no label) can be deleted any time. For a shipment with a label, shipcloud cancels the label only before the carrier's cut-off (about 17:00-20:00); afterwards it fails. Cannot be undone. Requires confirm=true after the user agreed.
- `shipcloud_create_tracker`: Track a shipment by its tracking number. WRITE: have shipcloud track a parcel that was NOT created with shipcloud, by the carrier's tracking number (only for your own carrier contracts; carriers dhl, dpd, gls, ups). Creates a tracker; no label, no shipping charge.
- `shipcloud_create_pickup_request`: Request a carrier pickup. WRITE: order a carrier (dpd, gls, hermes or ups) to pick up parcels at an address in a time window. A real request goes to the carrier and cannot be cancelled through this server; carriers may bill pickups. Without `shipment_ids` the carrier collects all shipments not yet picked up; return shipments cannot be picked up. Requires confirm=true after the user agreed.
- `shipcloud_create_address`: Save an address. WRITE: save an address in the shipcloud address book (no shipment, no cost). Returns its id. It cannot be removed through this server.

### Your UsefulAPI plan (4)

- `shipcloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shipcloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the shipcloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shipcloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for shipcloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shipcloud_cancel_subscription`: Cancel the paid plan. Cancel every paid shipcloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shipcloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shipcloud in Claude or ChatGPT?

Track recent deliveries. Check a shipping price. Prepare an agreed shipment. Buy an approved label. Request an agreed carrier pickup. See [what you can do](https://usefulapi.io/shipcloud/#uses) for the details.

### Is this an official Shipcloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shipcloud. The server calls the Shipcloud API with your own Shipcloud access, so it sees only the data that your account can see.

### How do I connect Shipcloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shipcloud by UsefulAPI** and the URL `https://shipcloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **shipcloud API key**. Then turn on **Shipcloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shipcloud https://shipcloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shipcloud/#connect).

### How do I connect Shipcloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shipcloud by UsefulAPI** and the URL `https://shipcloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **shipcloud API key**. Then install **Shipcloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shipcloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **shipcloud API key**. See [Before you connect](https://usefulapi.io/shipcloud/#setup) for where to find it.

### Do I put my Shipcloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **shipcloud API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shipcloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shipcloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shipcloud.

### Can the AI change my Shipcloud data?

Yes, if you approve it. 6 of the 22 Shipcloud tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shipcloud_usage_status` is free). They do not change the limits of the Shipcloud API, which still apply. Each subscription covers this Shipcloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shipcloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shipcloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shipcloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shipcloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shipcloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shipcloud MCP server page](https://usefulapi.io/shipcloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
