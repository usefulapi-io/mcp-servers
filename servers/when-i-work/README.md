# When I Work MCP server

> Check shifts, time clock entries, time-off requests, swaps and availability, and manage shifts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by When I Work).

- Server URL: https://when-i-work.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/when-i-work/

## Connect When I Work to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name When I Work by UsefulAPI, URL https://when-i-work.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=When%20I%20Work%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwhen-i-work.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http when-i-work https://when-i-work.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install when-i-work@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'When I Work by UsefulAPI' https://when-i-work.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add when-i-work --url https://when-i-work.usefulapi.io/mcp`, then `codex mcp login when-i-work`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name When I Work by UsefulAPI, URL https://when-i-work.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name When I Work by UsefulAPI, URL https://when-i-work.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://when-i-work.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Developer key (W-Key)**, **When I Work email** and **When I Work password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

When I Work issues the **developer key** (W-Key). If you do not have one, ask When I Work support for an API developer key. Then use the email and password that you use at app.wheniwork.com.

Your developer key, email and password are stored **encrypted** in this connection's authorization grant and used **only** to log in to When I Work and call the When I Work API on your behalf. They are never shown to anyone; the key and email are also hashed into a private account id for usage metering.

## Example requests

- Who works tomorrow, and which shifts are still open?
- List the pending time-off requests for next week.
- Approve Alex's time-off request for Friday.
- Show the clocked hours for each employee last week.
- Create an open 9 am–5 pm cashier shift on Saturday as an unpublished draft.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this When I Work server only.

## Tools (27)

### Read only (16)

