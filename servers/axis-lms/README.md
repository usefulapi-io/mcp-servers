# Axis LMS MCP server

> Read Axis LMS users, courses, learning paths, certifications and reports; manage enrollments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Axis LMS).

- Server URL: https://axis-lms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/axis-lms/

## Connect Axis LMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Axis LMS by UsefulAPI, URL https://axis-lms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Axis%20LMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faxis-lms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http axis-lms https://axis-lms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install axis-lms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Axis LMS by UsefulAPI' https://axis-lms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add axis-lms --url https://axis-lms.usefulapi.io/mcp`, then `codex mcp login axis-lms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Axis LMS by UsefulAPI, URL https://axis-lms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Axis LMS by UsefulAPI, URL https://axis-lms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://axis-lms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LMS web address** and **Axis REST API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The address is the one your learners sign in at, for example **https://training.yourcompany.com** (https only). Create the key in your LMS admin area under **System \> Integrations \> Axis REST API \> Manage API Keys**; the Axis REST API must be enabled for your system. The key can read and change users, enrollments and groups, so create one for this connection and delete it in the same place to disconnect. Your key is used only to call your LMS on your behalf; it is never shown to anyone.

## Example requests

- Which learners have not completed the Safety Basics course, and when did they start?
- List the certifications that expire in the next 60 days.
- Enroll user 142 in the onboarding learning path and add them to the New Hires usergroup.
- How many seats are left in the next session of the Forklift Operator ILT program?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per LMS, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per LMS, 100,000 tool calls / month
- Max: $95/mo · $950/yr per LMS, 1,000,000 tool calls / month

Each paid plan covers this Axis LMS server only.

## Tools (48)

### Read only (32)

- `axislms_list_users`: List users. List the LMS users (id and username only), active, inactive or all. Not paged: a large LMS returns every user. For names, emails or filters use axislms\_search\_users.
- `axislms_get_user`: Get user. One user by id with the fields you ask for: profile (name, email, address, phone, custom1-15, role, manager\_id, dates), usergroups, enrolled courses, ILT classes, certifications, learning paths, badges, organizations and system variables. Contains personal data.
- `axislms_search_users`: Search users. Page through all users, or only those matching a search phrase (for example email~example.com,role=manager), returning the fields you ask for. Contains personal data. GET /users/all/ or /users/filtered/ (page{n}).
- `axislms_count_users`: Count users. Number of users, all or matching a search phrase.
- `axislms_list_courses`: List courses. List the active online courses (id and name), plus the count.
- `axislms_count_courses`: Count courses. Number of active online courses.
- `axislms_get_course`: Get course. One online course: name, catalog id, description, active flag, created/updated dates, keyword tags, passing score, price and whether it is for sale, thumbnail, webhook.
- `axislms_list_course_users`: List users in a course. Users enrolled in a course with their access start and end dates (YYYYMMDD): active, expired or all enrollments.
- `axislms_list_usergroups`: List usergroups. List usergroups (id and name).
- `axislms_get_usergroup`: Get usergroup. One usergroup: name, member counts (active, inactive, total) and owner.
- `axislms_list_usergroup_members`: List usergroup members. Members of a usergroup (id and username): active, inactive or all.
- `axislms_list_learningpaths`: List learning paths. List the active learning paths (id and name).
- `axislms_list_learningpath_users`: List users in a learning path. Active enrolled users of a learning path (or one user), with status, start and completion time, completion method, path version, current branch and step, and progress.
- `axislms_list_certifications`: List certification programs. List certification programs (id and name): active, inactive or all.
- `axislms_get_certification`: Get certification program. One certification program: name, prefix, description, keyword tags, webhook and status.
- `axislms_list_certification_users`: List certified users. Users certified in a certification program (id and username).
- `axislms_list_user_certificates`: List a user's certifications. The certifications a user holds: program, certification number, issue, renew and expire dates (YYYYMMDD).
- `axislms_list_user_ceus`: List a user's CEU credits. Continuing-education credits (CEUs) a user earned: type, name, credits and issue date.
- `axislms_list_ilt_programs`: List ILT programs. List instructor-led training (ILT) programs (id and name).
- `axislms_get_ilt_program`: Get ILT program. One ILT program: name, catalog id, description and keyword tags.
- `axislms_list_ilt_sessions`: List ILT sessions. Sessions of an ILT program with start and end dates and seats (total, reserved, remaining): current ones or all.
- `axislms_list_ilt_meetings`: List ILT meetings. Meetings of one ILT session: date, time, timezone, duration, GMT start and end, facility.
- `axislms_list_ilt_completions`: List ILT completions. Users who completed an ILT program, or one session of it (id and username).
- `axislms_list_user_ilt_sessions`: List a user's ILT sessions. ILT sessions a user is part of: program, session, start and end dates and percent attended.
- `axislms_list_organizations`: List organizations. List organizations with owner id and user count, all or those owned by one manager (owner id 0 = the partition admin).
- `axislms_list_organization_branches`: List organization branches. The branches of an organization (nested branches included).
- `axislms_list_organization_users`: List organization users. Users in an organization (id, username, branch id): active, inactive or all.
- `axislms_course_report`: Course report. Who is doing what in one online course: user, status, progress %, score, start and completion date (YYYYMMDD). Filter by users, status, progress, score and dates. Limited to users currently enrolled who accessed the course or have score data. Paged (100 per page).
- `axislms_certification_report`: Certification report. Certifications issued in one certification program: user, certification number, how it was earned, issue, renewed and expire date (YYYYMMDD). Filter by users, number, method and dates. Paged (100 per page).
- `axislms_learningpath_report`: Learning path report. Learning path enrollments and results for one path: user, status (complete or incomplete), active or archived, start and completion date (YYYYMMDD). Paged (100 per page).
- `axislms_ilt_report`: ILT report. Attendance and results of one ILT program: user, session, start and end date, meetings and meetings attended, status. Filter by users, status, session and dates. Paged (100 per page).
- `axislms_user_report`: User transcript report. A learner's records across the LMS, for one user, for all users, or for users matching a search phrase. kind: courses (status, progress, score, dates), archived (archived and imported course results), certifications, ilt, or learningpaths. Contains personal data; paged (100 per page).

