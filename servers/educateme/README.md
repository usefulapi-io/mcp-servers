# EducateMe MCP server

> Read courses, learners, scores and feedback; invite learners and schedule webinars in EducateMe. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by EducateMe).

- Server URL: https://educateme.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/educateme/

## Connect EducateMe to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name EducateMe by UsefulAPI, URL https://educateme.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EducateMe%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feducateme.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http educateme https://educateme.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install educateme@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'EducateMe by UsefulAPI' https://educateme.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add educateme --url https://educateme.usefulapi.io/mcp`, then `codex mcp login educateme`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name EducateMe by UsefulAPI, URL https://educateme.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name EducateMe by UsefulAPI, URL https://educateme.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://educateme.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EducateMe workspace API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in EducateMe → **General settings → API access**. Your key is used only to call the EducateMe API on your behalf and to derive a private account id; it is never shown to anyone. Some tools (scores, activity log) need a key with workspace-admin scope.

## Example requests

- Which learners in the Project Management course have not finished their assignments?
- Show the score matrix for course X and list learners below 70%.
- Invite jane@example.com to the Leadership course and tag her as Mentor.
- What scheduled webinars does the Sales Onboarding course have this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this EducateMe server only.

## Tools (28)

### Read only (12)

- `educateme_list_courses`: List courses. List the courses in the workspace with their finished and suspended state and course URLs. Optionally filter by learner email. Start here to find a course id.
- `educateme_list_course_activities`: List course activities. List the activities (lessons, webinars, quizzes, assignments, certificates) of one course, in course order, with type, draft state, module and link.
- `educateme_list_course_schedules`: List course schedules. List scheduled content openings and live meetings (webinars) of one course for a date range, with join links and the activity each belongs to.
- `educateme_get_course_scores`: Get course score matrix. Get the score matrix of one course: every scored activity as a column and each learner as a row with per-activity results and completion. Needs a key with workspace-admin scope. The full matrix comes back without pagination, so filter when the course is large.
- `educateme_list_course_transcripts`: List video transcripts. List the AI transcripts and summaries of the videos of one course, with timed transcript lines. Optionally only one activity's video.
- `educateme_list_users`: List users. List users of the workspace (learners, admins, mentors) with roles, suspension state, enrolled courses and instructed courses. Paginated: 10 per page by default.
- `educateme_list_tags`: List tags. List the tags of the workspace, optionally by category (ROLE, DEPARTMENT, TEAM, LOCATION, OTHER, FUNCTION, UNIT, PROBATION).
- `educateme_list_learner_assignments`: List learner assignments. List the homework assignments of one course: to-do items and items with a status (REDO, IN\_PROGRESS, NEEDS\_TO\_BE\_APPROVED, DONE), with deadlines and the learner.
- `educateme_list_learner_submissions`: List learner submissions. List assignment submissions of one course: learner answer, grade, messages with instructors, attached files and status. Filter by status, learner, or activity.
- `educateme_export_feedback_notes`: Export feedback notes. Export written feedback notes for courses in a period, with value, activity or event title, and author (null when anonymous).
- `educateme_export_feedback_reactions`: Export feedback reactions. Count the feedback reactions (5 emoji scores, reaction\_0 to reaction\_4) for courses in a period.
- `educateme_get_activity_log`: Get workspace activity log. Get recent workspace events: enrollments, completions, invitations, assignment status changes, scheduled and attended events. Each event has a ready-to-show text line. Needs a key with workspace-admin scope. Paginated: 50 per page by default.

### Changes data (12)

- `educateme_create_tag`: Create a tag. Create a tag in the workspace.
- `educateme_update_user`: Update a user. Change one user: new email, tags to add or remove by name, and custom profile fields. Only the fields you pass change.
- `educateme_invite_learner_to_course`: Invite a learner to a course. Invite a learner by email to one course. Set without\_confirmation to skip the email confirmation step.
- `educateme_invite_learner_to_courses`: Invite a learner to many courses. Invite one learner to several courses at once, with optional tags and custom profile fields.
- `educateme_set_learner_suspended`: Suspend or unsuspend a learner. Set a learner's suspension state for the whole workspace. Suspended learners cannot sign in.
- `educateme_remove_learner_from_course`: Remove a learner from a course. Unassign a learner from one course. The learner keeps the account and other courses.
- `educateme_create_course`: Create a course. Create a cohort-based or self-paced course, optionally copying the structure of another course and adding instructors by email.
- `educateme_create_activity`: Create an activity. Create an activity in a course module: content, webinar, quiz, assignment, peer review, form or certificate. Set is\_draft to true to keep it hidden from learners.
- `educateme_update_activity`: Update an activity. Change an activity's title, HTML content or draft state.
- `educateme_schedule_course_events`: Schedule course events. Schedule webinar events for activities of a course, with start and end times in UTC. Zoom events need a Zoom account email, or set a custom webinar room link.
- `educateme_update_course_events`: Update scheduled course events. Move or change already scheduled events of a course: new start or end date, or new Zoom alternative hosts. Only the fields you pass change.
- `educateme_submit_assignment`: Submit an assignment for a learner. Create an assignment activity in a course module on behalf of a learner, with title, content and type ASSIGNMENT.

### Your UsefulAPI plan (4)

- `educateme_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `educateme_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the EducateMe tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `educateme_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for EducateMe (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `educateme_cancel_subscription`: Cancel the paid plan. Cancel every paid EducateMe subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run educateme\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with EducateMe in Claude or ChatGPT?

Find learners behind on assignments. Review scores for a course. Check scheduled webinars. Read the workspace activity log. Invite learners to courses. Schedule a webinar for a course. See [what you can do](https://usefulapi.io/educateme/#uses) for the details.

### Is this an official EducateMe product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by EducateMe. The server calls the EducateMe API with your own EducateMe access, so it sees only the data that your account can see.

### How do I connect EducateMe to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **EducateMe by UsefulAPI** and the URL `https://educateme.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **EducateMe workspace API key**. Then turn on **EducateMe by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http educateme https://educateme.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/educateme/#connect).

### How do I connect EducateMe to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **EducateMe by UsefulAPI** and the URL `https://educateme.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **EducateMe workspace API key**. Then install **EducateMe by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted EducateMe MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **EducateMe workspace API key**. See [Before you connect](https://usefulapi.io/educateme/#setup) for where to find it.

### Do I put my EducateMe key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EducateMe workspace API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my EducateMe credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the EducateMe API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in EducateMe.

### Can the AI change my EducateMe data?

Yes, if you approve it. 12 of the 24 EducateMe tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`educateme_usage_status` is free). They do not change the limits of the EducateMe API, which still apply. Each subscription covers this EducateMe server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `educateme_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `educateme_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `educateme_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a EducateMe tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `educateme_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [EducateMe MCP server page](https://usefulapi.io/educateme/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