- `wheniwork_get_account`: Get the account. Fetch the When I Work account (workplace) the token acts on — company name, plan and settings; for a parent account also its child accounts. A cheap way to confirm the credentials work.
- `wheniwork_list_users`: List users. List the employees, supervisors, managers and admins in the account, optionally limited to some schedules or searched by name/email. Returns 25 per call by default; page with offset (next\_offset is null on the last page). Role codes: 1 admin, 2 manager, 3 employee, 5 supervisor.
- `wheniwork_get_user`: Get one user. Fetch one user by id — name, email, role, positions, schedules, wage.
- `wheniwork_list_locations`: List schedules (locations). List the schedules in the account. The API calls a schedule a "location"; its id is the location\_id every shift belongs to.
- `wheniwork_list_positions`: List positions. List the positions (job roles such as Cashier or Dishwasher) in the account.
- `wheniwork_list_shifts`: List shifts. List scheduled shifts in a time window — who works when, where and in which position — optionally including open shifts and unpublished drafts. Answers "who is on on Friday?" and "what open shifts are left?". Returns up to 25 shifts by default (limit up to 1000); narrow the window to see more.
- `wheniwork_get_shift`: Get one shift. Fetch one shift by id, including its breaks and publish state.
- `wheniwork_list_eligible_users_for_shift`: List users eligible for an open shift. Find who could take an open shift — either an existing shift (shift\_id) or a hypothetical one (start, end, position\_id and location\_id all required).
- `wheniwork_list_times`: List clocked times (timesheets). List clocked time entries — actual hours worked, clock-in/out times, length and approval state. Use only\_open to see who is clocked in right now. Returns 25 per call by default; page with offset (next\_offset is null on the last page).
- `wheniwork_labor_report`: Labor report: scheduled vs worked hours. Scheduled hours (published shifts minus unpaid breaks) against worked hours (clocked times) for a date range of at most 62 days, computed here in ONE call: per user (default), position or schedule — difference, weekly overtime (hours above overtime\_weekly\_hours in a Monday-Sunday week, per user), late clock-ins (a time linked to a shift that starts more than late\_after\_minutes after it), missed shifts (an assigned shift that has ended with no clocked time of that user over it), open shifts (of the schedules the login is assigned to) and labor cost (worked hours x the time's hourly rate, account currency). Users are sorted by overtime, then by the gap between worked and scheduled; positions and schedules by worked hours. Shifts and times count on the date they start; open times (clocked in now) are counted apart. Reads in 7-day windows of at most 1000 shifts; complete is false when a window was full. When I Work: GET /2/users, /2/positions, /2/locations, /2/shifts, /2/times. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `wheniwork_list_time_off_requests`: List time-off requests. List time-off requests in a date range, with the requesting users. Status: 0 pending, 1 canceled, 2 accepted, 3 expired, 4 denied.
- `wheniwork_get_time_off_request`: Get one time-off request. Fetch one time-off request by id, with its message thread and users.
- `wheniwork_list_time_off_types`: List time-off types. List the time-off types (e.g. Personal, Sick, Holiday) and whether each allows paid time. Their ids are the type\_id for a new request.
- `wheniwork_list_shift_swaps`: List shift swaps and drops. List shift requests: swaps, drops and alerts, with the shifts and users involved. Status: 0 pending, 1 approved, 2 declined, 3 completed, 4 canceled, 5 expired. Type: 1 swap, 2 drop, 3 alert. start and end must be given together.
- `wheniwork_list_availability`: List availability. List availability events — when people said they can or cannot work, including recurring patterns that fall in the window. Defaults to the caller, from now to two weeks out.
- `wheniwork_list_annotations`: List schedule annotations. List schedule annotations — announcements, business-closed days and blackout dates when time off is not allowed. Defaults to today through one year out.

### Changes data (7)

- `wheniwork_create_employee`: Create an employee record. Add one employee to the scheduler with the standard Employee role. Confirm the name and schedule before calling. The employee can be invited from When I Work.
- `wheniwork_create_shift`: Create a shift. Create one shift on a schedule — assigned to a user, or open (user\_id 0). Created as a draft unless published is true. Undo by editing it or unpublishing.
- `wheniwork_update_shift`: Update a shift. Change a shift — reassign it, move it, change position or notes. When I Work requires start\_time, end\_time and location\_id on every update, so fetch the shift first and pass them back. This tool never sends a breaks array; When I Work documents that breaks omitted from an update's breaks list are removed, so re-check the shift's breaks afterwards.
- `wheniwork_publish_shifts`: Publish shifts. Publish draft shifts so employees can see them. Publishing does not itself send notifications. Undo with wheniwork\_unpublish\_shifts.
- `wheniwork_unpublish_shifts`: Unpublish shifts. Return published shifts to draft, hiding them from employees. Undo with wheniwork\_publish\_shifts.
- `wheniwork_create_time_off_request`: Create a time-off request. Create a time-off request for a user (default the calling user). It starts pending; cancel it with wheniwork\_update\_time\_off\_request (status 1). Get type ids from wheniwork\_list\_time\_off\_types.
- `wheniwork_update_time_off_request`: Approve, deny or change a time-off request. Change a time-off request: set its status (0 pending, 1 canceled, 2 accepted/approved, 3 expired, 4 denied) and/or its dates or hours. Reversible — set the status back. start\_time and end\_time must be given together.

### Your UsefulAPI plan (4)

- `wheniwork_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wheniwork_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the When I Work tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wheniwork_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for When I Work (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wheniwork_cancel_subscription`: Cancel the paid plan. Cancel every paid When I Work subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wheniwork\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with When I Work in Claude or ChatGPT?

See who works on a day and which shifts are open. Find who can take an open shift. Check clocked hours and who is clocked in now. Review time-off requests, swaps and drops. Create, move or publish shifts. Request, approve or deny time off. See [what you can do](https://usefulapi.io/when-i-work/#uses) for the details.

### Is this an official When I Work product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by When I Work. The server calls the When I Work API with your own When I Work access, so it sees only the data that your account can see.

### How do I connect When I Work to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **When I Work by UsefulAPI** and the URL `https://when-i-work.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Developer key (W-Key)**, **When I Work email** and **When I Work password**. Then turn on **When I Work by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http when-i-work https://when-i-work.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/when-i-work/#connect).

### How do I connect When I Work to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **When I Work by UsefulAPI** and the URL `https://when-i-work.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Developer key (W-Key)**, **When I Work email** and **When I Work password**. Then install **When I Work by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted When I Work MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Developer key (W-Key)**, **When I Work email** and **When I Work password**. See [Before you connect](https://usefulapi.io/when-i-work/#setup) for where to find them.

### Do I put my When I Work key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Developer key (W-Key)**, **When I Work email** and **When I Work password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my When I Work credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the When I Work API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in When I Work.

### Can the AI change my When I Work data?

Yes, if you approve it. 7 of the 23 When I Work tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wheniwork_usage_status` is free). They do not change the limits of the When I Work API, which still apply. Each subscription covers this When I Work server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wheniwork_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wheniwork_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wheniwork_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a When I Work tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wheniwork_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [When I Work MCP server page](https://usefulapi.io/when-i-work/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
