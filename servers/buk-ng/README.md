# Buk.ng MCP server

> List services, customers and bookings, and read booking page insights in Buk.ng. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Buk.ng).

- Server URL: https://buk-ng.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/buk-ng/

## Connect Buk.ng to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Buk.ng by UsefulAPI, URL https://buk-ng.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Buk.ng%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbuk-ng.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http buk-ng https://buk-ng.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install buk-ng@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Buk.ng by UsefulAPI' https://buk-ng.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add buk-ng --url https://buk-ng.usefulapi.io/mcp`, then `codex mcp login buk-ng`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Buk.ng by UsefulAPI, URL https://buk-ng.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Buk.ng by UsefulAPI, URL https://buk-ng.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://buk-ng.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buk.ng API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The business owner creates the key in Buk.ng → **Settings → Developers**, and API access must be switched on there. This server only reads your data and never changes bookings or customers. Your key is used only to call the Buk.ng API for you.

## Example requests

- Which services can customers book right now, and what do they cost?
- List this week's confirmed bookings and who is assigned to each.
- How many visits did our booking page get in the last 30 days, and where did they come from?
- Find the customer with the phone number +2348031234567 and show their bookings.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Buk.ng server only.

## Tools (10)

### Read only (6)

- `buk_get_account`: Get API key and business. Show the permissions (scopes) and mode (live or test) of the connected Buk.ng API key, and the business's name and timezone. Call it first to confirm the connection.
- `buk_list_services`: List services. List everything the business offers: name, description, duration in minutes, price (a decimal string in NGN) and whether it is bookable now. Not paged. Set active to true for bookable services only.
- `buk_list_customers`: List customers. List the business's customer records (id, name, phone, email, createdAt). Returns personal data. Look up one customer with email or phone, or page through all of them. One page per call: pass nextCursor back as cursor until it is null.
- `buk_list_bookings`: List bookings. List appointments, newest first, with service, customer, staff (may be null), location, payment and join link. Filter by date range, status or your own externalReference. One page per call (up to 100): pass nextCursor back as cursor until it is null.
- `buk_get_insights`: Get page insights. Get visits to the business's booking page, Explore profile and website, where visitors came from, and what they did next. The response also has the previous period for comparison. Aggregates only. Needs a paid plan (Starter and above).
- `buk_get_website_insights`: Get website insights. Get the live visit figures for the business's website (this hour and today against the usual) and the period report with top pages, devices and tips. Returns connected: false when no website reports to Buk. Needs a paid plan.

### Your UsefulAPI plan (4)

- `buk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `buk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Buk.ng tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `buk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Buk.ng (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `buk_cancel_subscription`: Cancel the paid plan. Cancel every paid Buk.ng subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run buk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Buk.ng in Claude or ChatGPT?

Check what customers can book. Review bookings for a period. Find a customer and their visits. Measure booking page and website traffic. Confirm the key and the business. See [what you can do](https://usefulapi.io/buk-ng/#uses) for the details.

### Is this an official Buk.ng product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Buk.ng. The server calls the Buk.ng API with your own Buk.ng access, so it sees only the data that your account can see.

### How do I connect Buk.ng to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Buk.ng by UsefulAPI** and the URL `https://buk-ng.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Buk.ng API key**. Then turn on **Buk.ng by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http buk-ng https://buk-ng.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/buk-ng/#connect).

### How do I connect Buk.ng to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Buk.ng by UsefulAPI** and the URL `https://buk-ng.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Buk.ng API key**. Then install **Buk.ng by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Buk.ng MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Buk.ng API key**. See [Before you connect](https://usefulapi.io/buk-ng/#setup) for where to find it.

### Do I put my Buk.ng key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buk.ng API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Buk.ng credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Buk.ng API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Buk.ng.

### Can the AI change my Buk.ng data?

All 6 Buk.ng tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`buk_usage_status` is free). They do not change the limits of the Buk.ng API, which still apply. Each subscription covers this Buk.ng server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `buk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `buk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `buk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Buk.ng tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `buk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Buk.ng MCP server page](https://usefulapi.io/buk-ng/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
