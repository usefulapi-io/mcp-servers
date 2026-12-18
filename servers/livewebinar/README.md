# LiveWebinar MCP server

> Read webinars, sessions, registrants and polls; create scheduled webinars in LiveWebinar. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by LiveWebinar).

- Server URL: https://livewebinar.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/livewebinar/

## Connect LiveWebinar to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name LiveWebinar by UsefulAPI, URL https://livewebinar.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LiveWebinar%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flivewebinar.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http livewebinar https://livewebinar.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install livewebinar@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'LiveWebinar by UsefulAPI' https://livewebinar.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add livewebinar --url https://livewebinar.usefulapi.io/mcp`, then `codex mcp login livewebinar`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name LiveWebinar by UsefulAPI, URL https://livewebinar.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name LiveWebinar by UsefulAPI, URL https://livewebinar.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://livewebinar.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your LiveWebinar account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your webinars, sessions, registrants and polls, and can add a registrant or create a scheduled webinar when you ask it to. You can revoke access any time in your LiveWebinar account settings.

## Example requests

- Which webinars do I have scheduled this month?
- How many people registered for my next webinar?
- Who joined the last session of my onboarding webinar?
- Create a scheduled webinar for Thursday at 10:00 Warsaw time, 60 minutes long.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this LiveWebinar server only.

## Tools (16)

### Read only (10)

- `livewebinar_get_account`: Get my account. Return the signed-in LiveWebinar user (profile, package and sub-user count). Good first call to confirm the connection.
- `livewebinar_list_webinars`: List webinars. List the webinar rooms (widgets) of the signed-in account: name, type, start date, duration, status. The reply is the API's default page.
- `livewebinar_get_webinar`: Get a webinar. Return one webinar room (widget) by its id, with its start date, duration, timezone and room links.
- `livewebinar_list_sessions`: List webinar sessions. List the sessions (live runs) of one webinar: start and end times, active state, participant counts.
- `livewebinar_list_session_participants`: List session participants. List who joined one session of a webinar: names, roles and online state. Personal data: only ask for it when the user needs it.
- `livewebinar_list_registrants`: List registrants. List the people who registered for one webinar, with their registration form answers. Personal data: only ask for it when the user needs it.
- `livewebinar_get_registrant`: Get a registrant. Return one registrant of a webinar by id, with the registration form answers. Personal data.
- `livewebinar_list_polls`: List webinar polls. List the polls of one webinar with their questions and active poll session.
- `livewebinar_list_forms`: List forms. List the registration and lead forms of the account (GET /api/forms). With form\_id: list that form's fields instead (GET /api/forms/{form\_id}/fields), whose names livewebinar\_create\_registrant needs.
- `livewebinar_list_webhooks`: List webhooks. List the webhooks the account has set up, with their target URLs and events.

### Changes data (2)

- `livewebinar_create_webinar`: Create a scheduled webinar. Create a new scheduled webinar in the signed-in account. Call it only when the user asks for a new webinar. start\_date is local time in the given timezone.
- `livewebinar_create_registrant`: Add a webinar registrant. WRITE: add one registrant to a webinar. By default the registrant gets the confirmation and access-link email. Without confirm: true it only returns a preview and writes nothing: show the preview to the user and ask the user before you confirm. Field names come from livewebinar\_list\_forms. Personal data.

### Your UsefulAPI plan (4)

- `livewebinar_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `livewebinar_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the LiveWebinar tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `livewebinar_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for LiveWebinar (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `livewebinar_cancel_subscription`: Cancel the paid plan. Cancel every paid LiveWebinar subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run livewebinar\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with LiveWebinar in Claude or ChatGPT?

Review the webinars and sessions of an account. Count and review the registrants of a webinar. See who joined a session of a webinar. Review the polls of a webinar. Create a scheduled webinar from a request. See [what you can do](https://usefulapi.io/livewebinar/#uses) for the details.

### Is this an official LiveWebinar product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by LiveWebinar. The server calls the LiveWebinar API with your own LiveWebinar access, so it sees only the data that your account can see.

### How do I connect LiveWebinar to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **LiveWebinar by UsefulAPI** and the URL `https://livewebinar.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **LiveWebinar** login page: sign in and approve the access. Then turn on **LiveWebinar by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http livewebinar https://livewebinar.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/livewebinar/#connect).

### How do I connect LiveWebinar to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **LiveWebinar by UsefulAPI** and the URL `https://livewebinar.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **LiveWebinar** login page: sign in and approve the access. Then install **LiveWebinar by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted LiveWebinar MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A LiveWebinar account. You sign in to LiveWebinar and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your LiveWebinar account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my LiveWebinar credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the LiveWebinar API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in LiveWebinar at any time.

### Can the AI change my LiveWebinar data?

Yes, if you approve it. 2 of the 12 LiveWebinar tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`livewebinar_usage_status` is free). They do not change the limits of the LiveWebinar API, which still apply. Each subscription covers this LiveWebinar server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `livewebinar_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `livewebinar_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `livewebinar_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a LiveWebinar tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `livewebinar_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [LiveWebinar MCP server page](https://usefulapi.io/livewebinar/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
