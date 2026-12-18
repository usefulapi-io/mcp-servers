# Balíkobot MCP server

> Track parcels, list carriers and pickup points; create, label and submit shipments in Balíkobot. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Balíkobot).

- Server URL: https://balikobot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/balikobot/

## Connect Balíkobot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Balíkobot by UsefulAPI, URL https://balikobot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bal%C3%ADkobot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbalikobot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http balikobot https://balikobot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install balikobot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Balíkobot by UsefulAPI' https://balikobot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add balikobot --url https://balikobot.usefulapi.io/mcp`, then `codex mcp login balikobot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Balíkobot by UsefulAPI, URL https://balikobot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Balíkobot by UsefulAPI, URL https://balikobot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://balikobot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Balíkobot API login** and **Balíkobot API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Balíkobot **client zone** (API access). Use the **test** key first: test and production keys are different. A test key returns mock data or uses the carrier's test environment, depending on the carrier. Your key is used only to call the Balíkobot API on your behalf. Your account id comes from the API login, so a new key keeps your subscription. The key is never shown to anyone. Client-zone access is arranged with Balíkobot (balikobot@balikobot.cz). Creating and submitting shipments acts on your carrier accounts.

## Example requests

- Which carriers are active on my Balíkobot account, and which services can I use with DPD?
- Create a DPD shipment for order 1234 to Jan Novák in Brno, 2.5 kg, and make its label.
- Show the tracking history of these three packages and tell me which ones were delivered.
- List the Zásilkovna pickup points in Prague that accept parcels.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Balíkobot server only.

## Tools (16)

### Read only (9)

- `balikobot_whoami`: Check login and account. Show the account behind the API login: sender data, whether the keys are test or production, and the carriers active for these keys. Use it first to confirm the connection. Balíkobot API: GET /info/whoami.
- `balikobot_list_carriers`: List carriers. List every carrier implemented in Balíkobot, with its slug (use it as the carrier in other tools). Balíkobot API: GET /info/carriers.
- `balikobot_list_services`: List services of a carrier. List the service types of one carrier. Use the returned service\_type value in balikobot\_create\_shipment. Balíkobot API: GET /{carrier}/services.
- `balikobot_get_activated_services`: Get activated services of a carrier. Show whether a carrier is active for this account and which service types are activated (with home, box and pickup delivery flags where the carrier sends them). Balíkobot API: GET /{carrier}/activatedservices.
- `balikobot_list_pickup_points`: List pickup points. List the pickup branches, parcel boxes or delivery points of a carrier for one service and country. Use the id as branch\_id in balikobot\_create\_shipment. Balíkobot API: GET /{carrier}/branches/service/{service\_type}/country/{country}.
- `balikobot_list_unsent_packages`: List packages not yet sent. List the packages of one carrier that were created but not yet submitted to the carrier (order), with their basic data. Use it to see what still needs balikobot\_order\_package. Balíkobot API: GET /{carrier}/overview.
- `balikobot_get_package`: Get a package. Show the complete data of one package by its Balíkobot package id: recipient, weights, status and labels. Balíkobot API: GET /{carrier}/package/package\_id/{package\_id}.
- `balikobot_get_pickup_order`: Get a pickup order. Show one submitted order (the batch sent to the carrier): its package ids, the label file and the handover document. Balíkobot API: GET /{carrier}/orderview/{order\_id}.
- `balikobot_track_packages`: Track packages. Return the full tracking history of up to 4 shipments, by Balíkobot package ids or by carrier shipment ids (send one kind, not both). Balíkobot API: POST /v2/{carrier}/track.

### Changes data (3)

- `balikobot_create_shipment`: Create a shipment. Create one shipment with a carrier: one or more pieces that share one eid, in one call. It only creates the shipment in Balíkobot; it is not submitted to the carrier until balikobot\_order\_package runs. Use balikobot\_list\_services and balikobot\_get\_activated\_services first. Balíkobot API: POST /{carrier}/add.
- `balikobot_get_labels`: Make labels. Make the shipping labels (one PDF) for up to 20 packages of one carrier. Re-making labels does not change the shipment. Balíkobot API: POST /{carrier}/labels.
- `balikobot_order_package`: Submit a package to the carrier. Submit one package to the carrier's system (the order step; mandatory for every shipment). This does not book a physical pickup. Submit each package once; a repeat may be refused. Balíkobot API: POST /{carrier}/order.

### Your UsefulAPI plan (4)

- `balikobot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `balikobot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Balíkobot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `balikobot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Balíkobot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `balikobot_cancel_subscription`: Cancel the paid plan. Cancel every paid Balíkobot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run balikobot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Balíkobot in Claude or ChatGPT?

Check the account and the active carriers. Track parcels in one call. Find a pickup point for a parcel. Create a shipment and make its labels. Submit packages to the carrier. See [what you can do](https://usefulapi.io/balikobot/#uses) for the details.

### Is this an official Balíkobot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Balíkobot. The server calls the Balíkobot API with your own Balíkobot access, so it sees only the data that your account can see.

### How do I connect Balíkobot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Balíkobot by UsefulAPI** and the URL `https://balikobot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Balíkobot API login** and **Balíkobot API key**. Then turn on **Balíkobot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http balikobot https://balikobot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/balikobot/#connect).

### How do I connect Balíkobot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Balíkobot by UsefulAPI** and the URL `https://balikobot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Balíkobot API login** and **Balíkobot API key**. Then install **Balíkobot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Balíkobot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Balíkobot API login** and **Balíkobot API key**. See [Before you connect](https://usefulapi.io/balikobot/#setup) for where to find them.

### Do I put my Balíkobot key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Balíkobot API login** and **Balíkobot API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Balíkobot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Balíkobot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Balíkobot.

### Can the AI change my Balíkobot data?

Yes, if you approve it. 3 of the 12 Balíkobot tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`balikobot_usage_status` is free). They do not change the limits of the Balíkobot API, which still apply. Each subscription covers this Balíkobot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `balikobot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `balikobot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `balikobot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Balíkobot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `balikobot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Balíkobot MCP server page](https://usefulapi.io/balikobot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
