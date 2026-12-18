# 360Learning MCP server

> Read users, groups, courses and learning paths; add or remove group roles in 360Learning. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by 360Learning).

- Server URL: https://360learning.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/360learning/

## Connect 360Learning to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name 360Learning by UsefulAPI, URL https://360learning.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=360Learning%20by%20UsefulAPI&connectorUrl=https%3A%2F%2F360learning.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http 360learning https://360learning.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install 360learning@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web '360Learning by UsefulAPI' https://360learning.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add 360learning --url https://360learning.usefulapi.io/mcp`, then `codex mcp login 360learning`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name 360Learning by UsefulAPI, URL https://360learning.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name 360Learning by UsefulAPI, URL https://360learning.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://360learning.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company ID (API v2 client ID)**, **API v2 client secret (API key)** and **Platform region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A platform owner or admin creates the credential in 360Learning under **Settings → API v2**. The credential only has the scopes it was given there. Revoke it in 360Learning to end access.

## Example requests

- Which learners are enrolled in our onboarding path, and how far have they got?
- List the courses we published this month and who wrote them.
- Add Maria to the Sales group as a learner.
- Show the custom fields we use for users and their values for one person.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this 360Learning server only.

## Tools (22)

### Read only (16)

- `360learning_list_users`: List users. List users in the platform. Filter by email, username or status. Needs scope users:read.
- `360learning_get_user`: Get a user. Get one user by id, with profile, status and custom fields. Needs scope users:read.
- `360learning_list_groups`: List groups. List all groups (teams) in the platform. Needs scope groups:read.
- `360learning_get_group`: Get a group. Get one group by id. Needs scope groups:read.
- `360learning_list_group_members`: List group members. List the users and roles (admin, coach, learner, ...) in one group. Needs scope groups:read.
- `360learning_list_courses`: List courses. List courses. Filter by status, type, group or author. Needs scope courses:read.
- `360learning_get_course`: Get a course. Get one course by id. Needs scope courses:read.
- `360learning_list_course_stats`: List course statistics. List course attempt statistics. Filter by course or user. Needs scope courseStats:read.
- `360learning_list_paths`: List learning paths. List learning paths. Filter by status. Needs scope paths:read.
- `360learning_get_path`: Get a learning path. Get one learning path by id. Needs scope paths:read.
- `360learning_list_path_sessions`: List path sessions. List the sessions (cohorts) of one learning path. Needs scope paths:read.
- `360learning_list_path_enrollments`: List path enrollments. List who is enrolled in a learning path, and in which session. Needs scope paths:read.
- `360learning_get_path_session_stats`: Get path session progress. Get aggregated learner statuses for one path session. Needs scope pathStats:read.
- `360learning_list_classrooms`: List classrooms. List classrooms (live sessions). Filter by group. Needs scope classrooms:read.
- `360learning_list_custom_fields`: List custom fields. List the custom fields defined for users, courses or paths. Needs scope customFields:read.
- `360learning_list_projects`: List projects. List the projects of the platform. Needs scope projects:read.

### Changes data (2)

- `360learning_add_user_role_to_group`: Add a user role to a group. Give a user a role in a group (for example learner or coach). Adding a role the user already has changes nothing. Needs scope groups:write.
- `360learning_remove_user_role_from_group`: Remove a user role from a group. Remove a role from a user in a group. The user loses the access the role gives. Needs scope groups:write.

### Your UsefulAPI plan (4)

- `360learning_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `360learning_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the 360Learning tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `360learning_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for 360Learning (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `360learning_cancel_subscription`: Cancel the paid plan. Cancel every paid 360Learning subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run 360learning\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with 360Learning in Claude or ChatGPT?

Track learner progress on a learning path. Review published courses and their statistics. Look up the members of a group. Give a user a role in a group. Remove a role from a user in a group. List custom fields and live classrooms. See [what you can do](https://usefulapi.io/360learning/#uses) for the details.

### Is this an official 360Learning product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by 360Learning. The server calls the 360Learning API with your own 360Learning access, so it sees only the data that your account can see.

### How do I connect 360Learning to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **360Learning by UsefulAPI** and the URL `https://360learning.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Company ID (API v2 client ID)**, **API v2 client secret (API key)** and **Platform region**. Then turn on **360Learning by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http 360learning https://360learning.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/360learning/#connect).

### How do I connect 360Learning to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **360Learning by UsefulAPI** and the URL `https://360learning.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Company ID (API v2 client ID)**, **API v2 client secret (API key)** and **Platform region**. Then install **360Learning by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted 360Learning MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Company ID (API v2 client ID)**, **API v2 client secret (API key)** and **Platform region**. See [Before you connect](https://usefulapi.io/360learning/#setup) for where to find them.

### Do I put my 360Learning key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company ID (API v2 client ID)**, **API v2 client secret (API key)** and **Platform region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my 360Learning credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the 360Learning API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in 360Learning.

### Can the AI change my 360Learning data?

Yes, if you approve it. 2 of the 18 360Learning tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`360learning_usage_status` is free). They do not change the limits of the 360Learning API, which still apply. Each subscription covers this 360Learning server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `360learning_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `360learning_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `360learning_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a 360Learning tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `360learning_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [360Learning MCP server page](https://usefulapi.io/360learning/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
