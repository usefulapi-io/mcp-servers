# Namely MCP server

> Read Namely employee profiles, groups, teams, jobs and reports; update profiles, post to the feed. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Namely).

- Server URL: https://namely.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/namely/

## Connect Namely to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Namely by UsefulAPI, URL https://namely.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Namely%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnamely.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http namely https://namely.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install namely@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Namely by UsefulAPI' https://namely.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add namely --url https://namely.usefulapi.io/mcp`, then `codex mcp login namely`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Namely by UsefulAPI, URL https://namely.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Namely by UsefulAPI, URL https://namely.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://namely.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Namely site name** and **Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The site name is the first part of your Namely address: **acme** for acme.namely.com. In Namely open the **API** menu (ask your Namely administrator if you do not see it), tab **Personal Access Tokens**, and create a token. The token acts with the permissions of the profile that created it, so use an account that may see the HR data you want to ask about; it is valid for 2 years. It is used only to call the Namely API on your behalf and is never shown to anyone.

## Example requests

- Who reports to Jane Smith, and what are their job titles?
- List everyone in the Sales department with their start dates.
- Which employees have a work anniversary or birthday coming up?
- Post an announcement welcoming our new hire to the company feed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Namely server only.

## Tools (21)

### Read only (14)

- `namely_get_me`: Get my profile. Get the profile of the user the connected token belongs to (name, email, job title, manager, access role).
- `namely_list_profiles`: List employee profiles. List employee profiles (active, pending and inactive unless filtered) with paging, sorting and filters. Returns {profiles, meta:{count}, linked}. Use format=short for a smaller record (ids, names, email, status, job title); the full record includes every custom field the token may see (compensation, addresses and other sensitive HR data). An empty page means the end. Namely API: GET /profiles (limit 100 requests per minute).
- `namely_get_profile`: Get employee profile. Get one employee's full profile by id: personal and job data, manager, groups, teams and the custom fields the token may see (can include compensation and other sensitive HR data).
- `namely_list_profile_fields`: List profile fields. List the fields of the employee profile as configured at this company (standard and custom), with their labels, sections and the valid format of each value.
- `namely_list_groups`: List groups. List all groups (departments, office locations and other company groups). Every group belongs to one group type.
- `namely_get_group`: Get group. Get one group by id, with the profiles (members) linked to it.
- `namely_list_group_types`: List group types. List the group types (the containers of groups, such as Department or Office).
- `namely_list_teams`: List teams. List all teams with their team categories.
- `namely_get_team`: Get team. Get one team by id, with the profiles (members) linked to it.
- `namely_list_job_titles`: List job titles. List all job titles; each belongs to one job tier.
- `namely_list_job_tiers`: List job tiers. List all job tiers (the levels that group job titles).
- `namely_list_events`: List feed events. List events of the company home feed (announcements, birthdays, work anniversaries, new arrivals), newest first by default, with limit and after (an event id) for paging.
- `namely_list_event_comments`: List event comments. List the comments on a feed event.
- `namely_get_report`: Get report. Run a saved Namely report by id and return its columns and rows (live data; each row is a list in column order). Find the id in the URL of the report in Namely. Reports can contain sensitive HR data such as salary history.

### Changes data (3)

- `namely_update_profile`: Update employee profile. Change standard fields of an employee profile (name, emails, start date, status, manager, job title). WRITES live HR data. Send only the fields to change. Setting user\_status to pending needs a personal\_email.
- `namely_create_announcement`: Post announcement. Post an announcement to the company home feed, visible to every employee. Markdown; to mention a person write \[Full Name\](/people/\<profile\_id\>). With is\_appreciation, mentioned people are appreciated. email\_all=true ALSO EMAILS every active employee at their company address (needs the permission) and cannot be undone: set it only when the user explicitly asks.
- `namely_create_event_comment`: Comment on event. Add a comment to a feed event, posted as the token's user and visible to employees who see the event. Markdown; mention a person with \[Full Name\](/people/\<profile\_id\>).

### Your UsefulAPI plan (4)

- `namely_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `namely_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Namely tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `namely_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Namely (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `namely_cancel_subscription`: Cancel the paid plan. Cancel every paid Namely subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run namely\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Namely in Claude or ChatGPT?

Find who reports to a manager. List everyone in a department or office. See birthdays and work anniversaries in the feed. Run a saved report. Post an announcement or comment on the feed. Update an employee profile. See [what you can do](https://usefulapi.io/namely/#uses) for the details.

### Is this an official Namely product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Namely. The server calls the Namely API with your own Namely access, so it sees only the data that your account can see.

### How do I connect Namely to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Namely by UsefulAPI** and the URL `https://namely.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Namely site name** and **Personal Access Token**. Then turn on **Namely by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http namely https://namely.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/namely/#connect).

### How do I connect Namely to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Namely by UsefulAPI** and the URL `https://namely.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Namely site name** and **Personal Access Token**. Then install **Namely by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Namely MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Namely site name** and **Personal Access Token**. See [Before you connect](https://usefulapi.io/namely/#setup) for where to find them.

### Do I put my Namely key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Namely site name** and **Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Namely credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Namely API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Namely.

### Can the AI change my Namely data?

Yes, if you approve it. 3 of the 17 Namely tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`namely_usage_status` is free). They do not change the limits of the Namely API, which still apply. Each subscription covers this Namely server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `namely_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `namely_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `namely_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Namely tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `namely_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Namely MCP server page](https://usefulapi.io/namely/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
