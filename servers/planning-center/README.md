# Planning Center MCP server

> Read people, service plans, teams, songs, calendar events and groups in Planning Center. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Planning Center).

- Server URL: https://planning-center.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/planning-center/

## Connect Planning Center to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Planning Center by UsefulAPI, URL https://planning-center.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Planning%20Center%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplanning-center.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http planning-center https://planning-center.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install planning-center@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Planning Center by UsefulAPI' https://planning-center.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add planning-center --url https://planning-center.usefulapi.io/mcp`, then `codex mcp login planning-center`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Planning Center by UsefulAPI, URL https://planning-center.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Planning Center by UsefulAPI, URL https://planning-center.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://planning-center.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a Personal Access Token at https://api.planningcenteronline.com/personal_access_tokens, then copy its Client ID and Secret. Each token has the access of the person who created it, so use an account that can read the data you need. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which teams are scheduled for next Sunday's service, and who is on each team?
- Show me the plan items for the next service of our main service type.
- Which people are in the Volunteers list, and what is their contact information?
- List the groups I lead and the members of each group.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Planning Center server only.

## Tools (29)

### Read only (25)

- `planningcenter_list_people`: List people. List people in the Planning Center People database. Search by name or email, then page with offset. Read only.
- `planningcenter_get_person`: Get a person. Get one person by id, with optional related records (emails, phone\_numbers, households, field\_data). Read only.
- `planningcenter_get_current_user`: Get the token owner. Get the Person record of the Planning Center user who created the Personal Access Token. Read only.
- `planningcenter_list_lists`: List lists. List People lists (saved groups of people, such as volunteers or new members). Read only.
- `planningcenter_get_list`: Get a list. Get one People list by id, including its name, total people and refresh status. Read only.
- `planningcenter_list_people_in_list`: List people in a list. List the people in one People list. Page with per\_page and offset. Read only.
- `planningcenter_list_service_types`: List service types. List the service types (worship services or event flows) in Planning Center Services. Read only.
- `planningcenter_get_service_type`: Get a service type. Get one service type by id. Read only.
- `planningcenter_list_plans`: List plans. List plans (dated services) of one service type. Filter by future, past or no\_dates. Read only.
- `planningcenter_get_plan`: Get a plan. Get one plan by id: title, dates, series and status. Read only.
- `planningcenter_list_plan_items`: List plan items. List the items (songs, readings, media, headers) in the order of one plan. Read only.
- `planningcenter_list_plan_team_members`: List plan team members. List the people scheduled on one plan, with their team position and status. Read only.
- `planningcenter_list_teams`: List teams. List the teams (for example Vocals or Sound) of one service type. Read only.
- `planningcenter_list_team_people`: List team members. List the people on one team, with their team positions. Read only.
- `planningcenter_list_person_schedules`: List a person's schedules. List the upcoming or past service assignments of one person. Read only.
- `planningcenter_search_songs`: Search songs. Search the song library by title, sorted by title or last scheduled date. Read only.
- `planningcenter_get_song`: Get a song. Get one song by id: title, author, CCLI number and key. Read only.
- `planningcenter_list_events`: List calendar events. List events in Planning Center Calendar. Filter to future events or search by name. Read only.
- `planningcenter_get_event`: Get a calendar event. Get one Calendar event by id: name, description, approval status and owner. Read only.
- `planningcenter_list_groups`: List groups. List groups (small groups, teams and ministries) in Planning Center Groups. Read only.
- `planningcenter_get_group`: Get a group. Get one group by id: name, description, visibility, meeting schedule and enrollment. Read only.
- `planningcenter_list_group_memberships`: List group members. List the members of one group with their role (member, leader or owner). Read only.
- `planningcenter_list_person_groups`: List a person's groups. List the groups one person belongs to. Read only.
- `planningcenter_list_group_events`: List group meetings. List the meetings (events) of one group. Filter canceled or not\_canceled. Read only.
- `planningcenter_list_event_attendances`: List meeting attendance. List the attendance records of one group meeting. Filter attended for people who came. Read only.

### Your UsefulAPI plan (4)

- `planningcenter_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `planningcenter_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Planning Center tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `planningcenter_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Planning Center (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `planningcenter_cancel_subscription`: Cancel the paid plan. Cancel every paid Planning Center subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run planningcenter\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Planning Center in Claude or ChatGPT?

Check who is scheduled for a service. Read the order of a service. Find a song in the library. Read a People list such as volunteers. Review group members and meeting attendance. See [what you can do](https://usefulapi.io/planning-center/#uses) for the details.

### Is this an official Planning Center product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Planning Center. The server calls the Planning Center API with your own Planning Center access, so it sees only the data that your account can see.

### How do I connect Planning Center to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Planning Center by UsefulAPI** and the URL `https://planning-center.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Secret**. Then turn on **Planning Center by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http planning-center https://planning-center.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/planning-center/#connect).

### How do I connect Planning Center to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Planning Center by UsefulAPI** and the URL `https://planning-center.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Secret**. Then install **Planning Center by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Planning Center MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Secret**. See [Before you connect](https://usefulapi.io/planning-center/#setup) for where to find them.

### Do I put my Planning Center key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Planning Center credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Planning Center API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Planning Center.

### Can the AI change my Planning Center data?

All 25 Planning Center tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`planningcenter_usage_status` is free). They do not change the limits of the Planning Center API, which still apply. Each subscription covers this Planning Center server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `planningcenter_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `planningcenter_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `planningcenter_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Planning Center tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `planningcenter_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Planning Center MCP server page](https://usefulapi.io/planning-center/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
