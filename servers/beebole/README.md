# Beebole MCP server

> Read people, projects, tasks and time records; log time and correct time records in Beebole. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Beebole).

- Server URL: https://beebole.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/beebole/

## Connect Beebole to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Beebole by UsefulAPI, URL https://beebole.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Beebole%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbeebole.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http beebole https://beebole.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install beebole@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Beebole by UsefulAPI' https://beebole.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add beebole --url https://beebole.usefulapi.io/mcp`, then `codex mcp login beebole`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Beebole by UsefulAPI, URL https://beebole.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Beebole by UsefulAPI, URL https://beebole.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://beebole.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Beebole API key** and **Beebole region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Beebole: click your initials at the bottom of the sidebar, then **Your API key → Create an API key**, and copy it within 30 seconds. Accounts on the older beebole-apps.com platform use the Legacy API and are not supported here.

## Example requests

- How many hours did our team log against the Website project last week?
- Log 90 minutes on the Design task for me today, starting at 09:00 UTC.
- List the active projects and their ids so I can log time against one.
- Change the duration of yesterday's time record for Anna to 6 hours.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Beebole server only.

## Tools (13)

### Read only (6)

- `beebole_current_person`: Current person. Return the person that the API key belongs to: id, name and email. Call it first to learn the person id that the other tools need. GraphQL: currentPerson.
- `beebole_list_people`: List people. List the people in the account with their id, name and archived flag. GraphQL: getPersons.
- `beebole_list_projects`: List projects. List projects with their id and name. Filter by project category id or archived flag. Use the ids in beebole\_log\_time. GraphQL: getProjects.
- `beebole_list_tasks`: List tasks. List tasks with their id, name, start and end times, and status. Filter by planning (task category) id or archived flag. Use the ids in beebole\_log\_time. GraphQL: getTasks.
- `beebole_list_tags`: List tags. List tags (groups of people, projects and tasks) with their id, name and level. GraphQL: getTags.
- `beebole_list_time_records`: List time records. List logged time records (not time off) that start between two dates, inclusive, in UTC. The window can be up to 366 days. Each record has its id, duration in milliseconds, start time, person and projects. GraphQL: getTimeRecords.

### Changes data (3)

- `beebole_log_time`: Log time. Create one time record for a person: start time (ISO 8601), duration in minutes, and optional task, projects, comment and non-billable flag. Creates data in the account. GraphQL: addTimeRecord.
- `beebole_update_time_record_duration`: Change time record duration. Set a new duration, in minutes, on an existing time record. Overwrites the logged duration. GraphQL: editTimeRecordDuration.
- `beebole_update_time_record_comment`: Change time record comment. Replace the comment on an existing time record. GraphQL: editTimeRecordComment.

### Your UsefulAPI plan (4)

- `beebole_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `beebole_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Beebole tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `beebole_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Beebole (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `beebole_cancel_subscription`: Cancel the paid plan. Cancel every paid Beebole subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run beebole\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Beebole in Claude or ChatGPT?

Review hours logged on a project. Find project and task ids. Log a day's work. Correct a time record. Check who is on the team. See [what you can do](https://usefulapi.io/beebole/#uses) for the details.

### Is this an official Beebole product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Beebole. The server calls the Beebole API with your own Beebole access, so it sees only the data that your account can see.

### How do I connect Beebole to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Beebole by UsefulAPI** and the URL `https://beebole.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Beebole API key** and **Beebole region**. Then turn on **Beebole by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http beebole https://beebole.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/beebole/#connect).

### How do I connect Beebole to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Beebole by UsefulAPI** and the URL `https://beebole.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Beebole API key** and **Beebole region**. Then install **Beebole by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Beebole MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Beebole API key** and **Beebole region**. See [Before you connect](https://usefulapi.io/beebole/#setup) for where to find them.

### Do I put my Beebole key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Beebole API key** and **Beebole region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Beebole credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Beebole API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Beebole.

### Can the AI change my Beebole data?

Yes, if you approve it. 3 of the 9 Beebole tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`beebole_usage_status` is free). They do not change the limits of the Beebole API, which still apply. Each subscription covers this Beebole server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `beebole_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `beebole_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `beebole_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Beebole tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `beebole_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Beebole MCP server page](https://usefulapi.io/beebole/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
