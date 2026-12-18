# Transdirect MCP server

> Get courier quotes, book and pay for shipments, track parcels and cancel bookings in Transdirect. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Transdirect).

- Server URL: https://transdirect.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/transdirect/

## Connect Transdirect to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Transdirect by UsefulAPI, URL https://transdirect.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Transdirect%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftransdirect.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http transdirect https://transdirect.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install transdirect@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Transdirect by UsefulAPI' https://transdirect.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add transdirect --url https://transdirect.usefulapi.io/mcp`, then `codex mcp login transdirect`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Transdirect by UsefulAPI, URL https://transdirect.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Transdirect by UsefulAPI, URL https://transdirect.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://transdirect.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Transdirect Custom API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Transdirect → **Settings → Integrations → Custom API → Connect**. The key is used only to call the Transdirect API on your behalf and to derive a private account id; it is never shown to anyone. Anyone with the key can book and pay on your account, so keep it private.

## Example requests

- Price a 5 kg carton from Sydney 2000 to Melbourne 3000 and show the cheapest real courier.
- Show me our bookings from this week that are not paid yet.
- Track shipment TD123456 and tell me where it is.
- Pay for the booking we quoted for order 1042 with our saved card.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Transdirect server only.

## Tools (15)

### Read only (8)

- `transdirect_get_member`: Get member account. Get the Transdirect member account behind the API key: company, credit limit and available credit, charge type, discount factor.
- `transdirect_list_payment_methods`: List payment methods. List the saved payment methods (credit card or PayPal) on the member account. Use an id as payment\_method in transdirect\_confirm\_booking.
- `transdirect_list_couriers`: List couriers. List the couriers Transdirect supports, grouped by carrier, with the courier ids used in quotes and transdirect\_confirm\_booking.
- `transdirect_search_locations`: Search suburbs and postcodes. Search valid Australian suburbs and postcodes for an address. Use the suburb, state and postcode in quotes.
- `transdirect_list_bookings`: List bookings. List the member's bookings and quotes, newest first, optionally only those created at or after a time. Each booking has status, courier, connote and cost. No bookings (also none since the time given) gives an empty list.
- `transdirect_get_booking`: Get a booking. Get one booking: status, is\_paid, courier, sender and receiver, items, cost, connote and checks.
- `transdirect_get_label_url`: Get a label link. Get a signed public URL for the booking's shipping label PDF. The link opens the PDF without a login. Right after a confirm the courier may not have sent the label yet: then the tool says so; try again a few minutes later.
- `transdirect_track_shipment`: Track a shipment. Track a shipment by its reference or connote: state (picked\_up, in\_transit, delivered, attention, ...), headline and per-item events.

### Changes data (3)

- `transdirect_get_quotes`: Get courier quotes. Create a DRAFT booking for a shipment and return courier quotes (prices and tiers). Nothing is paid or lodged. Quotes can include a demo courier (sandbox only): never confirm a demo quote for a real shipment.
- `transdirect_confirm_booking`: Confirm and pay for a booking. PAYS and lodges a draft booking with the chosen courier. Charges the payment method you pass. Call only after the user approves this courier, tier, price and payment method. Demo is refused.
- `transdirect_cancel_booking`: Cancel a booking. Cancel a booking. Transdirect applies its own refund, courier cancellation or support escalation. Call only after the user approves the cancellation.

### Your UsefulAPI plan (4)

- `transdirect_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `transdirect_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Transdirect tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `transdirect_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Transdirect (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `transdirect_cancel_subscription`: Cancel the paid plan. Cancel every paid Transdirect subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run transdirect\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Transdirect in Claude or ChatGPT?

Compare courier prices for a parcel. Pay for a booking after approval. Print a label and track a parcel. Review recent bookings. Cancel a booking after approval. See [what you can do](https://usefulapi.io/transdirect/#uses) for the details.

### Is this an official Transdirect product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Transdirect. The server calls the Transdirect API with your own Transdirect access, so it sees only the data that your account can see.

### How do I connect Transdirect to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Transdirect by UsefulAPI** and the URL `https://transdirect.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Transdirect Custom API key**. Then turn on **Transdirect by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http transdirect https://transdirect.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/transdirect/#connect).

### How do I connect Transdirect to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Transdirect by UsefulAPI** and the URL `https://transdirect.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Transdirect Custom API key**. Then install **Transdirect by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Transdirect MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Transdirect Custom API key**. See [Before you connect](https://usefulapi.io/transdirect/#setup) for where to find it.

### Do I put my Transdirect key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Transdirect Custom API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Transdirect credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Transdirect API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Transdirect.

### Can the AI change my Transdirect data?

Yes, if you approve it. 3 of the 11 Transdirect tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`transdirect_usage_status` is free). They do not change the limits of the Transdirect API, which still apply. Each subscription covers this Transdirect server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `transdirect_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `transdirect_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `transdirect_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Transdirect tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `transdirect_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Transdirect MCP server page](https://usefulapi.io/transdirect/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