### Changes data (12)

- `axislms_enroll_user_in_course`: Enroll a user in a course. WRITE: enroll a user in an online course (optionally with access start and end dates). The user and the course must be active. If the user is already enrolled, send start or end to change the enrollment dates. Depending on the LMS settings the user may be notified.
- `axislms_unenroll_user_from_course`: Remove a user from a course. WRITE: remove a user from an online course. The user loses access to the course.
- `axislms_enroll_user_in_learningpath`: Enroll a user in a learning path. WRITE: enroll an active user in a learning path. The user must not already be enrolled.
- `axislms_unenroll_user_from_learningpath`: Remove a user from a learning path. WRITE: remove a user from a learning path they are enrolled in.
- `axislms_enroll_user_in_ilt_session`: Enroll a user in an ILT session. WRITE: enroll a user in a session of an ILT program (takes a seat; check seats\_remaining with axislms\_list\_ilt\_sessions first).
- `axislms_unenroll_user_from_ilt_session`: Remove a user from an ILT session. WRITE: remove a user from a session of an ILT program.
- `axislms_mark_ilt_attendance`: Mark ILT attendance. WRITE: mark a user attended or absent for one ILT meeting. The user must already be enrolled in the meeting. Attendance can count toward completion.
- `axislms_create_user`: Create a user. WRITE: create a new LMS user. The username must be 4-40 characters (letters, numbers, @ . \_ -) and not in use. Returns the new user id. The temporary password the LMS generates is never shown here: give the person access through the LMS itself (its password reset, invitation or single sign-on). Depending on the LMS settings the user may be notified.
- `axislms_update_user`: Update a user. WRITE: change profile fields of an existing user (only the fields you send are changed; an empty value is not sent, so a field cannot be cleared here). This edits personal data and can change the user's role or manager.
- `axislms_create_usergroup`: Create a usergroup. WRITE: create a usergroup. The name must be 4-99 characters (letters, numbers, spaces and @ . \_ -). Returns its id.
- `axislms_add_usergroup_member`: Add a user to a usergroup. WRITE: add a user to a usergroup (they must not already be a member). Groups can drive course or path assignments.
- `axislms_remove_usergroup_member`: Remove a user from a usergroup. WRITE: remove a user from a usergroup they are a member of.

### Your UsefulAPI plan (4)

- `axislms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `axislms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Axis LMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `axislms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Axis LMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `axislms_cancel_subscription`: Cancel the paid plan. Cancel every paid Axis LMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run axislms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Axis LMS in Claude or ChatGPT?

See who is doing what in a course. Find certifications that expire soon. Review a learner's courses, certifications and ILT. Enroll users in or remove them from courses and paths. Enroll or remove ILT users and record attendance. Create users and groups, update users, add members. See [what you can do](https://usefulapi.io/axis-lms/#uses) for the details.

### Is this an official Axis LMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Axis LMS. The server calls the Axis LMS API with your own Axis LMS access, so it sees only the data that your account can see.

### How do I connect Axis LMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Axis LMS by UsefulAPI** and the URL `https://axis-lms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **LMS web address** and **Axis REST API key**. Then turn on **Axis LMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http axis-lms https://axis-lms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/axis-lms/#connect).

### How do I connect Axis LMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Axis LMS by UsefulAPI** and the URL `https://axis-lms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **LMS web address** and **Axis REST API key**. Then install **Axis LMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Axis LMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **LMS web address** and **Axis REST API key**. See [Before you connect](https://usefulapi.io/axis-lms/#setup) for where to find them.

### Do I put my Axis LMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LMS web address** and **Axis REST API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Axis LMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Axis LMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Axis LMS.

### Can the AI change my Axis LMS data?

Yes, if you approve it. 12 of the 44 Axis LMS tools can create or change data. The other 32 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`axislms_usage_status` is free). They do not change the limits of the Axis LMS API, which still apply. Each subscription covers this Axis LMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `axislms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `axislms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `axislms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Axis LMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `axislms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Axis LMS MCP server page](https://usefulapi.io/axis-lms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
