# Jackrabbit Class MCP server

> Read Jackrabbit Class beta data, create students and add class waitlist entries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Jackrabbit Class).

- Server URL: https://jackrabbit-class.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jackrabbit-class/

## Connect Jackrabbit Class to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Jackrabbit Class by UsefulAPI, URL https://jackrabbit-class.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jackrabbit%20Class%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjackrabbit-class.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jackrabbit-class https://jackrabbit-class.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jackrabbit-class@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Jackrabbit Class by UsefulAPI' https://jackrabbit-class.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jackrabbit-class --url https://jackrabbit-class.usefulapi.io/mcp`, then `codex mcp login jackrabbit-class`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Jackrabbit Class by UsefulAPI, URL https://jackrabbit-class.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Jackrabbit Class by UsefulAPI, URL https://jackrabbit-class.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jackrabbit-class.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jackrabbit Customer API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Enable the Customer API in **Jackrabbit Labs**, then generate a token in **Gear → Settings → General → API Settings** (API Settings permission required). This vendor API is in beta and may change. Leave organization id empty for a normal organization token. Requested family, student and staff records, including children’s birthdates and health notes, pass to your chosen AI client and its LLM provider. Connect only data you are authorized to share. Tools can create families, contacts, students and waitlist entries, and update a class's instructors and categories after approval. Revoke this token in Jackrabbit to stop vendor access. Billing is per API token and optional organization id. Rotating the token starts a new usage and billing identity.

## Example requests

- Which classes have openings this session, and what do they cost?
- Who is on the roster for the Tuesday 4pm beginner class?
- List the students who were absent last week and have a makeup scheduled.
- Put Emma on the waitlist for the Saturday ballet class.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API token and organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API token and organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API token and organization, 1,000,000 tool calls / month

Each paid plan covers this Jackrabbit Class server only.

## Tools (32)

### Read only (23)

- `jackrabbit_get_organization`: Get organization. The Jackrabbit organization this token accesses: name, email, default currency and logo URL.
- `jackrabbit_get_custom_field_labels`: Get custom field labels. The organization's own labels for the five family and five student user-defined fields (userField1-5).
- `jackrabbit_list_options`: List option values. The allowed values (id, value, description) of one dropdown list in this organization: locations, sessions, rooms, class categories and statuses, instructors, enroll types, drop reasons, genders, grade levels, family statuses and sources, contact types, staff positions, departments, membership types, billing cycles and methods, discount rules, transaction types and sizes. Use the ids as filters on the other tools.
- `jackrabbit_list_families`: List families. List family accounts (billing households): name, status, location, primary phone, address, balance, membership, e-payment and discount settings, notes. Filter by status, location, name, phone or last update.
- `jackrabbit_get_family`: Get family. One family account by id, with balance, billing and discount settings and notes.
- `jackrabbit_list_archived_families`: List archived families. List archived (lead-file) families.
- `jackrabbit_list_contacts`: List contacts. List family contacts (parents, guardians, emergency and pickup contacts): name, type, email, phones, address, primary/billing/authorized-for-pickup flags, opt-outs.
- `jackrabbit_get_contact`: Get contact. One contact by id.
- `jackrabbit_list_authorized_contacts`: List contacts authorized to pick up a student. The contacts authorized to pick up one student.
- `jackrabbit_list_students`: List students. List students: family, location, status, birth date, gender, grade, school, registration and quit dates, sizes, and health notes (medications, allergies, special needs, doctor). Filter by family, active status, location, last name or dates.
- `jackrabbit_get_student`: Get student. One student by id with all profile, size and health-note fields.
- `jackrabbit_list_staff`: List staff. List staff and instructors: name, status, contact details, positions, employment type, instructor flag, start/end dates.
- `jackrabbit_get_staff_member`: Get staff member. One staff member by id.
- `jackrabbit_list_classes`: List classes. List classes, including archived classes. Use compact=true for a timetable with class IDs, names, meeting days and times, and instructors (up to 100 classes per page). Full results include room, session, capacity, tuition, waitlist counts and registration settings. For more, pass next\_page and keep the mode and page\_size.
- `jackrabbit_get_class`: Get class. One class by id with its full schedule, capacity, fees and registration settings.
- `jackrabbit_get_class_roster`: Get class roster. Who is in a class today: class name, start time, location, room, instructors and the roster (student id, name, present, makeup).
- `jackrabbit_list_class_listings`: List class listings (openings). The public-facing class schedule with openings, age ranges, tuition, location address and online registration links, filterable by category, instructor, days, session, location, gender, room and status.
- `jackrabbit_list_enrollments`: List enrollments. List enrollments (a student in a class): enroll date and type, enrolled flag, drop date and reason, transfer target. enrolled=true returns only existing enrollments, enrolled=false only dropped ones (omit it for no status filter); future=true lists enrollments that start later. GET /v1/Enrollments (or /v1/Enrollments/future).
- `jackrabbit_get_enrollment`: Get enrollment. One enrollment by id (set future=true for a future-dated enrollment).
- `jackrabbit_list_attendance`: List attendance. List attendance records (only dates where someone marked attendance): student, class, date, attended, note and makeup details. Filter by student, class, date range, attended and makeup status.
- `jackrabbit_list_waitlist_entries`: List waitlist entries. List class waitlist entries: class, student, entry date, position and notes. Filter by class, student or entry date.
- `jackrabbit_class_report`: Class attendance and enrollment report. One report per class for a date range (at most one year), computed here in ONE call from every class, attendance record and enrollment: enrolled now, maximum size, fill %, waitlist, marked attendance (attended, absent, attendance %, students marked, makeups scheduled and attended), new enrollments and drops in the range, plus totals with the drop reasons. Attendance counts only the days someone marked. Sorted by lowest attendance first (default), lowest fill, most drops, most absences, or name. Reads at most 30 pages of 100 records per list; complete is false when there were more. GET /v1/Classes, /v1/Attendance and /v1/Enrollments (paged). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `jackrabbit_get_franchise_revenue_summary`: Get franchise revenue summary. Corporate tokens only: total revenue per franchise organization for a date range.

