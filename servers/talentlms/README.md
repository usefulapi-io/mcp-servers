# TalentLMS MCP server

> Read TalentLMS users, courses, groups, branches and progress; create learners and enroll users. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TalentLMS).

- Server URL: https://talentlms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/talentlms/

## Connect TalentLMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TalentLMS by UsefulAPI, URL https://talentlms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TalentLMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftalentlms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http talentlms https://talentlms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install talentlms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TalentLMS by UsefulAPI' https://talentlms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add talentlms --url https://talentlms.usefulapi.io/mcp`, then `codex mcp login talentlms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TalentLMS by UsefulAPI, URL https://talentlms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TalentLMS by UsefulAPI, URL https://talentlms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://talentlms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TalentLMS account** and **TalentLMS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A super admin finds the key in TalentLMS → **Account & Settings → Integrations → API** (enable the API there; paid plans only). Your key is used only to call the TalentLMS API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many users and courses do we have, and how many users were active this month?
- Which users are enrolled in the Safety Training course and how far along are they?
- What courses has Jane Smith completed and which is she still working on?
- What happened on the portal this week, like logins and course completions?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per portal, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per portal, 100,000 tool calls / month
- Max: $95/mo · $950/yr per portal, 1,000,000 tool calls / month

Each paid plan covers this TalentLMS server only.

## Tools (27)

### Read only (20)

- `talentlms_get_portal_statistics`: Get portal statistics. Portal-wide totals (users, courses, categories, groups, branches, monthly active users) and settings (signup method, date format, branch limit). A good first call.
- `talentlms_get_timeline`: Get timeline. Recent portal events (logins, user/course/group/branch changes, course completions, certificates...) with the user and related course/group/branch/unit. Filter by event type (e.g. course\_completion, user\_login\_user, user\_create\_user) and a date range.
- `talentlms_list_users`: List users. List the portal's users (id, login, name, email, user type, status, registration, last login), paginated. Filter by keyword (name/login/email), exact email or login, status, branch, group, last-updated range or a custom field value.
- `talentlms_get_user`: Get a user. Full profile of one user: login, name, email, user type, status, timezone, locale, credits, custom fields, deactivation date.
- `talentlms_list_user_courses`: List a user's courses. The courses a user is enrolled in, with their role (learner/instructor), enrollment and completion dates, completion status and percentage, score and total time.
- `talentlms_list_user_groups`: List a user's groups. The groups a user belongs to (id, name).
- `talentlms_list_user_branches`: List a user's branches. The branches a user belongs to (id, name).
- `talentlms_list_user_certificates`: List a user's certificates. Certificates a user has earned (course, issue and expiration dates, download/public URLs).
- `talentlms_get_course_progress`: Get a user's progress in a course. One user's status in one course: enrolled or not, role, completion status, completion percentage and date, score, total time, last viewed unit and certificate.
- `talentlms_list_courses`: List courses. List the portal's courses (id, name, code, category, status, price, dates, catalog visibility), paginated. Optionally only courses with a given custom course field value.
- `talentlms_get_course`: Get a course. Full details of one course: description, category, status, price, capacity, time limit, start/expiration, settings.
- `talentlms_list_course_users`: List a course's users. Users enrolled in a course with their enrollment date, completion status, completion percentage, completion date and total time: the course's progress report.
- `talentlms_list_categories`: List course categories. The course category tree (id, parent, name, price, children), paginated.
- `talentlms_list_learning_paths`: List learning paths. Learning paths (sequences of courses) with status, category, price, dates and rules, paginated.
- `talentlms_list_groups`: List groups. List the portal's groups (id, name, description, branch, price, key redemptions), paginated.
- `talentlms_get_group`: Get a group. Details of one group: name, description, branch, group key, max key redemptions, price.
- `talentlms_list_group_users`: List a group's users. Members of a group (id, login, name, email, user type, status, last login), paginated.
- `talentlms_list_branches`: List branches. List the portal's branches (sub-portals: id, name, URL, description, active), paginated.
- `talentlms_get_branch`: Get a branch. Details of one branch: URL, title, theme, default locale/timezone/user type/group, signup and verification settings, e-commerce settings.
- `talentlms_list_branch_users`: List a branch's users. Users in a branch (id, login, name, email, user type, status, last login), paginated.

### Changes data (3)

- `talentlms_create_user`: Create a learner. WRITE: create a new LEARNER account in the portal (TalentLMS may email the user, depending on the portal's settings). The user type is always the portal's built-in Learner-Type; this tool cannot create administrators, instructors or any other type (the portal's default type is never used, since it may be an admin type). If the portal has no type named Learner-Type, the tool refuses. Returns the new user's id and type.
- `talentlms_enroll_user_in_course`: Enroll a user in a course. WRITE: enroll an existing user in a course (as a learner). Returns the assigned role.
- `talentlms_add_user_to_group`: Add a user to a group. WRITE: add an existing user to a group, which also enrolls them in the group's courses. Set enroll\_to\_courses to enroll synchronously.

### Your UsefulAPI plan (4)

- `talentlms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `talentlms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TalentLMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `talentlms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TalentLMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `talentlms_cancel_subscription`: Cancel the paid plan. Cancel every paid TalentLMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run talentlms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TalentLMS in Claude or ChatGPT?

Check portal totals and recent activity. See how far learners are in a course. Check what a user has completed and earned. List the members of groups and branches. Create a learner and enroll them in a course. Add a user to a group. See [what you can do](https://usefulapi.io/talentlms/#uses) for the details.

### Is this an official TalentLMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TalentLMS. The server calls the TalentLMS API with your own TalentLMS access, so it sees only the data that your account can see.

### How do I connect TalentLMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TalentLMS by UsefulAPI** and the URL `https://talentlms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TalentLMS account** and **TalentLMS API key**. Then turn on **TalentLMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http talentlms https://talentlms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/talentlms/#connect).

### How do I connect TalentLMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TalentLMS by UsefulAPI** and the URL `https://talentlms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TalentLMS account** and **TalentLMS API key**. Then install **TalentLMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TalentLMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TalentLMS account** and **TalentLMS API key**. See [Before you connect](https://usefulapi.io/talentlms/#setup) for where to find them.

### Do I put my TalentLMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TalentLMS account** and **TalentLMS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TalentLMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TalentLMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TalentLMS.

### Can the AI change my TalentLMS data?

Yes, if you approve it. 3 of the 23 TalentLMS tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`talentlms_usage_status` is free). They do not change the limits of the TalentLMS API, which still apply. Each subscription covers this TalentLMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `talentlms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `talentlms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `talentlms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TalentLMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `talentlms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TalentLMS MCP server page](https://usefulapi.io/talentlms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
