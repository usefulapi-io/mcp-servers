# webinar.net MCP server

> Read webinars, schedules, registrants and attendees; register and update people in webinar.net. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by webinar.net).

- Server URL: https://webinar-net.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/webinar-net/

## Connect webinar.net to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name webinar.net by UsefulAPI, URL https://webinar-net.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=webinar.net%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwebinar-net.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http webinar-net https://webinar-net.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install webinar-net@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'webinar.net by UsefulAPI' https://webinar-net.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add webinar-net --url https://webinar-net.usefulapi.io/mcp`, then `codex mcp login webinar-net`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name webinar.net by UsefulAPI, URL https://webinar-net.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name webinar.net by UsefulAPI, URL https://webinar-net.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://webinar-net.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Key** and **API Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find them in webinar.net → **Account Settings → Open API → API Credentials** (the account owner creates them). Your key and secret are used only to call the API on your behalf; they are never shown to anyone. Open API must be enabled on your plan.

## Example requests

- Which of our webinars are scheduled for next week, and when does each one start?
- How many people registered for our last webinar, and how many attended live?
- Show the registration form fields of our product demo webinar.
- Register jane@example.com for the onboarding webinar with her first and last name.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this webinar.net server only.

## Tools (15)

### Read only (9)

- `webinarnet_list_webinars`: List webinars. List the webinars in the account, one page at a time, with title, language, screen-sharing and green-room settings, and the latest schedule. Good first call to find a webinar id.
- `webinarnet_get_webinar`: Get a webinar. Get one webinar by id: title, language, source, URLs and the latest schedule.
- `webinarnet_get_webinar_summary`: Get a webinar summary. Get the summary of one webinar: title, folders, start date, duration, and the registrant, live attendee, on-demand attendee and no-show counts.
- `webinarnet_list_schedules`: List webinar schedules. List the schedules (session dates and times) of one webinar, with their type, status and time zone.
- `webinarnet_get_schedule`: Get a webinar schedule. Get one schedule of a webinar: start, end, time zone and status.
- `webinarnet_get_registration_form_fields`: Get registration form fields. List the registration form fields of one webinar: key, label, type, order and whether each field is required. Call this before webinarnet\_create\_registrant to get the right keys.
- `webinarnet_list_registrants`: List webinar registrants. List the registrants of one webinar, one page at a time, with their registration fields, source and date. Personal data: only read what the task needs.
- `webinarnet_get_registrant`: Get a webinar registrant. Get one registrant of a webinar by id, with the registration fields and the registration date. Personal data.
- `webinarnet_list_attendees`: List webinar attendees. List the attendees of one webinar, one page at a time: live and on-demand attendance flags, join dates and watch durations, and optionally each attendee's activities. Personal data: only read what the task needs.

### Changes data (2)

- `webinarnet_create_registrant`: Register a person for a webinar. Add a registrant to a webinar. This creates a real registration on the webinar. Get the field keys with webinarnet\_get\_registration\_form\_fields first. Not idempotent: a second call creates a second registrant.
- `webinarnet_update_registrant`: Update a webinar registrant. Change the registration answers of one registrant. Send the fields to change, with their keys from webinarnet\_get\_registration\_form\_fields. Repeating the same call gives the same result.

### Your UsefulAPI plan (4)

- `webinarnet_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `webinarnet_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the webinar.net tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `webinarnet_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for webinar.net (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `webinarnet_cancel_subscription`: Cancel the paid plan. Cancel every paid webinar.net subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run webinarnet\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with webinar.net in Claude or ChatGPT?

Review a webinar after it ends. List upcoming webinars and schedules. Look up one registrant. Register people for a webinar. Correct a registrant. See [what you can do](https://usefulapi.io/webinar-net/#uses) for the details.

### Is this an official webinar.net product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by webinar.net. The server calls the webinar.net API with your own webinar.net access, so it sees only the data that your account can see.

### How do I connect webinar.net to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **webinar.net by UsefulAPI** and the URL `https://webinar-net.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API Key** and **API Secret**. Then turn on **webinar.net by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http webinar-net https://webinar-net.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/webinar-net/#connect).

### How do I connect webinar.net to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **webinar.net by UsefulAPI** and the URL `https://webinar-net.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API Key** and **API Secret**. Then install **webinar.net by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted webinar.net MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API Key** and **API Secret**. See [Before you connect](https://usefulapi.io/webinar-net/#setup) for where to find them.

### Do I put my webinar.net key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Key** and **API Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my webinar.net credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the webinar.net API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in webinar.net.

### Can the AI change my webinar.net data?

Yes, if you approve it. 2 of the 11 webinar.net tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`webinarnet_usage_status` is free). They do not change the limits of the webinar.net API, which still apply. Each subscription covers this webinar.net server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `webinarnet_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `webinarnet_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `webinarnet_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a webinar.net tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `webinarnet_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [webinar.net MCP server page](https://usefulapi.io/webinar-net/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
