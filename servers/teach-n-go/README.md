# Teach 'n Go MCP server

> Read students, classes, attendance and grades; update students and add notes in Teach 'n Go. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Teach 'n Go).

- Server URL: https://teach-n-go.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teach-n-go/

## Connect Teach 'n Go to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Teach 'n Go by UsefulAPI, URL https://teach-n-go.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Teach%20'n%20Go%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteach-n-go.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teach-n-go https://teach-n-go.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teach-n-go@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Teach '\''n Go by UsefulAPI' https://teach-n-go.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teach-n-go --url https://teach-n-go.usefulapi.io/mcp`, then `codex mcp login teach-n-go`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Teach 'n Go by UsefulAPI, URL https://teach-n-go.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Teach 'n Go by UsefulAPI, URL https://teach-n-go.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teach-n-go.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teach 'n Go school API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A school administrator creates it in Teach 'n Go → **School settings → Edit school → Developers** → Generate API key. The key gives full access to all school data and does not expire, and your plan must include API access. Your key is used only to call the API for you and to derive a private account id; it is never shown to anyone.

## Example requests

- Which students in our school have missed more than three lessons this month?
- Show me the lessons and assigned teachers for the Spanish class.
- List the prospects who registered this week and are not yet enrolled.
- Add a private note to student 141711 that the parent called about a schedule change.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Teach 'n Go server only.

## Tools (18)

### Read only (11)

- `teachngo_list_students`: List students. List the students in the school with their classes, custom fields and contacts. Archived students are never returned. Teach 'n Go API: POST /api/v1/student.
- `teachngo_list_prospects`: List prospects. List prospective students with their status, source and linked student. Teach 'n Go API: GET /api/v1/prospect.
- `teachngo_list_staff`: List teachers and staff. List teachers and staff with their custom fields. A record id needs type, because teachers and staff number their ids separately. Teach 'n Go API: GET /api/v1/staff.
- `teachngo_list_courses`: List courses. List all classes (courses) in the school with their related details. Use the course ids with teachngo\_list\_lessons. Teach 'n Go API: GET /globalApis/course\_list.
- `teachngo_list_lessons`: List lessons of a course. List the lessons of one class, with schedule and assigned teachers. Teach 'n Go API: GET /globalApis/lesson\_list/{course\_id}.
- `teachngo_list_teacher_availability`: List teacher availability. List each active teacher's availability windows and recurring weekly slots. Use modified\_since with the previous meta.server\_time for an incremental pull. Teach 'n Go API: GET /globalApis/teacher\_availability.
- `teachngo_list_attendance`: List attendance records. List row-level student attendance, the same data as the Student Attendance Excel export. Teach 'n Go API: GET /globalApis/students\_attendance\_records.
- `teachngo_list_gradebook_grades`: List gradebook grades. List row-level gradebook grades (one row per graded item, plus overall grades and notes). A date filter drops overall-grade and note rows. Teach 'n Go API: GET /globalApis/gradebook\_grades.
- `teachngo_list_student_behaviours`: List student behaviour records. List the behaviour records of the school's students. Teach 'n Go API: GET /globalApis/student\_behaviours.
- `teachngo_list_payments`: List payments. List payments and their current status. Teach 'n Go API: GET /api/v1/payments.
- `teachngo_list_receipts`: List receipts. List the school's receipts issued between two dates. Teach 'n Go API: POST /api/v1/receipts with a from\_date and to\_date body.

### Changes data (3)

- `teachngo_update_student`: Update a student. Change an existing student's details. Send only the fields to change; the rest stay as they are. An empty string clears date\_of\_birth, identification\_number or email\_address. Teach 'n Go API: POST /api/v1/students/{id}/update.
- `teachngo_enroll_student_in_class`: Enroll a student in a class. Enroll an existing student in a class from a given date, with an optional leaving date. Changes the class roster. Teach 'n Go API: POST /api/enrollclass.
- `teachngo_add_student_note`: Add a student note. Add a note to a student's profile with visibility public or private. Teach 'n Go API: POST /api/v1/note/add.

### Your UsefulAPI plan (4)

- `teachngo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teachngo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Teach 'n Go tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teachngo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Teach 'n Go (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teachngo_cancel_subscription`: Cancel the paid plan. Cancel every paid Teach 'n Go subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teachngo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Teach 'n Go in Claude or ChatGPT?

Find attendance gaps for students. Check the lessons of a class. Review staff and teacher availability. Read grades and behaviour records. Enroll a student in a class. Add a note to a student's profile. See [what you can do](https://usefulapi.io/teach-n-go/#uses) for the details.

### Is this an official Teach 'n Go product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Teach 'n Go. The server calls the Teach 'n Go API with your own Teach 'n Go access, so it sees only the data that your account can see.

### How do I connect Teach 'n Go to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Teach 'n Go by UsefulAPI** and the URL `https://teach-n-go.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Teach 'n Go school API key**. Then turn on **Teach 'n Go by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teach-n-go https://teach-n-go.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teach-n-go/#connect).

### How do I connect Teach 'n Go to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Teach 'n Go by UsefulAPI** and the URL `https://teach-n-go.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Teach 'n Go school API key**. Then install **Teach 'n Go by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Teach 'n Go MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Teach 'n Go school API key**. See [Before you connect](https://usefulapi.io/teach-n-go/#setup) for where to find it.

### Do I put my Teach 'n Go key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teach 'n Go school API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Teach 'n Go credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Teach 'n Go API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Teach 'n Go.

### Can the AI change my Teach 'n Go data?

Yes, if you approve it. 3 of the 14 Teach 'n Go tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teachngo_usage_status` is free). They do not change the limits of the Teach 'n Go API, which still apply. Each subscription covers this Teach 'n Go server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teachngo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teachngo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teachngo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Teach 'n Go tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teachngo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Teach 'n Go MCP server page](https://usefulapi.io/teach-n-go/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
