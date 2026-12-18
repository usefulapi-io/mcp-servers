# Boxtal MCP server

> Find parcel points, create and cancel shipping orders, read tracking and documents in Boxtal. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Boxtal).

- Server URL: https://boxtal.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/boxtal/

## Connect Boxtal to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Boxtal by UsefulAPI, URL https://boxtal.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Boxtal%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fboxtal.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http boxtal https://boxtal.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install boxtal@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Boxtal by UsefulAPI' https://boxtal.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add boxtal --url https://boxtal.usefulapi.io/mcp`, then `codex mcp login boxtal`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Boxtal by UsefulAPI, URL https://boxtal.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Boxtal by UsefulAPI, URL https://boxtal.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://boxtal.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Boxtal access key** and **Boxtal secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a v3 API application in the Boxtal developer app on your own Boxtal account, then copy its access key and secret key. Use production keys (test keys do not work here). Creating orders needs deferred payment enabled on your Boxtal account. Your keys are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which parcel points near 75001 accept Mondial Relay parcels?
- What is the status and tracking history of shipping order 1234?
- Create a shipment of a 2 kg parcel to Lyon with Colissimo.
- Get the label for shipping order 1234.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Boxtal server only.

## Tools (11)

### Read only (5)

- `boxtal_list_content_categories`: List content categories. List the Boxtal content categories (what a parcel contains) that a shipping order accepts.
- `boxtal_find_parcel_points`: Find parcel points. Find parcel pickup and drop-off points (relay points, lockers) near an address, optionally for chosen networks.
- `boxtal_get_shipping_order`: Get a shipping order. Get one Boxtal shipping order: its status (PENDING, REQUESTED, CONFIRMED or CANCELLED), dates and prices.
- `boxtal_get_tracking`: Get shipment tracking. Get the tracking history of the packages in a shipping order (status, events, tracking number).
- `boxtal_get_shipping_documents`: Get shipping documents. Get the shipping documents of an order (label, proforma, CN23, voucher) with their download URLs.

### Changes data (2)

- `boxtal_create_shipping_order`: Create and order a shipment. WRITE: creates AND ORDERS a real shipment on the customer's Boxtal account, which is billed to that account. Use it only when the user asks to ship that parcel. The account must have deferred payment (paiement différé) enabled; otherwise Boxtal returns an error with its reason. Choose the carrier with shippingOfferCode (see the Boxtal offer code list) or shippingOfferId (a hosted contract offer).
- `boxtal_cancel_shipping_order`: Cancel a shipping order. WRITE: cancels a shipping order on the customer's Boxtal account. The cancel can fail once the carrier has taken the parcel.

### Your UsefulAPI plan (4)

- `boxtal_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `boxtal_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Boxtal tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `boxtal_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Boxtal (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `boxtal_cancel_subscription`: Cancel the paid plan. Cancel every paid Boxtal subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run boxtal\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Boxtal in Claude or ChatGPT?

Find a parcel point near a customer. Check an order and its tracking. Get the shipping documents of an order. Create a shipment after approval. Cancel a shipping order. See [what you can do](https://usefulapi.io/boxtal/#uses) for the details.

### Is this an official Boxtal product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Boxtal. The server calls the Boxtal API with your own Boxtal access, so it sees only the data that your account can see.

### How do I connect Boxtal to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Boxtal by UsefulAPI** and the URL `https://boxtal.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Boxtal access key** and **Boxtal secret key**. Then turn on **Boxtal by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http boxtal https://boxtal.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/boxtal/#connect).

### How do I connect Boxtal to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Boxtal by UsefulAPI** and the URL `https://boxtal.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Boxtal access key** and **Boxtal secret key**. Then install **Boxtal by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Boxtal MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Boxtal access key** and **Boxtal secret key**. See [Before you connect](https://usefulapi.io/boxtal/#setup) for where to find them.

### Do I put my Boxtal key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Boxtal access key** and **Boxtal secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Boxtal credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Boxtal API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Boxtal.

### Can the AI change my Boxtal data?

Yes, if you approve it. 2 of the 7 Boxtal tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`boxtal_usage_status` is free). They do not change the limits of the Boxtal API, which still apply. Each subscription covers this Boxtal server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `boxtal_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `boxtal_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `boxtal_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Boxtal tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `boxtal_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Boxtal MCP server page](https://usefulapi.io/boxtal/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
