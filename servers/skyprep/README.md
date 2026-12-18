# SkyPrep MCP server

> Read users, courses and progress; enroll users in courses or user groups in SkyPrep. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SkyPrep).

- Server URL: https://skyprep.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/skyprep/

## Connect SkyPrep to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SkyPrep by UsefulAPI, URL https://skyprep.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SkyPrep%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fskyprep.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http skyprep https://skyprep.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install skyprep@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SkyPrep by UsefulAPI' https://skyprep.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add skyprep --url https://skyprep.usefulapi.io/mcp`, then `codex mcp login skyprep`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SkyPrep by UsefulAPI, URL https://skyprep.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SkyPrep by UsefulAPI, URL https://skyprep.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://skyprep.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SkyPrep account key** and **SkyPrep API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The account key is your SkyPrep login domain, for example **acme.skyprepapp.com** or your custom domain. Create an API key under **Settings → System Configuration → Integrations → API Key Manager**. SkyPrep shows the full key only once: copy it when you create it. Your keys are used only to call the SkyPrep API on your behalf. API access depends on your SkyPrep plan.

## Example requests

- Which learners have not finished the new hire orientation course yet?
- Enroll jane.doe@acme.com in the food safety course.
- List the user groups and how many people are in each one.
- Show the course progress of everyone in the Sales Team group who failed a course.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SkyPrep server only.

## Tools (18)

### Read only (10)

- `skyprep_list_users`: List users. List learners, managers and admins in the SkyPrep account, with optional filters. Paged with `page`. API: get\_users.
- `skyprep_get_user`: Get a user. Get one user's profile by user\_id or user\_email. API: get\_user.
- `skyprep_list_courses`: List courses. List the courses in the SkyPrep account, with their codes, categories and course ids. API: get\_courses.
- `skyprep_get_course`: Get a course. Get one course by course\_id, including its items and catalog settings. API: get\_course.
- `skyprep_get_user_courses`: List a user's courses. List the courses one user is enrolled in, by user\_email. API: get\_user\_courses.
- `skyprep_get_user_course_status`: Get a user's course status. Get one user's status in one course: passed, failed, not-started, in-progress or archived. API: get\_user\_course\_status.
- `skyprep_list_user_groups`: List user groups. List the user groups (departments, teams, cohorts) in the SkyPrep account. API: get\_user\_groups.
- `skyprep_get_user_group`: Get a user group. Get one user group by user\_group\_id, with its members. API: get\_user\_group.
- `skyprep_list_learning_paths`: List learning paths. List the learning paths in the SkyPrep account. API: get\_learning\_paths.
- `skyprep_get_course_progresses`: Get course progress. Get course progress records, filtered by course, user and status. Status is passed, failed, not-started, in-progress, not-applicable or archived. API: get\_course\_progresses.

### Changes data (4)

- `skyprep_create_user`: Create a user. Create a learner, content manager or manager. Admin accounts cannot be created here. Writes to the SkyPrep account. API: create\_user.
- `skyprep_update_user`: Update a user. Update a user's name, title, identifier or phone numbers. Only the fields you pass change. Roles, admin and manager flags, and access dates cannot be changed here. Writes to the SkyPrep account. API: update\_user.
- `skyprep_enroll_user_in_course`: Enroll a user in a course. Enroll one user in one course, by user\_id or user\_email, with an optional enrollment expiry date. Writes to the SkyPrep account. API: enroll\_user\_in\_course.
- `skyprep_enroll_user_in_user_group`: Add a user to a user group. Add one user to one user group, with an optional membership expiry date. Writes to the SkyPrep account. API: enroll\_user\_in\_user\_group.

### Your UsefulAPI plan (4)

- `skyprep_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `skyprep_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SkyPrep tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `skyprep_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SkyPrep (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `skyprep_cancel_subscription`: Cancel the paid plan. Cancel every paid SkyPrep subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run skyprep\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SkyPrep in Claude or ChatGPT?

Find learners who have not finished a course. Check one learner's courses. Review user groups and learning paths. Add a learner and enroll them. See [what you can do](https://usefulapi.io/skyprep/#uses) for the details.

### Is this an official SkyPrep product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SkyPrep. The server calls the SkyPrep API with your own SkyPrep access, so it sees only the data that your account can see.

### How do I connect SkyPrep to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SkyPrep by UsefulAPI** and the URL `https://skyprep.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SkyPrep account key** and **SkyPrep API key**. Then turn on **SkyPrep by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http skyprep https://skyprep.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/skyprep/#connect).

### How do I connect SkyPrep to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SkyPrep by UsefulAPI** and the URL `https://skyprep.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SkyPrep account key** and **SkyPrep API key**. Then install **SkyPrep by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SkyPrep MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SkyPrep account key** and **SkyPrep API key**. See [Before you connect](https://usefulapi.io/skyprep/#setup) for where to find them.

### Do I put my SkyPrep key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SkyPrep account key** and **SkyPrep API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SkyPrep credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SkyPrep API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SkyPrep.

### Can the AI change my SkyPrep data?

Yes, if you approve it. 4 of the 14 SkyPrep tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`skyprep_usage_status` is free). They do not change the limits of the SkyPrep API, which still apply. Each subscription covers this SkyPrep server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `skyprep_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `skyprep_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `skyprep_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SkyPrep tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `skyprep_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SkyPrep MCP server page](https://usefulapi.io/skyprep/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
