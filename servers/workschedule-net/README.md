# WorkSchedule.Net MCP server

> Read users, categories and time blocks, and create or update shifts in WorkSchedule.Net. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WorkSchedule.Net).

- Server URL: https://workschedule-net.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/workschedule-net/

## Connect WorkSchedule.Net to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WorkSchedule.Net by UsefulAPI, URL https://workschedule-net.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WorkSchedule.Net%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fworkschedule-net.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http workschedule-net https://workschedule-net.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install workschedule-net@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WorkSchedule.Net by UsefulAPI' https://workschedule-net.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add workschedule-net --url https://workschedule-net.usefulapi.io/mcp`, then `codex mcp login workschedule-net`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WorkSchedule.Net by UsefulAPI, URL https://workschedule-net.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WorkSchedule.Net by UsefulAPI, URL https://workschedule-net.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://workschedule-net.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CompanyID (digits)**, **API user name** and **API user passcode**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your company needs API access. Create one user account for the API with the API role, and use only that account here. The passcode is the API user's password and is sent only to WorkSchedule.Net to start a session.

## Example requests

- Which users work at the Main location this week?
- Create an open shift on the Schedule calendar for 9:00 to 17:00 tomorrow at Main.
- Show the time block 49176 and who is assigned to it.
- List the Areas and Departments set up in our company.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WorkSchedule.Net server only.

## Tools (11)

### Read only (5)

- `workschedulenet_list_users`: List users. List every user account in the company, with names, UserID, ExternalID, role and department. Use it to find the UserID for a shift.
- `workschedulenet_get_user`: Get user. Read one user account by UserID or ExternalID. WorkSchedule.Net API: GET /User/{id}, Lookup-Key header.
- `workschedulenet_list_category_items`: List category items. List every item in one category, such as Locations, Areas or Departments, with CatItemID. Use the IDs in shift CategoryItems.
- `workschedulenet_get_category_item`: Get category item. Read one category item by CatItemID or ExternalID. WorkSchedule.Net API: GET /CategoryItem/{CatName}/{id}, Lookup-Key header.
- `workschedulenet_get_timeblock`: Get time block. Read one shift or time-off block by TimeBlockID or ExternalID, from the Schedule or Attendance calendar.

### Changes data (2)

- `workschedulenet_create_timeblock`: Create time block. Create a shift or time-off block for a user, or an open shift with user\_id "0". This writes to the live schedule.
- `workschedulenet_update_timeblock`: Update time block. Change one shift or time-off block: user, times, notes, colour, external id or category items. Send only the fields to change. This writes to the live schedule.

### Your UsefulAPI plan (4)

- `workschedulenet_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `workschedulenet_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WorkSchedule.Net tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `workschedulenet_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WorkSchedule.Net (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `workschedulenet_cancel_subscription`: Cancel the paid plan. Cancel every paid WorkSchedule.Net subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run workschedulenet\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WorkSchedule.Net in Claude or ChatGPT?

Find the users, locations and departments. Read a shift or time-off block by its ID. Post a new shift or an open shift. Change the time, user or notes of a shift. See [what you can do](https://usefulapi.io/workschedule-net/#uses) for the details.

### Is this an official WorkSchedule.Net product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WorkSchedule.Net. The server calls the WorkSchedule.Net API with your own WorkSchedule.Net access, so it sees only the data that your account can see.

### How do I connect WorkSchedule.Net to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WorkSchedule.Net by UsefulAPI** and the URL `https://workschedule-net.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CompanyID (digits)**, **API user name** and **API user passcode**. Then turn on **WorkSchedule.Net by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http workschedule-net https://workschedule-net.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/workschedule-net/#connect).

### How do I connect WorkSchedule.Net to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WorkSchedule.Net by UsefulAPI** and the URL `https://workschedule-net.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CompanyID (digits)**, **API user name** and **API user passcode**. Then install **WorkSchedule.Net by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WorkSchedule.Net MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CompanyID (digits)**, **API user name** and **API user passcode**. See [Before you connect](https://usefulapi.io/workschedule-net/#setup) for where to find them.

### Do I put my WorkSchedule.Net key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CompanyID (digits)**, **API user name** and **API user passcode**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WorkSchedule.Net credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WorkSchedule.Net API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WorkSchedule.Net.

### Can the AI change my WorkSchedule.Net data?

Yes, if you approve it. 2 of the 7 WorkSchedule.Net tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`workschedulenet_usage_status` is free). They do not change the limits of the WorkSchedule.Net API, which still apply. Each subscription covers this WorkSchedule.Net server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `workschedulenet_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `workschedulenet_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `workschedulenet_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WorkSchedule.Net tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `workschedulenet_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WorkSchedule.Net MCP server page](https://usefulapi.io/workschedule-net/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
