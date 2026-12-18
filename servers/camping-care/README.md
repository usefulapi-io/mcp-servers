# Camping.care MCP server

> Read reservations, invoices and availability; check in, confirm or cancel bookings in Camping.care. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Camping.care).

- Server URL: https://camping-care.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/camping-care/

## Connect Camping.care to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Camping.care by UsefulAPI, URL https://camping-care.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Camping.care%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcamping-care.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http camping-care https://camping-care.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install camping-care@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Camping.care by UsefulAPI' https://camping-care.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add camping-care --url https://camping-care.usefulapi.io/mcp`, then `codex mcp login camping-care`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Camping.care by UsefulAPI, URL https://camping-care.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Camping.care by UsefulAPI, URL https://camping-care.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://camping-care.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Camping.care private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Camping.care → **Settings → API keys**. Each key belongs to one administration and only has the rights you tick. The login check calls the users.get right, so the key needs it. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which reservations arrive on my campsite tomorrow?
- Is pitch 12 free from 14 to 18 July?
- Show the invoice for reservation 1940 and whether it is paid.
- Check in the guest of reservation 1940.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Camping.care server only.

## Tools (17)

### Read only (9)

- `campingcare_get_current_user`: Get the API key's user. Show the user behind this API key and its scopes (rights). Good first call to confirm the key works.
- `campingcare_list_administrations`: List administrations. List the administrations (campsites or parks) this API key can reach, with their accommodations if requested.
- `campingcare_list_accommodations`: List accommodations. List accommodations (pitches, houses, rental units) with their status.
- `campingcare_get_accommodation`: Get an accommodation. Get one accommodation by id.
- `campingcare_list_reservations`: List reservations. List reservations, filtered by status and by exact arrival, departure or created date. For a date range, call once per day.
- `campingcare_get_reservation`: Get a reservation. Get one reservation by id, with its price rows and the main guest contact.
- `campingcare_get_contact`: Get a guest contact. Get one guest or customer contact by id, with its meta data.
- `campingcare_get_invoice`: Get an invoice. Get one invoice by id, with its rows, payments, contact and reservation.
- `campingcare_check_availability`: Check availability. List the places (pitches) that are free for a date range, for one accommodation.

### Changes data (4)

- `campingcare_confirm_reservation`: Confirm a reservation. Set one reservation to confirmed. One reservation per call.
- `campingcare_check_in_reservation`: Check in a reservation. Set one reservation to checked in. One reservation per call.
- `campingcare_check_out_reservation`: Check out a reservation. Set one reservation to checked out. One reservation per call.
- `campingcare_cancel_reservation`: Cancel a reservation. Cancel one reservation. One reservation per call. The vendor applies its own cancellation rules; this server cannot undo a cancel.

### Your UsefulAPI plan (4)

- `campingcare_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `campingcare_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Camping.care tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `campingcare_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Camping.care (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `campingcare_cancel_subscription`: Cancel the paid plan. Cancel every paid Camping.care subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run campingcare\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Camping.care in Claude or ChatGPT?

See who arrives on a given day. Check which pitches are open for a date range. See whether a reservation invoice is paid. Check guests in and out. Confirm or cancel a reservation. See [what you can do](https://usefulapi.io/camping-care/#uses) for the details.

### Is this an official Camping.care product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Camping.care. The server calls the Camping.care API with your own Camping.care access, so it sees only the data that your account can see.

### How do I connect Camping.care to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Camping.care by UsefulAPI** and the URL `https://camping-care.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Camping.care private API key**. Then turn on **Camping.care by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http camping-care https://camping-care.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/camping-care/#connect).

### How do I connect Camping.care to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Camping.care by UsefulAPI** and the URL `https://camping-care.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Camping.care private API key**. Then install **Camping.care by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Camping.care MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Camping.care private API key**. See [Before you connect](https://usefulapi.io/camping-care/#setup) for where to find it.

### Do I put my Camping.care key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Camping.care private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Camping.care credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Camping.care API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Camping.care.

### Can the AI change my Camping.care data?

Yes, if you approve it. 4 of the 13 Camping.care tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`campingcare_usage_status` is free). They do not change the limits of the Camping.care API, which still apply. Each subscription covers this Camping.care server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `campingcare_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `campingcare_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `campingcare_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Camping.care tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `campingcare_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Camping.care MCP server page](https://usefulapi.io/camping-care/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
