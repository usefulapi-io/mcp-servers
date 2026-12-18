# Thought Industries MCP server

> Read learners, courses, scores and clients; manage users and enroll them in Thought Industries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Thought Industries).

- Server URL: https://thought-industries.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/thought-industries/

## Connect Thought Industries to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Thought Industries by UsefulAPI, URL https://thought-industries.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Thought%20Industries%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fthought-industries.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http thought-industries https://thought-industries.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install thought-industries@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Thought Industries by UsefulAPI' https://thought-industries.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add thought-industries --url https://thought-industries.usefulapi.io/mcp`, then `codex mcp login thought-industries`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Thought Industries by UsefulAPI, URL https://thought-industries.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Thought Industries by UsefulAPI, URL https://thought-industries.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://thought-industries.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Academy subdomain** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before **.thoughtindustries.com** in your academy address. Create the key in your academy under **Settings → Security** (admin account). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which learners finished a course this week?
- Show me the assessment attempts for one learner and their scores.
- Enroll these three users in the onboarding course.
- List the course groups in the catalog and their courses.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Thought Industries server only.

## Tools (28)

### Read only (19)

- `thoughtindustries_ping`: Check the connection. Verify the API key and academy subdomain. Returns { valid: true } when the key works.
- `thoughtindustries_get_job`: Get an async job. Poll an asynchronous job (for example a bulk user import or course creation). Status is pending, processing, complete, or failed.
- `thoughtindustries_list_users`: List users. List users of one role (learners by default), cursor-paginated. There is no email or client filter on this list: use thoughtindustries\_get\_user for one user.
- `thoughtindustries_get_user`: Get a user. Get one user's full profile and enrollment details. The id can be the user UUID, email address, or externalCustomerId.
- `thoughtindustries_list_content`: List content. Browse or search published content. Without types, only courses and learning paths are returned. To find content by SKU, pass query as sku:"\<sku\>".
- `thoughtindustries_list_course_groups`: List course groups. List course groups, the catalog containers that hold courses and sessions. Returns id, title, sku, kind, and status.
- `thoughtindustries_get_course_group`: Get a course group. Get one course group by UUID, with its courses and sessions.
- `thoughtindustries_list_course_group_courses`: List courses in a course group. List the courses and sessions that belong to one course group.
- `thoughtindustries_get_course_structure`: Get a course structure. Get the full outline of one course: sections, lessons, and topics.
- `thoughtindustries_list_meetings`: List meetings. List scheduled meetings, such as webinar and in-person event sessions.
- `thoughtindustries_list_course_actions`: List course action events. List course events: enrollments, status changes (starts and completions), certificate grants, and access revocations. This is the main feed for activity over time.
- `thoughtindustries_list_assessment_attempts`: List assessment attempts. List quiz and assessment attempts, with scores. Filter by user, course, or date range.
- `thoughtindustries_list_assignment_submissions`: List assignment submissions. List learner assignment submissions. Optional search query in the Thought Industries query language.
- `thoughtindustries_list_clients`: List clients. List client organizations (Panorama accounts), with status and seat counts.
- `thoughtindustries_get_client`: Get a client. Get one client organization by UUID.
- `thoughtindustries_list_client_licenses`: List a client's licenses. List the licenses assigned to one client organization.
- `thoughtindustries_list_non_recurring_purchases`: List one-time purchases. List one-time (non-subscription) purchases made on the academy.
- `thoughtindustries_list_coupons`: List coupons. List the coupons defined on the academy.
- `thoughtindustries_list_redemption_codes`: List redemption code groups. List redemption code groups, which grant content access.

### Changes data (5)

- `thoughtindustries_create_user`: Create a user. Create a user account. Email must be unique on the academy. This tool does not set a role; use the academy to change roles.
- `thoughtindustries_update_user`: Update a user's profile. Change profile fields of one user. Pass only the fields to change.
- `thoughtindustries_update_user_status`: Enable or disable a user. Enable or disable a user account. A disabled user cannot sign in. Setting the same status again changes nothing.
- `thoughtindustries_assign_content`: Enroll one user in content. Give ONE user access to courses and/or learning paths. Access is added to what the user has; nothing is removed. Access starts at once and can notify the learner, so confirm the user and the content before calling. For 2-500 users use thoughtindustries\_bulk\_assign\_content. REST: POST /users/bulkContentAssignment with one user.
- `thoughtindustries_bulk_assign_content`: Enroll users in content. Give 2-500 users access to courses and/or learning paths in one request (for one user use thoughtindustries\_assign\_content). Access is added to what each user has; nothing is removed. Access starts at once and can notify learners. The reply counts updated users and lists per-user errors. REST: POST /users/bulkContentAssignment. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).

### Your UsefulAPI plan (4)

- `thoughtindustries_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `thoughtindustries_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Thought Industries tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `thoughtindustries_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Thought Industries (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `thoughtindustries_cancel_subscription`: Cancel the paid plan. Cancel every paid Thought Industries subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run thoughtindustries\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Thought Industries in Claude or ChatGPT?

Check which learners finished a course. Review assessment scores for one learner. Browse the course catalog. Check client licenses and seats. Enroll a group of users in a course. Enable or disable a user account. See [what you can do](https://usefulapi.io/thought-industries/#uses) for the details.

### Is this an official Thought Industries product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Thought Industries. The server calls the Thought Industries API with your own Thought Industries access, so it sees only the data that your account can see.

### How do I connect Thought Industries to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Thought Industries by UsefulAPI** and the URL `https://thought-industries.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Academy subdomain** and **API key**. Then turn on **Thought Industries by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http thought-industries https://thought-industries.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/thought-industries/#connect).

### How do I connect Thought Industries to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Thought Industries by UsefulAPI** and the URL `https://thought-industries.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Academy subdomain** and **API key**. Then install **Thought Industries by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Thought Industries MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Academy subdomain** and **API key**. See [Before you connect](https://usefulapi.io/thought-industries/#setup) for where to find them.

### Do I put my Thought Industries key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Academy subdomain** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Thought Industries credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Thought Industries API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Thought Industries.

### Can the AI change my Thought Industries data?

Yes, if you approve it. 5 of the 24 Thought Industries tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`thoughtindustries_usage_status` is free). They do not change the limits of the Thought Industries API, which still apply. Each subscription covers this Thought Industries server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `thoughtindustries_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `thoughtindustries_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `thoughtindustries_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Thought Industries tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `thoughtindustries_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Thought Industries MCP server page](https://usefulapi.io/thought-industries/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
