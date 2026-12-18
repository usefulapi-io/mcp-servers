# Freightview MCP server

> Rate, book and cancel LTL, parcel and truckload shipments, and track them in Freightview. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Freightview).

- Server URL: https://freightview.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freightview/

## Connect Freightview to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Freightview by UsefulAPI, URL https://freightview.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Freightview%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreightview.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freightview https://freightview.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freightview@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Freightview by UsefulAPI' https://freightview.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freightview --url https://freightview.usefulapi.io/mcp`, then `codex mcp login freightview`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Freightview by UsefulAPI, URL https://freightview.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Freightview by UsefulAPI, URL https://freightview.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freightview.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freightview client ID** and **Freightview client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in Freightview under **User settings → API Integration**. You need an active account with carriers added. The secret is used only to get a 24-hour access token and to derive a private account id. Anyone with the secret can book, award and cancel shipments on your account, so keep it private.

## Example requests

- Rate a 2-pallet LTL shipment from Chicago IL 60601 to Atlanta GA 30301 and list the quotes.
- Show our shipments that are still pending pickup this week.
- Track shipment 12345 and tell me the latest event.
- Cancel parcel shipment 67890 after I confirm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Freightview server only.

## Tools (26)

### Read only (8)

- `freightview_get_account_users`: List account users. List the users on the Freightview account behind the API credentials.
- `freightview_get_account_locations`: List account locations. List the saved locations (sites) on the Freightview account.
- `freightview_get_account_carriers`: List account carriers. List the carriers added to the Freightview account (carrier ids used in quotes).
- `freightview_get_carrier`: Get carrier metadata. Get a carrier's name and its available services by SCAC code.
- `freightview_search_shipments`: Search shipments. Search shipments on the account, with filters and a continuation token for the next page.
- `freightview_get_shipment`: Get shipment. Get one shipment: status, locations, items, selected quote, tracking and documents.
- `freightview_get_shipment_quotes`: Get shipment quotes. List the quotes for a shipment, with quoteId, carrier, amount and expiry. Use quoteId to book.
- `freightview_get_shipment_tracking`: Get shipment tracking. Get the tracking events of a shipment, optionally for one item.

### Changes data (14)

- `freightview_create_ltl_shipment`: Create LTL shipment. Create and rate an LTL shipment draft with quotes. Nothing is booked. Book a quote later with freightview\_book\_ltl\_shipment.
- `freightview_create_parcel_shipment`: Create parcel shipment. Create and rate a parcel shipment draft with quotes. Nothing is booked. Book a quote later with freightview\_book\_parcel\_shipment.
- `freightview_create_truckload_shipment`: Create truckload shipment. Create a truckload shipment draft with its stops and equipment. Nothing is awarded or booked.
- `freightview_book_ltl_shipment`: Book LTL shipment. BOOKS an LTL shipment with a quote, which commits the account to the carrier and its charge. Call only after the user approves this quote and price.
- `freightview_book_ltl_freight_collect`: Book LTL freight-collect shipment. BOOKS a customer-routed (freight collect) LTL shipment. The account's own carrier collects the freight. Call only after the user approves it.
- `freightview_book_parcel_shipment`: Book parcel shipment. BOOKS a parcel shipment with a quote, which commits the account to the carrier and its charge. Call only after the user approves this quote and price.
- `freightview_book_parcel_freight_collect`: Book parcel freight-collect shipment. BOOKS a customer-routed (freight collect) parcel shipment. Call only after the user approves it.
- `freightview_cancel_ltl_shipment`: Cancel LTL shipment. CANCELS an LTL shipment. Call only after the user approves the cancellation.
- `freightview_cancel_parcel_shipment`: Cancel parcel shipment. CANCELS a parcel shipment. Call only after the user approves the cancellation.
- `freightview_cancel_truckload_shipment`: Cancel truckload shipment. CANCELS a truckload shipment. Call only after the user approves the cancellation.
- `freightview_award_truckload_shipment`: Award truckload shipment. AWARDS a truckload shipment to the carrier of a quote, which commits the carrier. Call only after the user approves this quote.
- `freightview_confirm_truckload_shipment`: Confirm truckload pickup. CONFIRMS a truckload shipment with the carrier's pickup confirmation number. Call only after the user approves it.
- `freightview_retract_truckload_award`: Retract truckload award. RETRACTS an awarded truckload shipment from its carrier. Call only after the user approves it.
- `freightview_book_truckload_freight_collect`: Book truckload freight-collect shipment. BOOKS a customer-routed (freight collect) truckload shipment with a carrier. Call only after the user approves it.

### Your UsefulAPI plan (4)

- `freightview_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freightview_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Freightview tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freightview_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Freightview (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freightview_cancel_subscription`: Cancel the paid plan. Cancel every paid Freightview subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freightview\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Freightview in Claude or ChatGPT?

Rate an LTL or parcel shipment. Book a quoted shipment after approval. Track shipments and read their events. Review the carriers and locations on the account. Award a truckload shipment after approval. Cancel a shipment after approval. See [what you can do](https://usefulapi.io/freightview/#uses) for the details.

### Is this an official Freightview product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Freightview. The server calls the Freightview API with your own Freightview access, so it sees only the data that your account can see.

### How do I connect Freightview to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Freightview by UsefulAPI** and the URL `https://freightview.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Freightview client ID** and **Freightview client secret**. Then turn on **Freightview by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freightview https://freightview.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freightview/#connect).

### How do I connect Freightview to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Freightview by UsefulAPI** and the URL `https://freightview.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Freightview client ID** and **Freightview client secret**. Then install **Freightview by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Freightview MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Freightview client ID** and **Freightview client secret**. See [Before you connect](https://usefulapi.io/freightview/#setup) for where to find them.

### Do I put my Freightview key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freightview client ID** and **Freightview client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Freightview credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Freightview API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Freightview.

### Can the AI change my Freightview data?

Yes, if you approve it. 14 of the 22 Freightview tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freightview_usage_status` is free). They do not change the limits of the Freightview API, which still apply. Each subscription covers this Freightview server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freightview_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freightview_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freightview_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Freightview tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freightview_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Freightview MCP server page](https://usefulapi.io/freightview/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
