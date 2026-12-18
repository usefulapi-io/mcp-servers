# Edusign MCP server

> Read courses, attendance, students, groups and documents; mark attendance in Edusign. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Edusign).

- Server URL: https://edusign.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/edusign/

## Connect Edusign to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Edusign by UsefulAPI, URL https://edusign.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Edusign%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fedusign.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http edusign https://edusign.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install edusign@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Edusign by UsefulAPI' https://edusign.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add edusign --url https://edusign.usefulapi.io/mcp`, then `codex mcp login edusign`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Edusign by UsefulAPI, URL https://edusign.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Edusign by UsefulAPI, URL https://edusign.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://edusign.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Edusign school API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Edusign → **Settings → API & MCP → Generate an API Key**. The account owner, or an administrator or user with API access, can create one. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which courses does group 2B have next week?
- Mark student 4821 absent for this morning's course and add a comment.
- Show me the attendance sheet PDF for group 2B for last month.
- How many hours of presence did this student have between September and now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Edusign server only.

## Tools (28)

### Read only (21)

- `edusign_get_school`: Get school. Get the school that owns the API key: name and settings. Good first call to confirm the connection.
- `edusign_list_courses`: List courses. List courses (classes, sessions) in a date range, optionally for one group or student.
- `edusign_get_course`: Get course. Get one course by id: name, time, room, professors, groups and attendance state.
- `edusign_get_course_by_api_id`: Get course by external id. Get one course by the external id your system stored for it.
- `edusign_get_group_attendance_sheet`: Get group attendance sheet. Get the attendance sheet PDF link for one group over a date range.
- `edusign_list_students`: List students. List students of the school, one page at a time. Large responses are slow; page through them.
- `edusign_get_student`: Get student. Get one student by id: name, contact fields, groups and custom variables.
- `edusign_get_student_by_email`: Get student by email. Get one student by email address.
- `edusign_get_student_hours_of_presence`: Get student hours of presence. Get hours of presence, justified absence and unjustified absence for one student between two dates. Uses POST, but only reads data.
- `edusign_list_groups`: List groups. List groups (classes of students), one page at a time.
- `edusign_get_group`: Get group. Get one group by id, with its students.
- `edusign_get_group_by_name`: Get group by name. Get one group by its exact name.
- `edusign_list_professors`: List professors. List professors (teachers) of the school, one page at a time.
- `edusign_get_professor`: Get professor. Get one professor by id.
- `edusign_list_surveys`: List surveys. List the surveys (questionnaires) of the school.
- `edusign_get_survey`: Get survey. Get one survey by id, with its questions.
- `edusign_list_classrooms`: List classrooms. List the classrooms (rooms) of the school.
- `edusign_list_users`: List users. List the users (staff accounts) of the school and their permissions. Passwords and tokens are removed.
- `edusign_list_documents`: List documents. List the documents of the school. The default state is pending; set state to see completed, refused or expired ones. Page with offset and limit (max 500).
- `edusign_get_document`: Get document. Get one document by id: its status and signers.
- `edusign_list_document_templates`: List document templates. List the document templates of the school.

### Changes data (3)

- `edusign_mark_student_present`: Mark student present. Set one student to present in one course. Changes attendance data. Repeating the call gives the same result.
- `edusign_mark_student_absent`: Mark student absent. Set one student to absent in one course, with an optional comment. Changes attendance data. Repeating the call gives the same result.
- `edusign_set_student_attendance_comment`: Set student attendance comment. Set the comment on one student's attendance in one course. Changes attendance data. Repeating the call gives the same result.

### Your UsefulAPI plan (4)

- `edusign_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `edusign_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Edusign tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `edusign_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Edusign (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `edusign_cancel_subscription`: Cancel the paid plan. Cancel every paid Edusign subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run edusign\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Edusign in Claude or ChatGPT?

List the courses of one group. Get the attendance sheet of a group. Review the presence of one student. Mark a student absent with a comment. Check the status of school documents. See [what you can do](https://usefulapi.io/edusign/#uses) for the details.

### Is this an official Edusign product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Edusign. The server calls the Edusign API with your own Edusign access, so it sees only the data that your account can see.

### How do I connect Edusign to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Edusign by UsefulAPI** and the URL `https://edusign.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Edusign school API key**. Then turn on **Edusign by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http edusign https://edusign.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/edusign/#connect).

### How do I connect Edusign to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Edusign by UsefulAPI** and the URL `https://edusign.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Edusign school API key**. Then install **Edusign by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Edusign MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Edusign school API key**. See [Before you connect](https://usefulapi.io/edusign/#setup) for where to find it.

### Do I put my Edusign key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Edusign school API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Edusign credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Edusign API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Edusign.

### Can the AI change my Edusign data?

Yes, if you approve it. 3 of the 24 Edusign tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`edusign_usage_status` is free). They do not change the limits of the Edusign API, which still apply. Each subscription covers this Edusign server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `edusign_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `edusign_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `edusign_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Edusign tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `edusign_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Edusign MCP server page](https://usefulapi.io/edusign/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
