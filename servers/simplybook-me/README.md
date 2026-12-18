# SimplyBook.me MCP server

> List services, slots and bookings, and create or cancel bookings in SimplyBook.me. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SimplyBook.me).

- Server URL: https://simplybook-me.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/simplybook-me/

## Connect SimplyBook.me to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SimplyBook.me by UsefulAPI, URL https://simplybook-me.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SimplyBook.me%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsimplybook-me.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http simplybook-me https://simplybook-me.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install simplybook-me@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SimplyBook.me by UsefulAPI' https://simplybook-me.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add simplybook-me --url https://simplybook-me.usefulapi.io/mcp`, then `codex mcp login simplybook-me`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SimplyBook.me by UsefulAPI, URL https://simplybook-me.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SimplyBook.me by UsefulAPI, URL https://simplybook-me.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://simplybook-me.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company login**, **User login**, **API User Key** and **SimplyBook.me region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in SimplyBook.me admin under **Settings → API User Keys**. Revoke the key there to end access. Booking and client data pass through UsefulAPI to your selected AI assistant and its provider.

## Example requests

- What bookings do we have for tomorrow, and with which provider?
- Which services does our company offer, and what are their IDs?
- Find the client named Anna Kovac and show her last bookings.
- Show the free slots for our massage service with Petra on Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SimplyBook.me server only.

## Tools (21)

### Read only (14)

- `simplybook_get_company_info`: Get company information. Get the company profile of the connected SimplyBook.me account.
- `simplybook_list_categories`: List service categories. List the service categories of the company.
- `simplybook_list_locations`: List locations. List the provider locations of the company.
- `simplybook_list_statuses`: List booking statuses. List the booking statuses the company uses.
- `simplybook_list_services`: List services. List the services of the company, optionally filtered by text. Use this to find service IDs.
- `simplybook_get_service`: Get a service. Fetch one service by ID.
- `simplybook_list_providers`: List providers. List the providers (staff) of the company, optionally for one service. Use this to find provider IDs.
- `simplybook_get_provider`: Get a provider. Fetch one provider by ID.
- `simplybook_get_available_slots`: Get available time slots. List the free start times of one service with one provider on one day.
- `simplybook_list_bookings`: List bookings. List bookings with optional filters. Dates are YYYY-MM-DD.
- `simplybook_get_booking`: Get a booking. Fetch one booking by ID, with its service, provider, client and time.
- `simplybook_list_clients`: List clients. List the clients of the company, optionally filtered by name, email or phone.
- `simplybook_get_client`: Get a client. Fetch one client by ID.
- `simplybook_list_invoices`: List invoices. List orders and invoices, optionally for one client or one date range (YYYY-MM-DD).

### Changes data (3)

- `simplybook_create_booking`: Create a booking. Book one service with one provider at a start time for an existing or new client. This sends the client a confirmation.
- `simplybook_cancel_booking`: Cancel a booking. Cancel one booking by ID. The client may receive a cancellation message.
- `simplybook_create_client`: Create a client. Add a client record with a name and optional email and phone.

### Your UsefulAPI plan (4)

- `simplybook_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `simplybook_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SimplyBook.me tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `simplybook_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SimplyBook.me (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `simplybook_cancel_subscription`: Cancel the paid plan. Cancel every paid SimplyBook.me subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run simplybook\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SimplyBook.me in Claude or ChatGPT?

Check tomorrow's bookings. Find open slots for a service. Book a client into a slot. Cancel a booking. Add a client record. See [what you can do](https://usefulapi.io/simplybook-me/#uses) for the details.

### Is this an official SimplyBook.me product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SimplyBook.me. The server calls the SimplyBook.me API with your own SimplyBook.me access, so it sees only the data that your account can see.

### How do I connect SimplyBook.me to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SimplyBook.me by UsefulAPI** and the URL `https://simplybook-me.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Company login**, **User login**, **API User Key** and **SimplyBook.me region**. Then turn on **SimplyBook.me by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http simplybook-me https://simplybook-me.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/simplybook-me/#connect).

### How do I connect SimplyBook.me to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SimplyBook.me by UsefulAPI** and the URL `https://simplybook-me.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Company login**, **User login**, **API User Key** and **SimplyBook.me region**. Then install **SimplyBook.me by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SimplyBook.me MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Company login**, **User login**, **API User Key** and **SimplyBook.me region**. See [Before you connect](https://usefulapi.io/simplybook-me/#setup) for where to find them.

### Do I put my SimplyBook.me key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company login**, **User login**, **API User Key** and **SimplyBook.me region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SimplyBook.me credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SimplyBook.me API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SimplyBook.me.

### Can the AI change my SimplyBook.me data?

Yes, if you approve it. 3 of the 17 SimplyBook.me tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`simplybook_usage_status` is free). They do not change the limits of the SimplyBook.me API, which still apply. Each subscription covers this SimplyBook.me server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `simplybook_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `simplybook_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `simplybook_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SimplyBook.me tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `simplybook_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SimplyBook.me MCP server page](https://usefulapi.io/simplybook-me/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