### Changes data (5)

- `jackrabbit_update_class`: Update class instructors and categories. WRITE: assign or replace instructor slots 1–4 and Category 1/2/3 on one existing class. Use jackrabbit\_list\_options for the IDs (options.read on V2 tokens). First preview the requested changes, show them to the user, and ask for approval. Apply by repeating the same arguments with confirm=true and expected\_fingerprint from the preview. Requires classes.read and classes.write on V2 tokens.
- `jackrabbit_create_student`: Create student. WRITE: add a new student to an existing family in Jackrabbit (not idempotent: calling twice creates two students). Requires the family id and first name.
- `jackrabbit_create_waitlist_entry`: Add student to a class waitlist. WRITE: put a student on a class waitlist (not idempotent; Jackrabbit answers 409 if the student is already on it). Does not enroll the student.
- `jackrabbit_create_family`: Create family. WRITE: create a new family account in Jackrabbit. Jackrabbit sets the status to Inactive. Requires the family name and location id (see jackrabbit\_list\_options locations). Not idempotent: calling twice creates two families. Ask the user before calling.
- `jackrabbit_create_contact`: Create contact. WRITE: add a parent, guardian or other contact to an existing family (not idempotent: calling twice creates two contacts). It never sets the billing contact, pick-up authorization or Parent Portal access; change those in Jackrabbit. Ask the user before calling.

### Your UsefulAPI plan (4)

- `jackrabbit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jackrabbit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jackrabbit Class tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jackrabbit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jackrabbit Class (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jackrabbit_cancel_subscription`: Cancel the paid plan. Cancel every paid Jackrabbit Class subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jackrabbit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Jackrabbit Class in Claude or ChatGPT?

Find classes with openings. Review a class roster and attendance. Look up a family and its contacts. Inspect a student’s enrollments. Add an existing student to a waitlist. See [what you can do](https://usefulapi.io/jackrabbit-class/#uses) for the details.

### Is this an official Jackrabbit Class product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Jackrabbit Class. The server calls the Jackrabbit Class API with your own Jackrabbit Class access, so it sees only the data that your account can see.

### Does this server handle personal data?

Yes. This server can return children’s and families’ personal information, including birth dates and health notes. Connect only data you are authorized to process with your chosen AI client and its LLM provider. Do not use it with protected health information (PHI); we do not sign HIPAA BAAs. See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Jackrabbit Class to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Jackrabbit Class by UsefulAPI** and the URL `https://jackrabbit-class.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Jackrabbit Customer API token**. Then turn on **Jackrabbit Class by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jackrabbit-class https://jackrabbit-class.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jackrabbit-class/#connect).

### How do I connect Jackrabbit Class to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Jackrabbit Class by UsefulAPI** and the URL `https://jackrabbit-class.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Jackrabbit Customer API token**. Then install **Jackrabbit Class by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Jackrabbit Class MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Jackrabbit Customer API token**. See [Before you connect](https://usefulapi.io/jackrabbit-class/#setup) for where to find it.

### Do I put my Jackrabbit Class key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jackrabbit Customer API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Jackrabbit Class credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Jackrabbit Class API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Jackrabbit Class.

### Can the AI change my Jackrabbit Class data?

Yes, if you approve it. 5 of the 28 Jackrabbit Class tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jackrabbit_usage_status` is free). They do not change the limits of the Jackrabbit Class API, which still apply. Each subscription covers this Jackrabbit Class server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jackrabbit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jackrabbit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jackrabbit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Jackrabbit Class tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jackrabbit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Jackrabbit Class MCP server page](https://usefulapi.io/jackrabbit-class/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
