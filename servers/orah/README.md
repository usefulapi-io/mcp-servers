# Orah MCP server

> Read students, rolls and attendance; create and update students, contacts and houses in Orah. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Orah).

- Server URL: https://orah.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/orah/

## Connect Orah to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Orah by UsefulAPI, URL https://orah.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Orah%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Forah.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http orah https://orah.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install orah@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Orah by UsefulAPI' https://orah.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add orah --url https://orah.usefulapi.io/mcp`, then `codex mcp login orah`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Orah by UsefulAPI, URL https://orah.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Orah by UsefulAPI, URL https://orah.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://orah.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Region (where your school's Orah is hosted)** and **Orah Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your school administrator creates the key in Orah **Admin Console → Settings → Open API**. If you cannot see that page, ask Orah to enable Open API for your school. Leave the key's **IP whitelist empty**. Your key is used only to call the Orah API for your school; it is never shown to anyone.

## Example requests

- Which students are in Year 11 boarding houses?
- Show me the roll marks for yesterday's first lesson.
- Who is currently on grounds and where are they?
- List this week's pastoral entries for student 1234.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Orah server only.

## Tools (29)

### Read only (19)

- `orah_list_students`: List students. List students with optional filters (house, group, year level, student type, deactivated). Without filters it returns all active students; set page\_size to page the list.
- `orah_get_student`: Get student. Get one student with contact-relevant fields, house and dietary or medical notes. Give the Orah id or the SIS id.
- `orah_list_houses`: List houses. List all houses (student groupings) at the school. Use the ids in the student filters.
- `orah_list_student_contacts`: List student contacts. List the contacts (parents, guardians) of one student. Give the student's Orah id or SIS id.
- `orah_list_groups`: List groups. List groups: academic classes, advisories, athletics, activities and more. Filter by type, e.g. 'Academics', to find classes.
- `orah_list_reason_codes`: List reason codes. List the school's attendance reason codes (for example 'Tardy Unexcused'). Use them to read reasons on attendance and roll records.
- `orah_list_locations`: List locations. List the school's location tree (zones, buildings, rooms, floors, outdoor facilities) with each location's state (on grounds, off grounds, home).
- `orah_list_current_locations`: List current student locations. List the current location record of each student (one per student; a new student may have none). Limit to some students with ids or SIS ids.
- `orah_list_location_records`: List location record history. List check-in and in-transit location records in time order, for all students or one student, within an optional time range. Paged.
- `orah_list_pastoral`: List pastoral records. List pastoral entries (discipline, merit, health and other student events written by staff), in date order, for all students or one student. Sensitive entries show only to staff with extra rights. Paged.
- `orah_list_roll_types`: List roll types. List roll types (Daily, Emergency, Attendance) with whether each is manual or automatic and active.
- `orah_list_rolls`: List rolls. List rolls (completed by default) in a time range, without per-student marks. Use orah\_get\_roll for one roll's marks. Paged.
- `orah_get_roll`: Get roll. Get one roll with its codes and every student's mark, reason and note.
- `orah_list_daily_attendance`: List daily attendance. List the daily attendance status per student for a date window (the same status the Orah dashboards show). The window is required: start\_date is inclusive, end\_date is exclusive and optional (omit it for one day). Maximum 12 months.
- `orah_list_scheduled_classes`: List scheduled classes. List the scheduled class attendance items for one UTC date, optionally for one staff member, group or student.
- `orah_list_staff`: List staff. List staff members. Set deactivated to true to list suspended staff.
- `orah_get_staff`: Get staff member. Get one staff member by Orah id or SIS id.
- `orah_list_leave_types`: List leave types. List the active leave types (for example absence categories) and their short codes.
- `orah_get_leave`: Get leave. Get one leave record (a student's planned or past absence) with its time, status, type, location and note.

### Changes data (6)

- `orah_create_student`: Create student. Create a student record. first\_name and last\_name are required. Creates a real student in the school's Orah.
- `orah_update_student`: Update student. Update a student's fields (names, year level, house, dietary or medical notes, contact details). Find the student by student\_id or current\_sis\_id; sis\_id sets a new SIS id. To hide a student from active lists, set deactivated to true. This server does not offer Orah's student delete route.
- `orah_create_contact`: Create contact. Create a contact (parent or guardian) for one student. Give the student's Orah id or SIS id.
- `orah_update_contact`: Update contact. Update a contact's details. Give the contact's Orah id, or its SIS id together with the student's id or SIS id.
- `orah_create_house`: Create house. Create a house (a student grouping).
- `orah_update_house`: Update house. Rename a house or change its SIS id. Give the house's Orah id or SIS id.

### Your UsefulAPI plan (4)

- `orah_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `orah_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Orah tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `orah_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Orah (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `orah_cancel_subscription`: Cancel the paid plan. Cancel every paid Orah subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run orah\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Orah in Claude or ChatGPT?

Check who is on grounds and where. Review roll marks for one lesson. Check daily attendance for a date window. Find a student and the contacts to call. Add a student and a guardian contact. See [what you can do](https://usefulapi.io/orah/#uses) for the details.

### Is this an official Orah product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Orah. The server calls the Orah API with your own Orah access, so it sees only the data that your account can see.

### How do I connect Orah to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Orah by UsefulAPI** and the URL `https://orah.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Region (where your school's Orah is hosted)** and **Orah Open API key**. Then turn on **Orah by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http orah https://orah.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/orah/#connect).

### How do I connect Orah to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Orah by UsefulAPI** and the URL `https://orah.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Region (where your school's Orah is hosted)** and **Orah Open API key**. Then install **Orah by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Orah MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Region (where your school's Orah is hosted)** and **Orah Open API key**. See [Before you connect](https://usefulapi.io/orah/#setup) for where to find them.

### Do I put my Orah key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Region (where your school's Orah is hosted)** and **Orah Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Orah credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Orah API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Orah.

### Can the AI change my Orah data?

Yes, if you approve it. 6 of the 25 Orah tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`orah_usage_status` is free). They do not change the limits of the Orah API, which still apply. Each subscription covers this Orah server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `orah_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `orah_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `orah_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Orah tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `orah_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Orah MCP server page](https://usefulapi.io/orah/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
