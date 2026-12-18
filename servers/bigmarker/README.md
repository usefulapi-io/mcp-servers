# BigMarker MCP server

> Read conferences, registrants, attendees and recordings; register and cancel people in BigMarker. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BigMarker).

- Server URL: https://bigmarker.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bigmarker/

## Connect BigMarker to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BigMarker by UsefulAPI, URL https://bigmarker.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BigMarker%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbigmarker.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bigmarker https://bigmarker.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bigmarker@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BigMarker by UsefulAPI' https://bigmarker.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bigmarker --url https://bigmarker.usefulapi.io/mcp`, then `codex mcp login bigmarker`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BigMarker by UsefulAPI, URL https://bigmarker.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BigMarker by UsefulAPI, URL https://bigmarker.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bigmarker.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BigMarker API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in BigMarker → **Settings → API keys**. If the page shows no key, ask BigMarker support (support@bigmarker.com) to enable API access. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which webinars do we have in the next 30 days, and how many people registered for each?
- Show the no-shows of last week's product demo webinar.
- How many minutes did people watch the recording of our onboarding webinar?
- Register jane@example.com for the Thursday webinar.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BigMarker server only.

## Tools (19)

### Read only (13)

- `bigmarker_list_conferences`: List conferences. List webinars and events from all channels the key can reach. Filter by type (future, past, happening\_now ...), title text and a time range. Default type is future.
- `bigmarker_get_conference`: Get a conference. Get one webinar or event by id: title, address, purpose, schedule and settings.
- `bigmarker_search_conferences`: Search conferences. Search conferences across all channels by title, a time range or a list of ids. Read-only.
- `bigmarker_list_channels`: List channels. List all channels (id, url, name, overview) the key can access.
- `bigmarker_get_channel`: Get a channel. Get one channel by id: url, name, overview and description.
- `bigmarker_list_channel_conferences`: List channel conferences with stats. List the conferences of one channel with registration and attendance totals (registrations, live attendees, on-demand viewers).
- `bigmarker_list_registrations`: List registrants of a conference. List the people registered for a conference: name, email, personal enter URL and certificate state. Use include\_all\_status to also see canceled or pending ones. Personal data.
- `bigmarker_list_attendees`: List attendees of a conference. List who attended a conference live, with enter and leave times, duration, chat, Q&A and poll counts. Personal data.
- `bigmarker_list_no_shows`: List no-shows of a conference. List registrants who did not attend the conference, with registration date, country and traffic source. Personal data.
- `bigmarker_get_event_summary`: Get a conference summary. Get the summary report of a conference: total live minutes watched, creator and creation date.
- `bigmarker_list_presenters`: List presenters of a conference. List the presenters of a conference: name, email, display settings and page URL.
- `bigmarker_get_recording`: Get recording status. Get the recording status of a conference.
- `bigmarker_list_recording_views`: List recording views. List the on-demand views of a conference recording: registrant id, time and minutes watched.

### Changes data (2)

- `bigmarker_register_user`: Register a person for a conference. WRITE: register a person for a conference. BigMarker may send the person a confirmation email. Returns the personal URL the person uses to enter.
- `bigmarker_cancel_registration`: Cancel a registration. WRITE: cancel the registration of one person for a conference. Returns the registration id and its new status.

### Your UsefulAPI plan (4)

- `bigmarker_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bigmarker_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BigMarker tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bigmarker_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BigMarker (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bigmarker_cancel_subscription`: Cancel the paid plan. Cancel every paid BigMarker subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bigmarker\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BigMarker in Claude or ChatGPT?

Review the results of a conference. Find upcoming conferences. Check recording views. Compare the conferences of a channel. Register a person for a conference. See [what you can do](https://usefulapi.io/bigmarker/#uses) for the details.

### Is this an official BigMarker product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BigMarker. The server calls the BigMarker API with your own BigMarker access, so it sees only the data that your account can see.

### How do I connect BigMarker to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BigMarker by UsefulAPI** and the URL `https://bigmarker.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BigMarker API key**. Then turn on **BigMarker by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bigmarker https://bigmarker.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bigmarker/#connect).

### How do I connect BigMarker to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BigMarker by UsefulAPI** and the URL `https://bigmarker.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BigMarker API key**. Then install **BigMarker by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BigMarker MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **BigMarker API key**. See [Before you connect](https://usefulapi.io/bigmarker/#setup) for where to find it.

### Do I put my BigMarker key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BigMarker API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BigMarker credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BigMarker API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BigMarker.

### Can the AI change my BigMarker data?

Yes, if you approve it. 2 of the 15 BigMarker tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bigmarker_usage_status` is free). They do not change the limits of the BigMarker API, which still apply. Each subscription covers this BigMarker server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bigmarker_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bigmarker_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bigmarker_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BigMarker tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bigmarker_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BigMarker MCP server page](https://usefulapi.io/bigmarker/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
