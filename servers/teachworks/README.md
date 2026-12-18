# Teachworks MCP server

> Read Teachworks students, families, tutors, lessons, invoices and payments; book lessons. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Teachworks).

- Server URL: https://teachworks.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teachworks/

## Connect Teachworks to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Teachworks by UsefulAPI, URL https://teachworks.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Teachworks%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteachworks.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teachworks https://teachworks.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teachworks@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Teachworks by UsefulAPI' https://teachworks.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teachworks --url https://teachworks.usefulapi.io/mcp`, then `codex mcp login teachworks`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Teachworks by UsefulAPI, URL https://teachworks.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Teachworks by UsefulAPI, URL https://teachworks.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teachworks.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teachworks API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Teachworks go to **Account → Integrations & Add-ons**, search for **API**, switch it on, open **Settings** and click **Generate API Token**. The API is available on the Growth and Premium plans. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which lessons are scheduled for this week and who teaches them?
- Which invoices are still unpaid, and how much is outstanding in total?
- How many lessons has Jane Smith's family had this month?
- How much did each tutor earn last month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Teachworks server only.

## Tools (28)

### Read only (19)

- `teachworks_list_students`: List students. List or search students (child students of families and independent students) with their school, grade, subjects, status, billing method and default teachers.
- `teachworks_get_student`: Get student. Retrieve one student profile: contact details, school/grade, billing, custom fields, default teachers/services.
- `teachworks_list_customers`: List customers. List or search customers — the billed profiles: families (with child students) and independent students. Returns contact details, status and last invoice date.
- `teachworks_get_customer`: Get customer. Retrieve one customer (family or independent student) with contact details and custom fields.
- `teachworks_list_employees`: List employees. List or search employees — teachers/tutors and administrative staff — with subjects, status and wage settings.
- `teachworks_get_employee`: Get employee. Retrieve one employee (teacher or staff): contact details, subjects, wage type, bio, permissions.
- `teachworks_get_employee_earnings`: Get employee earnings. Total earnings of one employee (lessons, other events, other compensation, total) for an optional lesson status and date range.
- `teachworks_get_lesson_totals`: Get lesson totals. Lesson totals for one student, customer or employee: count (default), duration in minutes, or (employees only) earnings, broken down by status, for an optional status and date range.
- `teachworks_list_lessons`: List lessons. List lessons (the calendar) with teacher, service, location, start/end, duration, status and participants. Filter by teacher, student, location, service, status and date range.
- `teachworks_get_lesson`: Get lesson. Retrieve one lesson with its participants (students, statuses, charges, notes), teacher, wage and cost.
- `teachworks_list_other_events`: List other events. List non-lesson calendar events (meetings, open houses, staff work) with location, times and participants.
- `teachworks_list_availabilities`: List teacher availability. List teachers' weekly availability slots (day of week + start/end time). Use before scheduling a lesson.
- `teachworks_list_invoices`: List invoices. List invoices with customer, number, dates, status (Saved, Approved, Paid, Void) and totals. Filter by customer, status, invoice date or due date range.
- `teachworks_get_invoice`: Get invoice. Retrieve one invoice with its line items (lessons, charges), taxes and totals.
- `teachworks_list_payments`: List payments. List customer payments (amount, method, date, refunds, invoice allocations). Filter by customer and date range.
- `teachworks_get_payment`: Get payment. Retrieve one payment with its refunds and the invoices it is allocated to.
- `teachworks_list_locations`: List locations. List locations and sub-locations (rooms) where lessons take place.
- `teachworks_list_services`: List services. List services (lesson types such as 'Math Tutoring') with their default cost and wage.
- `teachworks_list_subjects`: List subjects. List standard subjects (used on student and teacher profiles).

### Changes data (5)

- `teachworks_create_family`: Create family. WRITE: create a family customer (the billed parent profile that child students belong to). Add children afterwards with teachworks\_create\_child\_student.
- `teachworks_create_child_student`: Create child student. WRITE: create a child student under an existing family (the family is billed for their lessons).
- `teachworks_create_lesson`: Create lesson. WRITE: schedule a single lesson on the calendar for one or more students with a teacher, service and location. Check teachworks\_list\_availabilities and teachworks\_list\_lessons first to avoid conflicts.
- `teachworks_add_student_to_lesson`: Add student to lesson. WRITE: add a student to an existing lesson (the lesson must still be Scheduled).
- `teachworks_create_payment`: Record payment. WRITE: record a payment received from a customer (bookkeeping only — it does not charge a card).

### Your UsefulAPI plan (4)

- `teachworks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teachworks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Teachworks tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teachworks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Teachworks (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teachworks_cancel_subscription`: Cancel the paid plan. Cancel every paid Teachworks subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teachworks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Teachworks in Claude or ChatGPT?

See the lesson calendar and who teaches. Find unpaid invoices and sum what is outstanding. Count lessons and tutor earnings for a period. Look up students, families and payments. Add a family or student and book a lesson. Record a payment received from a customer. See [what you can do](https://usefulapi.io/teachworks/#uses) for the details.

### Is this an official Teachworks product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Teachworks. The server calls the Teachworks API with your own Teachworks access, so it sees only the data that your account can see.

### How do I connect Teachworks to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Teachworks by UsefulAPI** and the URL `https://teachworks.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Teachworks API token**. Then turn on **Teachworks by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teachworks https://teachworks.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teachworks/#connect).

### How do I connect Teachworks to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Teachworks by UsefulAPI** and the URL `https://teachworks.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Teachworks API token**. Then install **Teachworks by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Teachworks MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Teachworks API token**. See [Before you connect](https://usefulapi.io/teachworks/#setup) for where to find it.

### Do I put my Teachworks key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teachworks API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Teachworks credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Teachworks API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Teachworks.

### Can the AI change my Teachworks data?

Yes, if you approve it. 5 of the 24 Teachworks tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teachworks_usage_status` is free). They do not change the limits of the Teachworks API, which still apply. Each subscription covers this Teachworks server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teachworks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teachworks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teachworks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Teachworks tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teachworks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Teachworks MCP server page](https://usefulapi.io/teachworks/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
