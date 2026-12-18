# Shippit MCP server

> Get Shippit quotes, track and manage orders; create, label, book and cancel shipments on approval. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shippit).

- Server URL: https://shippit.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shippit/

## Connect Shippit to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shippit by UsefulAPI, URL https://shippit.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shippit%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshippit.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shippit https://shippit.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shippit@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shippit by UsefulAPI' https://shippit.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shippit --url https://shippit.usefulapi.io/mcp`, then `codex mcp login shippit`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shippit by UsefulAPI, URL https://shippit.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shippit by UsefulAPI, URL https://shippit.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shippit.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shippit API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Log in to your Shippit account ([app.shippit.com](https://app.shippit.com/)), make sure carriers are enabled and billing details added, and copy the **API key** (see [Shippit developer guide](https://developer.shippit.com/dev_guide/using_apis/using_apis.html)). Choose Production unless your key is from a Shippit staging test account. Your key is used only to call the Shippit API on your behalf; it is never shown to anyone.

## Example requests

- Quote shipping for a 2 kg parcel to Pyrmont NSW 2009 and show all carriers.
- Where is my order PPuqD0J0uLslM and what is its tracking history?
- Create a standard order for 1 parcel of 1.5 kg to 1 Union Street, Pyrmont NSW 2009 for John Smith.
- Label and book these three orders for today's pickup.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shippit server only.

## Tools (16)

### Read only (8)

- `shippit_get_merchant`: Get merchant account. The Shippit merchant account behind this API key: store and company name, contact, preparation time, website and the home (pickup) address with country.
- `shippit_get_operating_hours`: Get store operating hours. The store operating hours per weekday (open flag, start and end of the working day) that Shippit uses for pickup and delivery estimates.
- `shippit_list_webhooks`: List webhooks. The tracking webhooks configured on the account (at most 6): url, the order states that trigger each, whether address or receiver details are hidden, enabled flag. Custom header values are masked by Shippit.
- `shippit_get_quotes`: Get shipping quotes. Ask the carriers enabled on the account for a price and delivery estimate to a destination, for given parcels. Nothing is booked and nothing is charged. Set return\_all\_quotes to see every carrier instead of only the cheapest or fastest. A 200 can hold per-carrier errors (success false) and a quote of 0 means that carrier cannot take the parcel. Dangerous goods cannot be quoted.
- `shippit_estimate_delivery_dates`: Estimate delivery dates. Estimated delivery window (earliest, latest, confidence and a ready-to-show text) per service level (standard, express) between two postcodes, optionally limited to some carriers. Returns an empty list if no carrier is enabled.
- `shippit_get_order`: Get order. One Shippit order by tracking number: state, courier and price allocated, delivery address, receiver, parcels, products, references and (once booked) manifest id and number. There is no list-orders endpoint in the Shippit API.
- `shippit_get_tracking`: Get order tracking. The status history of an order (status, date, time, who changed it) and the public tracking page URL to give the recipient.
- `shippit_get_manifest_document`: Get manifest document. The booking manifest document for a manifest id (from shippit\_book\_orders or shippit\_get\_order): carrier, order count, tracking numbers and a pre-signed PDF URL valid for 7 days. A 422 means the manifest is still generating: retry shortly.

### Changes data (4)

- `shippit_create_order`: Create order. WRITE: create a domestic shipping order in Shippit. Shippit then allocates a carrier (your account rules, or the carrier named in courier\_allocation) and, unless suppress\_communications is true, emails the recipient tracking notifications. Requires confirm: true. Standard, express and click-and-collect orders are only booked with the carrier later, by shippit\_label\_order and shippit\_book\_orders (priority and on-demand orders, which book inside the create request, are not supported here). validate defaults to true: the order is not saved when the suburb and postcode do not match (a suggested address is returned instead). Creating twice creates two orders. International orders (customs data) are not supported here.
- `shippit_label_order`: Label order. WRITE: confirm an order for shipping and fetch its label. This is the Shippit 'label' step: it finalises the carrier and price (the order moves to Ready to Ship) and returns the carrier, tracking and consignment details plus pre-signed PDF URLs (valid 7 days) for the shipping label, packing slip and any customs documents. A 422 means the order is still processing or has no valid carrier or quote: retry shortly or read the error. Labelling is the step before shippit\_book\_orders.
- `shippit_book_orders`: Book orders with carriers. WRITE: book labelled orders with their carriers for pickup (the Shippit 'book' step). Shippit returns one manifest per carrier; the carrier then collects and bills the parcels. Orders must have been labelled first (shippit\_label\_order). The call fails as a whole when a tracking number is unknown; otherwise each manifest reports success or an error per order. Booked orders can no longer be edited. Requires confirm: true. A reply where every manifest failed is an error.
- `shippit_cancel_order`: Cancel order. WRITE: cancel a Shippit order by tracking number (the order ends in state cancelled and cannot be revived; for some carriers Shippit also sends a cancellation request to the carrier). Shippit refuses with a 422 and the reason when the order can no longer be cancelled, for example once the carrier has it. Requires confirm: true.

### Your UsefulAPI plan (4)

- `shippit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shippit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shippit tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shippit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shippit (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shippit_cancel_subscription`: Cancel the paid plan. Cancel every paid Shippit subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shippit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shippit in Claude or ChatGPT?

Compare shipping quotes for a parcel. Track an order and get the public tracking link. Review account settings and tracking webhooks. Create orders, label them and book pickup. Cancel an order. See [what you can do](https://usefulapi.io/shippit/#uses) for the details.

### Is this an official Shippit product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shippit. The server calls the Shippit API with your own Shippit access, so it sees only the data that your account can see.

### How do I connect Shippit to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shippit by UsefulAPI** and the URL `https://shippit.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shippit API key** and **Environment**. Then turn on **Shippit by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shippit https://shippit.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shippit/#connect).

### How do I connect Shippit to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shippit by UsefulAPI** and the URL `https://shippit.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shippit API key** and **Environment**. Then install **Shippit by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shippit MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shippit API key** and **Environment**. See [Before you connect](https://usefulapi.io/shippit/#setup) for where to find them.

### Do I put my Shippit key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shippit API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shippit credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shippit API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shippit.

### Can the AI change my Shippit data?

Yes, if you approve it. 4 of the 12 Shippit tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shippit_usage_status` is free). They do not change the limits of the Shippit API, which still apply. Each subscription covers this Shippit server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shippit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shippit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shippit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shippit tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shippit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shippit MCP server page](https://usefulapi.io/shippit/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
