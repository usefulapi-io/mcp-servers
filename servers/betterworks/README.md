# Betterworks MCP server

> Read goals and users; create or update goals, post check-ins and start reports in Betterworks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Betterworks).

- Server URL: https://betterworks.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/betterworks/

## Connect Betterworks to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Betterworks by UsefulAPI, URL https://betterworks.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Betterworks%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbetterworks.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http betterworks https://betterworks.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install betterworks@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Betterworks by UsefulAPI' https://betterworks.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add betterworks --url https://betterworks.usefulapi.io/mcp`, then `codex mcp login betterworks`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Betterworks by UsefulAPI, URL https://betterworks.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Betterworks by UsefulAPI, URL https://betterworks.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://betterworks.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Betterworks API token** and **Betterworks region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A Betterworks admin creates the token in the Betterworks Admin portal. It carries the permissions of the user it is assigned to. Use **EU** if your Betterworks site is on eu.betterworks.com, otherwise use **US**. Your token is used only to call the Betterworks API on your behalf; it is never shown to anyone.

## Example requests

- Which goals on our team are at risk this quarter?
- Show me the recognitions given to Maria in the last 30 days.
- Create a goal for Sam called Reduce onboarding time, due 2027-03-31.
- Check in on the 'Ship v2' goal: it is 60 percent done.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Betterworks server only.

## Tools (28)

### Read only (20)

- `betterworks_list_goals`: List goals. List goals (objectives) with filters for owner, group, category, visibility, risk and last update. Returns owner, progress and dates.
- `betterworks_search_goals`: Search goals by name. Search goals by name (q, at least 3 characters) and by timing: current, future, not\_due or goal\_type.
- `betterworks_get_goal`: Get a goal. Get one goal with its owner, dates, progress, milestones (children), categories and last check-in.
- `betterworks_list_goal_comments`: List goal comments. List the comments on one goal.
- `betterworks_list_goal_assessments`: List goal assessments. List the assessments recorded for one goal.
- `betterworks_search_goal_categories`: Search goal categories. Find goal category ids by name, for use in betterworks\_list\_goals or betterworks\_create\_goal.
- `betterworks_list_users`: List users. List employees with department, manager, title and active status. Filters: department, employee\_id, manager\_id, locale, deactivated, delta dates.
- `betterworks_get_user`: Get a user. Get one employee profile: name, email, title, manager, department, roles, custom values and attributes.
- `betterworks_search_users`: Search users. Find employees whose full name or email matches q. Optional: manager\_id, deactivated, and can\_view\_goal\_id to mark who can see a goal.
- `betterworks_list_teams`: List teams. List teams, optionally by type and including deactivated teams.
- `betterworks_get_team`: Get a team. Get one team by id.
- `betterworks_list_departments`: List departments. List departments (groups), optionally including deactivated ones.
- `betterworks_list_admin_groups`: List admin groups. List admin groups that control who can manage which users and goals.
- `betterworks_list_roles`: List roles. List the roles that can be assigned to users.
- `betterworks_list_recognitions`: List recognitions. List recognitions (kudos) with filters for a user, a group, a hashtag or a date range.
- `betterworks_list_feedback`: List feedback. List feedback given to users, optionally for one user or one cycle.
- `betterworks_list_feedback_requests`: List feedback requests. List feedback requests sent to or from users, with open or declined state.
- `betterworks_list_hashtags`: List hashtags. List the hashtags used in recognitions and goals.
- `betterworks_list_report_runs`: List report runs. List report runs with their template, report name and creation date.
- `betterworks_get_report_run`: Get a report run. Get one report run: its status and, when finished, its result.

### Changes data (4)

- `betterworks_create_goal`: Create a goal. CREATES a goal owned by one user, with dates, visibility and a progress type. Changes Betterworks data.
- `betterworks_update_goal`: Update a goal. CHANGES an existing goal. Send only the fields to change; the request body holds those fields only.
- `betterworks_post_goal_checkin`: Check in on a goal. POSTS a check-in on a goal or milestone: a new progress value (metric) or a done state (binary). Changes Betterworks data.
- `betterworks_create_report_run`: Start a report run. STARTS a report run for a date range (for example all\_goals, feedback\_adoption or recognition). It runs on the vendor side; read the result with betterworks\_get\_report\_run.

### Your UsefulAPI plan (4)

- `betterworks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `betterworks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Betterworks tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `betterworks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Betterworks (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `betterworks_cancel_subscription`: Cancel the paid plan. Cancel every paid Betterworks subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run betterworks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Betterworks in Claude or ChatGPT?

Find goals at risk this quarter. Read recognitions for one person. Find an employee and their team. Create a goal and post a check-in. Update fields of a goal. Run an organization report. See [what you can do](https://usefulapi.io/betterworks/#uses) for the details.

### Is this an official Betterworks product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Betterworks. The server calls the Betterworks API with your own Betterworks access, so it sees only the data that your account can see.

### How do I connect Betterworks to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Betterworks by UsefulAPI** and the URL `https://betterworks.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Betterworks API token** and **Betterworks region**. Then turn on **Betterworks by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http betterworks https://betterworks.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/betterworks/#connect).

### How do I connect Betterworks to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Betterworks by UsefulAPI** and the URL `https://betterworks.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Betterworks API token** and **Betterworks region**. Then install **Betterworks by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Betterworks MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Betterworks API token** and **Betterworks region**. See [Before you connect](https://usefulapi.io/betterworks/#setup) for where to find them.

### Do I put my Betterworks key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Betterworks API token** and **Betterworks region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Betterworks credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Betterworks API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Betterworks.

### Can the AI change my Betterworks data?

Yes, if you approve it. 4 of the 24 Betterworks tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`betterworks_usage_status` is free). They do not change the limits of the Betterworks API, which still apply. Each subscription covers this Betterworks server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `betterworks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `betterworks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `betterworks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Betterworks tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `betterworks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Betterworks MCP server page](https://usefulapi.io/betterworks/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
