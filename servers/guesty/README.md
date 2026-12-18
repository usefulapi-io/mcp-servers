# Guesty MCP server

> Read listings, calendars, reservations, guests, tasks and inbox; create tasks in Guesty. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Guesty).

- Server URL: https://guesty.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/guesty/

## Connect Guesty to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Guesty by UsefulAPI, URL https://guesty.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Guesty%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fguesty.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http guesty https://guesty.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install guesty@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Guesty by UsefulAPI' https://guesty.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add guesty --url https://guesty.usefulapi.io/mcp`, then `codex mcp login guesty`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Guesty by UsefulAPI, URL https://guesty.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Guesty by UsefulAPI, URL https://guesty.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://guesty.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Guesty Client ID** and **Guesty Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Guesty, open **Integrations → Developer tools → OAuth applications**, create an API application and copy both values. Guesty shows the client secret only once. Guesty allows five new tokens per client id per day, so use one application for this connection.

## Example requests

- Which reservations check in this week, and which are still unconfirmed?
- Is the Harbour Flat free from 24 to 27 December?
- List the open cleaning tasks for tomorrow and who is assigned to each one.
- Show the unread guest messages in the inbox and the listing each one is about.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Guesty server only.

## Tools (18)

### Read only (13)

- `guesty_get_account`: Get account. Get the Guesty account this connection belongs to: name, timezone and status. A cheap first call to confirm the connection works.
- `guesty_list_listings`: List listings. List the properties (listings) in the account. Filter by search text, city, active or listed state, tags or ids.
- `guesty_get_listing`: Get listing. Get one listing with its address, room details, timezone and settings.
- `guesty_get_listing_calendar`: Get listing calendar. Get the day-by-day calendar of one listing: price, availability status, minimum nights, blocks and the reservation on each day. For multi-unit listings, check the allotment on each day as well as the status.
- `guesty_search_reservations`: Search reservations. Search reservations by status, source, listing, confirmation code, check-in or check-out date, or last update time. Returns one page; use skip for more.
- `guesty_list_guests`: List guests. List guests with the columns you choose. Filters are a JSON object in Guesty's filter syntax, e.g. {"allergies":{"@in":\["feather"\]}}.
- `guesty_get_guest`: Get guest. Get one guest's profile: name, contact details, notes and tags.
- `guesty_list_tasks`: List tasks. List operations tasks (cleaning, maintenance, check-in and others) with the columns you choose.
- `guesty_get_task`: Get task. Get one task with its status, schedule, checklist and assignee.
- `guesty_list_conversations`: List conversations. List inbox conversations with guests, owners or direct owner chats, newest first. Use the cursor values to page.
- `guesty_list_conversation_posts`: List conversation messages. List the messages in one inbox conversation. Use the cursor values to page.
- `guesty_list_owners`: List owners. List property owners in the account.
- `guesty_list_reviews`: List reviews. List guest reviews, newest update first. Filter by channel, listing, reservation or update time.

### Changes data (1)

- `guesty_create_task`: Create task. Create one operations task on a listing or reservation. Creates a new record; this server offers no delete.

### Your UsefulAPI plan (4)

- `guesty_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `guesty_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Guesty tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `guesty_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Guesty (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `guesty_cancel_subscription`: Cancel the paid plan. Cancel every paid Guesty subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run guesty\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Guesty in Claude or ChatGPT?

See this week's arrivals and unconfirmed bookings. Check whether a property is available for dates. Review the cleaning and maintenance tasks. Review the newest guest and owner conversations. Create a turnover task after a guest checks out. See [what you can do](https://usefulapi.io/guesty/#uses) for the details.

### Is this an official Guesty product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Guesty. The server calls the Guesty API with your own Guesty access, so it sees only the data that your account can see.

### How do I connect Guesty to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Guesty by UsefulAPI** and the URL `https://guesty.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Guesty Client ID** and **Guesty Client Secret**. Then turn on **Guesty by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http guesty https://guesty.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/guesty/#connect).

### How do I connect Guesty to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Guesty by UsefulAPI** and the URL `https://guesty.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Guesty Client ID** and **Guesty Client Secret**. Then install **Guesty by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Guesty MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Guesty Client ID** and **Guesty Client Secret**. See [Before you connect](https://usefulapi.io/guesty/#setup) for where to find them.

### Do I put my Guesty key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Guesty Client ID** and **Guesty Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Guesty credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Guesty API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Guesty.

### Can the AI change my Guesty data?

Yes, if you approve it. 1 of the 14 Guesty tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`guesty_usage_status` is free). They do not change the limits of the Guesty API, which still apply. Each subscription covers this Guesty server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `guesty_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `guesty_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `guesty_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Guesty tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `guesty_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Guesty MCP server page](https://usefulapi.io/guesty/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
