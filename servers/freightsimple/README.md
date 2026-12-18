# FreightSimple MCP server

> Quote and book shipments, upload customs documents and track status in FreightSimple. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FreightSimple).

- Server URL: https://freightsimple.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freightsimple/

## Connect FreightSimple to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FreightSimple by UsefulAPI, URL https://freightsimple.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FreightSimple%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreightsimple.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freightsimple https://freightsimple.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freightsimple@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FreightSimple by UsefulAPI' https://freightsimple.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freightsimple --url https://freightsimple.usefulapi.io/mcp`, then `codex mcp login freightsimple`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FreightSimple by UsefulAPI, URL https://freightsimple.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FreightSimple by UsefulAPI, URL https://freightsimple.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freightsimple.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FreightSimple company API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

FreightSimple issues API keys to Premium-tier companies after account-manager approval. Keep the key secret. Demo keys only work with the demo environment; production keys only with production.

## Example requests

- Get quotes for a pallet shipment from Toronto to Chicago next Tuesday.
- What is the status of shipment shp\_… and when is it due to be delivered?
- List the dangerous goods entries for UN 1203 and save a commodity for it.
- Show the carriers we can use in the US and Canada.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FreightSimple server only.

## Tools (16)

### Read only (6)

- `freightsimple_list_carriers`: List carriers. List the carriers available to this company, with their identifiers.
- `freightsimple_list_distribution_warehouse_brands`: List distribution warehouse brands. List the distribution warehouse brands (for example Amazon sites) FreightSimple recognises, and whether each needs a delivery deadline.
- `freightsimple_list_dangerous_goods`: List dangerous goods. Look up dangerous goods reference data (UN numbers, classes, packing groups). The optional search text filters on UN number, class, proper shipping name or description.
- `freightsimple_get_shipment`: Get shipment. Get one shipment: its status, the quotes (when quoted), the selected quote, documents and tracking history. Give exactly one of shipment\_id or tracking\_id. Poll this after start\_quoting until shipmentStatus is Quoted.
- `freightsimple_list_saved_commodities`: List saved commodities. List the saved commodities (reusable product definitions) of this company.
- `freightsimple_get_saved_commodity_by_sku`: Get saved commodity by SKU. Get one saved commodity by its SKU identifier.

### Changes data (6)

- `freightsimple_start_quoting`: Start quoting. Create a shipment and start the carrier quoting process (no cost is committed). Returns shipmentId and warnings. Quoting takes about 30 seconds: then poll freightsimple\_get\_shipment until shipmentStatus is Quoted. A cross-border shipment needs a broker.
- `freightsimple_start_booking`: Start booking. Book a quote from a quoted shipment. This makes a carrier pickup and commits the cost, so confirm must be true. Use the quoteId from get\_shipment. Poll get\_shipment until shipmentStatus is BookingConfirmed (about 15 seconds).
- `freightsimple_upload_customs_documents`: Upload customs documents. Upload customs documents (PDFs up to 10 MB, for example the commercial invoice) to a cross-border shipment. Each document has exactly one of file (a chat attachment or a public https link) or content\_base64 (small files only), and file\_name. Each upload goes straight to the carrier, so confirm must be true. Use mode Replace to swap a corrected set. Upload from BookingConfirmed until delivered.
- `freightsimple_create_saved_commodity`: Create saved commodity. Save a reusable commodity definition for this company.
- `freightsimple_update_saved_commodity`: Update saved commodity. Replace a saved commodity's fields. Send every required field again, not only the changed ones.
- `freightsimple_delete_saved_commodity`: Delete saved commodity. Delete a saved commodity by id. This cannot be undone.

### Your UsefulAPI plan (4)

- `freightsimple_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freightsimple_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FreightSimple tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freightsimple_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FreightSimple (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freightsimple_cancel_subscription`: Cancel the paid plan. Cancel every paid FreightSimple subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freightsimple\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FreightSimple in Claude or ChatGPT?

Get carrier quotes for a shipment. Book a quote. Upload customs documents. Check shipment status and tracking. Look up carriers and dangerous goods. Maintain saved commodities. See [what you can do](https://usefulapi.io/freightsimple/#uses) for the details.

### Is this an official FreightSimple product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FreightSimple. The server calls the FreightSimple API with your own FreightSimple access, so it sees only the data that your account can see.

### How do I connect FreightSimple to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FreightSimple by UsefulAPI** and the URL `https://freightsimple.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **FreightSimple company API key** and **Environment**. Then turn on **FreightSimple by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freightsimple https://freightsimple.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freightsimple/#connect).

### How do I connect FreightSimple to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FreightSimple by UsefulAPI** and the URL `https://freightsimple.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **FreightSimple company API key** and **Environment**. Then install **FreightSimple by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FreightSimple MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **FreightSimple company API key** and **Environment**. See [Before you connect](https://usefulapi.io/freightsimple/#setup) for where to find them.

### Do I put my FreightSimple key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FreightSimple company API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FreightSimple credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FreightSimple API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FreightSimple.

### Can the AI change my FreightSimple data?

Yes, if you approve it. 6 of the 12 FreightSimple tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freightsimple_usage_status` is free). They do not change the limits of the FreightSimple API, which still apply. Each subscription covers this FreightSimple server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freightsimple_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freightsimple_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freightsimple_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FreightSimple tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freightsimple_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FreightSimple MCP server page](https://usefulapi.io/freightsimple/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
