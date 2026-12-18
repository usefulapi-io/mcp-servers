# CargoRomania MCP server

> Read cargo, offers, transports and invoices; publish cargo and send offers in CargoRomania. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CargoRomania).

- Server URL: https://cargoromania.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cargoromania/

## Connect CargoRomania to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CargoRomania by UsefulAPI, URL https://cargoromania.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CargoRomania%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcargoromania.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cargoromania https://cargoromania.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cargoromania@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CargoRomania by UsefulAPI' https://cargoromania.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cargoromania --url https://cargoromania.usefulapi.io/mcp`, then `codex mcp login cargoromania`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CargoRomania by UsefulAPI, URL https://cargoromania.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CargoRomania by UsefulAPI, URL https://cargoromania.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cargoromania.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CargoRomania API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it on cargoromania.ro after you log in: **Profil → API & webhooks**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my cargo postings have offers waiting, and what did each carrier offer?
- Show my active transports with their km remaining and ETA.
- Publish a 18 t general cargo from Bucuresti to Milano for 14 November at 1850 EUR.
- Which unpaid invoices do I have, and what is the total?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CargoRomania server only.

## Tools (26)

### Read only (17)

- `cargoromania_list_my_cargo`: List my cargo. List the cargo postings of your company with their status (active, pending, expired, deleted or all). Returns only your company's cargo.
- `cargoromania_get_cargo`: Get a cargo posting. Get one cargo posting by id: route, dates, weight, pallets, price, status and stops. Carriers can read an active cargo that they want to offer on.
- `cargoromania_get_cargo_pricing`: Get AI price guidance for cargo. Get the vendor's AI price guidance for one cargo: recommended price, market average, fuel, tolls, estimated carrier cost and margin.
- `cargoromania_get_cargo_matches`: Get recommended carriers for cargo. List the carriers the vendor recommends for one of your cargo postings, with a match score and the reasons.
- `cargoromania_list_cargo_offers`: List offers on my cargo. List the offers that carriers sent on one of your cargo postings.
- `cargoromania_list_my_offers`: List my offers. List the offers your company sent to cargo postings (carrier view).
- `cargoromania_get_offer_negotiation`: Get an offer negotiation. Read the message and counter-offer thread of one offer.
- `cargoromania_list_transports`: List transports. List your transports (accepted jobs). With active=true, each one includes its current position, km remaining and ETA.
- `cargoromania_get_transport`: Get a transport. Get one transport: parties, route, status, tracking snapshot and documents.
- `cargoromania_get_transport_tracking`: Get transport tracking. Get the live tracking of one transport: current position, route, km remaining, ETA and stops.
- `cargoromania_list_transport_documents`: List transport documents. List the documents of one transport (CMR, proof of delivery, photos, invoices). Downloads are not exposed by this server.
- `cargoromania_list_invoices`: List invoices. List the transport invoices your company issued and received, with totals and status.
- `cargoromania_get_invoice`: Get an invoice. Get one invoice: lines, VAT, total and payment status.
- `cargoromania_list_trucks`: List my trucks. List the trucks in your company fleet with capacity, current city and availability.
- `cargoromania_list_empty_trucks`: List available trucks. List trucks that announced free capacity (empty legs). Set mine=true for your own company only.
- `cargoromania_list_alerts`: List cargo alerts. List your saved cargo alerts (route, country, truck type and weight filters).
- `cargoromania_get_recommended_cargo`: Get recommended cargo. List cargo postings the vendor recommends for your fleet, with a score and reasons.

### Changes data (5)

- `cargoromania_publish_cargo`: Publish a cargo posting. Publish a new cargo posting that carriers can see and offer on. It is public on the exchange. Pass external\_id (your ERP/TMS id) so a repeated call returns a duplicate error instead of a second posting.
- `cargoromania_update_cargo`: Update a cargo posting. Change fields of one of your cargo postings. Only the fields you pass are changed. Repeating the same call gives the same result.
- `cargoromania_cancel_cargo`: Cancel a cargo posting. Cancel one of your cargo postings. Carriers then can no longer offer on it.
- `cargoromania_submit_offer`: Send an offer on cargo. Send a price offer on an active cargo posting, as a carrier. To withdraw it later, use cargoromania\_reject\_offer. Accepting an offer is not offered by this server.
- `cargoromania_reject_offer`: Reject or withdraw an offer. Reject an offer you received (as a shipper) or withdraw your own offer (as a carrier).

### Your UsefulAPI plan (4)

- `cargoromania_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cargoromania_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CargoRomania tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cargoromania_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CargoRomania (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cargoromania_cancel_subscription`: Cancel the paid plan. Cancel every paid CargoRomania subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cargoromania\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CargoRomania in Claude or ChatGPT?

Review offers on your cargo. Compare a posting with price guidance. Publish a new cargo posting. Track transports and their documents. Send or withdraw a carrier offer. See [what you can do](https://usefulapi.io/cargoromania/#uses) for the details.

### Is this an official CargoRomania product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CargoRomania. The server calls the CargoRomania API with your own CargoRomania access, so it sees only the data that your account can see.

### How do I connect CargoRomania to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CargoRomania by UsefulAPI** and the URL `https://cargoromania.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CargoRomania API key**. Then turn on **CargoRomania by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cargoromania https://cargoromania.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cargoromania/#connect).

### How do I connect CargoRomania to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CargoRomania by UsefulAPI** and the URL `https://cargoromania.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CargoRomania API key**. Then install **CargoRomania by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CargoRomania MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CargoRomania API key**. See [Before you connect](https://usefulapi.io/cargoromania/#setup) for where to find it.

### Do I put my CargoRomania key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CargoRomania API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CargoRomania credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CargoRomania API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CargoRomania.

### Can the AI change my CargoRomania data?

Yes, if you approve it. 5 of the 22 CargoRomania tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cargoromania_usage_status` is free). They do not change the limits of the CargoRomania API, which still apply. Each subscription covers this CargoRomania server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cargoromania_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cargoromania_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cargoromania_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CargoRomania tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cargoromania_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CargoRomania MCP server page](https://usefulapi.io/cargoromania/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
