# Rotageek MCP server

> Read staff, locations, shifts, gaps and leave; create leave requests in Rotageek. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rotageek).

- Server URL: https://rotageek.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rotageek/

## Connect Rotageek to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rotageek by UsefulAPI, URL https://rotageek.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rotageek%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frotageek.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rotageek https://rotageek.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rotageek@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rotageek by UsefulAPI' https://rotageek.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rotageek --url https://rotageek.usefulapi.io/mcp`, then `codex mcp login rotageek`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rotageek by UsefulAPI, URL https://rotageek.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rotageek by UsefulAPI, URL https://rotageek.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rotageek.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rotageek API username** and **Rotageek API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your Rotageek admin creates the API user, or asks Rotageek Customer Success to set one up. Use that user's username and password. The password is used only to request an access token from Rotageek.

## Example requests

- Who is scheduled at our Leeds site next Monday, and who is on leave?
- Show the open gaps in the rota for the next two weeks.
- Which staff have a leave request waiting for approval this month?
- Book annual leave for Sam Lee from 14 to 18 December.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rotageek server only.

## Tools (19)

### Read only (14)

- `rotageek_list_users`: List users. List the users (staff) in the organisation, optionally filtered by user ids or a location. Use it first to find the user ids the other tools need.
- `rotageek_get_user`: Get a user. Get one user by id: name, contact details, primary location and status.
- `rotageek_list_locations`: List locations. List the locations (sites) of the organisation.
- `rotageek_get_location`: Get a location. Get one location by id, with its settings.
- `rotageek_list_location_users`: List users at a location. List the users assigned to one location.
- `rotageek_list_user_shifts`: List a user's schedule. List the scheduled shifts and leave records of one user between two date-times, with start, end, location and break minutes.
- `rotageek_list_location_schedule`: List a location's schedule. List the scheduled shifts and leave records of one location between two date-times, for every user there.
- `rotageek_list_gaps`: List open gaps. List the open gaps (unfilled shifts) for one or more locations between two date-times.
- `rotageek_list_leave_requests`: List leave requests. List the leave requests of the organisation, optionally in a leave year or date range.
- `rotageek_list_leave_types`: List leave types. List the leave types (for example holiday or sickness) and their ids.
- `rotageek_get_timesheet`: Get a week's timesheet. Get the timesheet records of one location for the week that starts on weekStartDate: hours scheduled and worked per user.
- `rotageek_list_positions`: List positions. List the job positions (roles) of the organisation with their ids.
- `rotageek_list_skills`: List skills. List the skills of the organisation with their ids.
- `rotageek_list_payroll_codes`: List payroll codes. List the payroll codes that shifts and leave map to.

### Changes data (1)

- `rotageek_create_leave_request`: Create a leave request. Create a leave request for one user with a leave type id and a start and end date-time. It is saved in Rotageek and can change the rota and holiday balance.

### Your UsefulAPI plan (4)

- `rotageek_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rotageek_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rotageek tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rotageek_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rotageek (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rotageek_cancel_subscription`: Cancel the paid plan. Cancel every paid Rotageek subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rotageek\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rotageek in Claude or ChatGPT?

See who is on shift at a site. Find open gaps in the rota. Review leave requests for a period. Book leave for a team member. Read a week's hours at a site. See [what you can do](https://usefulapi.io/rotageek/#uses) for the details.

### Is this an official Rotageek product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rotageek. The server calls the Rotageek API with your own Rotageek access, so it sees only the data that your account can see.

### How do I connect Rotageek to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rotageek by UsefulAPI** and the URL `https://rotageek.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rotageek API username** and **Rotageek API user password**. Then turn on **Rotageek by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rotageek https://rotageek.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rotageek/#connect).

### How do I connect Rotageek to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rotageek by UsefulAPI** and the URL `https://rotageek.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rotageek API username** and **Rotageek API user password**. Then install **Rotageek by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rotageek MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rotageek API username** and **Rotageek API user password**. See [Before you connect](https://usefulapi.io/rotageek/#setup) for where to find them.

### Do I put my Rotageek key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rotageek API username** and **Rotageek API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rotageek credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rotageek API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rotageek.

### Can the AI change my Rotageek data?

Yes, if you approve it. 1 of the 15 Rotageek tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rotageek_usage_status` is free). They do not change the limits of the Rotageek API, which still apply. Each subscription covers this Rotageek server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rotageek_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rotageek_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rotageek_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rotageek tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rotageek_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rotageek MCP server page](https://usefulapi.io/rotageek/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
