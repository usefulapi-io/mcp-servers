# Arketa MCP server

> Read classes, reservations, clients and purchases; book and check in clients in Arketa. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Arketa).

- Server URL: https://arketa.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/arketa/

## Connect Arketa to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Arketa by UsefulAPI, URL https://arketa.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Arketa%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Farketa.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http arketa https://arketa.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install arketa@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Arketa by UsefulAPI' https://arketa.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add arketa --url https://arketa.usefulapi.io/mcp`, then `codex mcp login arketa`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Arketa by UsefulAPI, URL https://arketa.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Arketa by UsefulAPI, URL https://arketa.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://arketa.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Arketa Partner ID** and **Arketa API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Arketa → **Settings → Integrations → Arketa Partner API**. Click **Generate API key** and copy it. The key is used only to call the Arketa API on your behalf.

## Example requests

- Which classes are booked this week, and how full is each one?
- Who is booked into tomorrow's 7am class, and who has already checked in?
- List the clients who joined in the last 30 days.
- Check in every reservation for the 6pm class at our downtown location.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Arketa server only.

## Tools (15)

### Read only (9)

- `arketa_list_locations`: List studio locations. List the studio's locations (name, address, deleted flag, updated\_at). Good first call to get location ids for the other tools.
- `arketa_list_rooms`: List rooms at a location. List the rooms of one location.
- `arketa_list_classes`: List classes. List classes (schedule entries) with optional location and date filters. Use start\_date and end\_date to see one week.
- `arketa_get_class`: Get a class. Get one class by id (time, room, instructor, capacity, booked count).
- `arketa_list_class_reservations`: List reservations for a class. List who is booked into one class, with reservation ids and check-in state.
- `arketa_list_clients`: List clients. List the studio's clients (name, contact fields, updated\_at). Use updated\_at\_min to fetch only recent changes.
- `arketa_get_client`: Get a client. Get one client by id.
- `arketa_list_purchases`: List client purchases. List client purchases: packages and subscriptions that reservations draw on.
- `arketa_list_referrals`: List referrals. List referrals from the studio's referral program.

### Changes data (2)

- `arketa_create_reservation`: Book a client into a class. WRITE: book one client into a class. Live data, no undo tool: it uses one credit from the purchase\_id you pass. For an existing client give client\_id and purchase\_id. For a new client give first\_name, last\_name and email.
- `arketa_check_in_reservation`: Check a client in. WRITE: mark one reservation as checked in (attendance). Changes live attendance data.

### Your UsefulAPI plan (4)

- `arketa_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `arketa_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Arketa tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `arketa_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Arketa (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `arketa_cancel_subscription`: Cancel the paid plan. Cancel every paid Arketa subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run arketa\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Arketa in Claude or ChatGPT?

See which classes are booked this week. Check who is booked into one class. Find the locations and rooms of the studio. Read clients changed since a given time. Review client purchases and referrals. Book a client or check one in. See [what you can do](https://usefulapi.io/arketa/#uses) for the details.

### Is this an official Arketa product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Arketa. The server calls the Arketa API with your own Arketa access, so it sees only the data that your account can see.

### How do I connect Arketa to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Arketa by UsefulAPI** and the URL `https://arketa.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Arketa Partner ID** and **Arketa API key**. Then turn on **Arketa by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http arketa https://arketa.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/arketa/#connect).

### How do I connect Arketa to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Arketa by UsefulAPI** and the URL `https://arketa.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Arketa Partner ID** and **Arketa API key**. Then install **Arketa by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Arketa MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Arketa Partner ID** and **Arketa API key**. See [Before you connect](https://usefulapi.io/arketa/#setup) for where to find them.

### Do I put my Arketa key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Arketa Partner ID** and **Arketa API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Arketa credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Arketa API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Arketa.

### Can the AI change my Arketa data?

Yes, if you approve it. 2 of the 11 Arketa tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`arketa_usage_status` is free). They do not change the limits of the Arketa API, which still apply. Each subscription covers this Arketa server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `arketa_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `arketa_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `arketa_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Arketa tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `arketa_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Arketa MCP server page](https://usefulapi.io/arketa/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
