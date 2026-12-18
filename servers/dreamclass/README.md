# DreamClass MCP server

> Read students, guardians, classes, attendance, assignments and fees; add notes in DreamClass. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DreamClass).

- Server URL: https://dreamclass.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dreamclass/

## Connect DreamClass to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DreamClass by UsefulAPI, URL https://dreamclass.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DreamClass%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdreamclass.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dreamclass https://dreamclass.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dreamclass@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DreamClass by UsefulAPI' https://dreamclass.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dreamclass --url https://dreamclass.usefulapi.io/mcp`, then `codex mcp login dreamclass`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DreamClass by UsefulAPI, URL https://dreamclass.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DreamClass by UsefulAPI, URL https://dreamclass.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dreamclass.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DreamClass API key**, **School code** and **Tenant code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

API access must first be switched on for your school: ask DreamClass support (support@dreamclass.io). Then an administrator creates the key in DreamClass under **Settings → Integrations**; name it **UsefulAPI**. The school code is on the same page. The tenant code is your subdomain (`myschool` for myschool.dreamclass.io). The full key is shown only once. Your key is stored encrypted and used only to call the DreamClass API on your behalf.

## Example requests

- Which students in 2026/27 have an unpaid invoice?
- Show the attendance of class 4B for this month.
- Who are the guardians of the student Sarah Lee?
- List the assignments due this week for the Maths class courses.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this DreamClass server only.

## Tools (21)

### Read only (16)

- `dreamclass_list_school_periods`: List school periods. List the school periods (school years and terms) with their ids, names and dates. Call this first: most other tools need a schoolPeriodId from this list.
- `dreamclass_list_courses`: List courses. List the courses the school offers, with their ids.
- `dreamclass_list_period_classes`: List classes in a period. List the classes (student groups) of one school period.
- `dreamclass_list_period_class_courses`: List class courses in a period. List the class courses of one school period: each course taught to a class, with its id. Assignments and gradebooks use these class-course ids.
- `dreamclass_list_period_students`: List students in a period. List the students enrolled in one school period, with their enrollment ids and levels. Pass studentId to get one student's enrollment.
- `dreamclass_search_students`: Search students. Find students whose last name or email matches the text. Returns contact details and birthdate for each match.
- `dreamclass_get_student`: Get a student. Get one student's record: contact details, birthdate, address and custom fields.
- `dreamclass_get_student_guardians`: List a student's guardians. List the guardians (parents or carers) linked to a student, with their contact details.
- `dreamclass_list_attendance_statuses`: List attendance statuses. List the attendance status values the school uses (for example present or absent), with their ids.
- `dreamclass_list_daily_attendance`: List daily attendance. List daily attendance records, for classes that use daily attendance. Filter by period, student or date range.
- `dreamclass_list_assignments`: List assignments. List assignments of one class course. Without classCourseId, list all class-course assignments of a school period. classCourseId wins when both are set.
- `dreamclass_get_gradebook`: Get a gradebook. Get the gradebook of one class course: its grade columns, weights and types. Use the grade ids with the grade-value tools.
- `dreamclass_list_professors`: List teachers. List the teachers (professors) of the school, or only those in one school period.
- `dreamclass_list_announcements`: List announcements. List the announcements of the school, or of one school period.
- `dreamclass_list_period_fees`: List fees in a period. List the fee definitions of one school period: description, amount, period, interval and start date.
- `dreamclass_get_invoice`: Get an invoice. Get one invoice: status (1 unpaid, 2 partly paid, 3 fully paid), amounts, dates, payer and fee lines.

### Changes data (1)

- `dreamclass_add_note`: Add a student note. Add a note to a student record. Each visibility flag defaults to false: set every flag you need, because the note is shown only where its flag is true.

### Your UsefulAPI plan (4)

- `dreamclass_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dreamclass_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DreamClass tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dreamclass_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DreamClass (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dreamclass_cancel_subscription`: Cancel the paid plan. Cancel every paid DreamClass subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dreamclass\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DreamClass in Claude or ChatGPT?

Find the school periods, classes and class courses. Find a student and the guardians to contact. Check daily attendance for a school period. Review assignments and the gradebook of a course. Check one invoice and the fees of a period. Add a note to a student record. See [what you can do](https://usefulapi.io/dreamclass/#uses) for the details.

### Is this an official DreamClass product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DreamClass. The server calls the DreamClass API with your own DreamClass access, so it sees only the data that your account can see.

### How do I connect DreamClass to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DreamClass by UsefulAPI** and the URL `https://dreamclass.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DreamClass API key**, **School code** and **Tenant code**. Then turn on **DreamClass by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dreamclass https://dreamclass.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dreamclass/#connect).

### How do I connect DreamClass to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DreamClass by UsefulAPI** and the URL `https://dreamclass.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DreamClass API key**, **School code** and **Tenant code**. Then install **DreamClass by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DreamClass MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DreamClass API key**, **School code** and **Tenant code**. See [Before you connect](https://usefulapi.io/dreamclass/#setup) for where to find them.

### Do I put my DreamClass key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DreamClass API key**, **School code** and **Tenant code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DreamClass credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DreamClass API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DreamClass.

### Can the AI change my DreamClass data?

Yes, if you approve it. 1 of the 17 DreamClass tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dreamclass_usage_status` is free). They do not change the limits of the DreamClass API, which still apply. Each subscription covers this DreamClass server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dreamclass_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dreamclass_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dreamclass_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DreamClass tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dreamclass_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DreamClass MCP server page](https://usefulapi.io/dreamclass/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
