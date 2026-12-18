# Galaxy Digital MCP server

> Read volunteer needs, sign-ups, logged hours, users and agencies in Galaxy Digital. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Galaxy Digital).

- Server URL: https://galaxy-digital.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/galaxy-digital/

## Connect Galaxy Digital to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Galaxy Digital by UsefulAPI, URL https://galaxy-digital.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Galaxy%20Digital%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgalaxy-digital.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http galaxy-digital https://galaxy-digital.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install galaxy-digital@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Galaxy Digital by UsefulAPI' https://galaxy-digital.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add galaxy-digital --url https://galaxy-digital.usefulapi.io/mcp`, then `codex mcp login galaxy-digital`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Galaxy Digital by UsefulAPI, URL https://galaxy-digital.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Galaxy Digital by UsefulAPI, URL https://galaxy-digital.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://galaxy-digital.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Site API key**, **API user email**, **API user password** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Galaxy Digital issues the site API key for your site (ask your Galaxy Digital contact or support). Use an API user with only the access you want to share. The password is stored encrypted for this connection and is used only to log in to the Galaxy Digital API for you.

## Example requests

- Which volunteer needs are open right now, and how many volunteers does each still need?
- Show the responses to our food bank shift and who signed up.
- How many volunteer hours were logged and approved this month?
- Find the volunteer with this email address and list their qualifications.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Galaxy Digital server only.

## Tools (33)

### Read only (29)

- `galaxydigital_list_events`: List events. List events (agency events with dates, location and RSVP setting).
- `galaxydigital_list_agencies`: List agencies. List the agencies (partner organizations) on the site.
- `galaxydigital_list_needs`: List volunteer needs. List volunteer needs (opportunities) with title, agency, dates and volunteers needed. Filter by agency, title or status.
- `galaxydigital_list_responses`: List responses. List volunteer responses (sign-ups to needs) with user, need, shift and status.
- `galaxydigital_list_hours`: List volunteer hours. List logged volunteer hours with user, need, hours, date and approval status.
- `galaxydigital_list_users`: List users. List site users (volunteers) with filters on status, name and email. Contains personal data: ask for only what the task needs.
- `galaxydigital_list_teams`: List teams. List volunteer teams.
- `galaxydigital_list_qualifications`: List qualifications. List qualifications that volunteers can hold.
- `galaxydigital_list_benchmarks`: List benchmarks. List the site's benchmarks (hour or activity goals).
- `galaxydigital_get_event`: Get an event. Get one event by id with all its fields.
- `galaxydigital_get_agency`: Get an agency. Get one agency by id with all its fields.
- `galaxydigital_get_need`: Get a volunteer need. Get one need by id with all its fields.
- `galaxydigital_get_response`: Get a response. Get one response by id with all its fields.
- `galaxydigital_get_hour`: Get a logged hour record. Get one hour by id with all its fields.
- `galaxydigital_get_user`: Get a user. Get one user by id with all its fields.
- `galaxydigital_get_team`: Get a team. Get one team by id with all its fields.
- `galaxydigital_get_qualification`: Get a qualification. Get one qualification by id with all its fields.
- `galaxydigital_get_benchmark`: Get a benchmark. Get one benchmark by id with all its fields.
- `galaxydigital_list_need_responses`: List responses of a need. List the volunteer responses (sign-ups) of one need.
- `galaxydigital_list_need_questions`: List questions of a need. List the custom questions that volunteers answer for one need.
- `galaxydigital_list_agency_managers`: List managers of an agency. List the managers attached to one agency.
- `galaxydigital_list_user_agencies`: List agencies a user follows. List the agencies that one user has fanned (follows).
- `galaxydigital_list_qualification_users`: List users with a qualification. List the users who hold one qualification.
- `galaxydigital_list_benchmark_users`: List users with a benchmark. List the users who have one benchmark.
- `galaxydigital_list_causes`: List causes. List the causes available on the site.
- `galaxydigital_list_interests`: List interests. List the interests available on the site.
- `galaxydigital_list_impact_areas`: List impact areas. List the impact areas available on the site.
- `galaxydigital_list_clusters`: List clusters. List the clusters available on the site.
- `galaxydigital_list_registration_questions`: List registration questions. List the custom registration questions of the site.

### Your UsefulAPI plan (4)

- `galaxydigital_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `galaxydigital_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Galaxy Digital tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `galaxydigital_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Galaxy Digital (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `galaxydigital_cancel_subscription`: Cancel the paid plan. Cancel every paid Galaxy Digital subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run galaxydigital\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Galaxy Digital in Claude or ChatGPT?

See which volunteer needs are still open. Review who signed up for a shift. Sum up the volunteer hours of a period. Look up a volunteer and find who holds a qualification. List the managers of an agency. See [what you can do](https://usefulapi.io/galaxy-digital/#uses) for the details.

### Is this an official Galaxy Digital product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Galaxy Digital. The server calls the Galaxy Digital API with your own Galaxy Digital access, so it sees only the data that your account can see.

### How do I connect Galaxy Digital to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Galaxy Digital by UsefulAPI** and the URL `https://galaxy-digital.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Site API key**, **API user email**, **API user password** and **Region**. Then turn on **Galaxy Digital by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http galaxy-digital https://galaxy-digital.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/galaxy-digital/#connect).

### How do I connect Galaxy Digital to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Galaxy Digital by UsefulAPI** and the URL `https://galaxy-digital.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Site API key**, **API user email**, **API user password** and **Region**. Then install **Galaxy Digital by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Galaxy Digital MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Site API key**, **API user email**, **API user password** and **Region**. See [Before you connect](https://usefulapi.io/galaxy-digital/#setup) for where to find them.

### Do I put my Galaxy Digital key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Site API key**, **API user email**, **API user password** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Galaxy Digital credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Galaxy Digital API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Galaxy Digital.

### Can the AI change my Galaxy Digital data?

All 29 Galaxy Digital tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`galaxydigital_usage_status` is free). They do not change the limits of the Galaxy Digital API, which still apply. Each subscription covers this Galaxy Digital server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `galaxydigital_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `galaxydigital_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `galaxydigital_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Galaxy Digital tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `galaxydigital_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Galaxy Digital MCP server page](https://usefulapi.io/galaxy-digital/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
