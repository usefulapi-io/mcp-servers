# CharlieHR MCP server

> Read CharlieHR team members, leave, allowances, offices, teams and salaries; add team member notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CharlieHR).

- Server URL: https://charliehr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/charliehr/

## Connect CharlieHR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CharlieHR by UsefulAPI, URL https://charliehr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CharlieHR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcharliehr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http charliehr https://charliehr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install charliehr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CharlieHR by UsefulAPI' https://charliehr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add charliehr --url https://charliehr.usefulapi.io/mcp`, then `codex mcp login charliehr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CharlieHR by UsefulAPI, URL https://charliehr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CharlieHR by UsefulAPI, URL https://charliehr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://charliehr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CharlieHR client id** and **CharlieHR client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Charlie open **Company → Integrations → API keys** (a Super Admin or Admin) and generate a key pair; the secret is shown only once. The keys act for your whole company. Your keys are used only to call the CharlieHR API on your behalf; they are never shown to anyone.

## Example requests

- Who is off on leave next week?
- How much holiday allowance does each team member have left this year?
- Show me the team members in the London office and who their managers are.
- Add the employee number ABC123 as a note on Jane Doe's profile.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this CharlieHR server only.

## Tools (31)

### Read only (26)

- `charliehr_get_company`: Get company. The Charlie company the API keys belong to: id, name, subdomain and logo.
- `charliehr_list_offices`: List offices. List the company's offices: id, name, whether it is the head office, address, timezone, phone and email.
- `charliehr_get_office`: Get office. One office by id.
- `charliehr_list_teams`: List teams. List the company's teams with the ids of their team members.
- `charliehr_get_team`: Get team. One team by id, with the ids of its team members.
- `charliehr_list_team_members`: List team members. List the company's team members (employees): name, work and personal email, phone, address, office, manager, teams, job title, start date, employment status and leaving date. Sensitive fields included: date\_of\_birth, gender, married, personal email, phone and home address. National Insurance numbers, payroll id, starter declaration and student-loan flags are never returned.
- `charliehr_get_team_member`: Get team member. One team member by id with the full profile (contact details, address, office, manager, teams, dates, employment status, job title, notes). Sensitive fields included: date\_of\_birth, gender, married, personal email, phone, home address and notes. National Insurance numbers (also inside notes), payroll id, starter declaration and student-loan flags are never returned.
- `charliehr_get_team_member_working_location`: Get a team member's working location. Where one team member works on a date (custom overrides win over the default assignment). Defaults to today.
- `charliehr_get_team_member_working_weeks`: Get a team member's working weeks. The working-week segments of one team member (which days are full\_day/morning/afternoon, weekly hours, from/to dates), company defaults and custom overrides. Not paginated.
- `charliehr_list_working_locations`: List working locations. List the active working locations (the catalog). With a date, instead returns where each active team member works on that date.
- `charliehr_list_leave_requests`: List leave requests. List leave requests of the whole company (id, team member, approver, status, request type, start/end date, amount and units, duration, details). Optionally only those in a date window.
- `charliehr_get_leave_request`: Get leave request. One leave request by id.
- `charliehr_list_team_member_leave_requests`: List a team member's leave requests. The leave requests of one team member, optionally only those in a date window.
- `charliehr_list_leave_allowances`: List leave allowances. The current holiday allowance of every team member: allowance, used and remaining, in days and hours, with the leave period.
- `charliehr_get_team_member_leave_allowance`: Get a team member's leave allowance. The current holiday allowance of one team member (allowance, used, remaining, in days and hours, with the period).
- `charliehr_list_allowance_adjustments`: List a team member's allowance adjustments. All holiday allowance adjustments of one team member across every leave period (description, days/hours, carryover flag, creator, period).
- `charliehr_list_non_holiday_leave_allowances`: List a team member's non-holiday leave allowances. Days taken and limit for each non-holiday leave type (sick, compassionate...) of one team member.
- `charliehr_list_leave_types`: List leave types. The enabled leave types (Holiday, Sick...): id, name, deductible, default, auto-approved, sensitive.
- `charliehr_get_leave_type`: Get leave type. One leave type by id.
- `charliehr_list_company_holidays`: List company holidays. The company's holidays (bank holidays and closures): name, start/end date, duration, deductible. Optionally only those in a date window.
- `charliehr_list_restricted_dates`: List restricted dates. The dates on which leave is restricted (e.g. a year-end freeze): name, start/end date, duration. Optionally only those in a date window.
- `charliehr_list_salaries`: List salaries. SENSITIVE: the salary records of all team members (job title, pay rate, pay period, frequency, currency, effective date, employment type). Needs API keys with access to salary data.
- `charliehr_list_team_member_salaries`: List a team member's salaries. SENSITIVE: the salary history of one team member (job title, pay rate, currency, effective date).
- `charliehr_list_team_member_note_types`: List team member note types. The custom note types (fields such as Employee No. or Laptop Serial Number) with who may see them.
- `charliehr_get_team_member_note_type`: Get team member note type. One note type by id.
- `charliehr_list_team_member_notes`: List a team member's notes. The custom notes (label and content) stored on one team member (the content of a note labelled as a National Insurance number, and NI-number-looking text, is redacted).

### Changes data (1)

- `charliehr_create_team_member_note`: Add a note to a team member. WRITE: add a custom note (a value for one note type, e.g. an employee number) to a team member in Charlie. It is created immediately and visible to whoever the note type's permissions allow. Use charliehr\_list\_team\_member\_note\_types for the note type id.

### Your UsefulAPI plan (4)

- `charliehr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `charliehr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CharlieHR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `charliehr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CharlieHR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `charliehr_cancel_subscription`: Cancel the paid plan. Cancel every paid CharlieHR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run charliehr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CharlieHR in Claude or ChatGPT?

See who is off on leave in a date window. Check the holiday allowance left per person. List team members by office, team or manager. See where team members work on a day. Check company holidays and restricted leave dates. Add a custom note to a team member's profile. See [what you can do](https://usefulapi.io/charliehr/#uses) for the details.

### Is this an official CharlieHR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CharlieHR. The server calls the CharlieHR API with your own CharlieHR access, so it sees only the data that your account can see.

### How do I connect CharlieHR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CharlieHR by UsefulAPI** and the URL `https://charliehr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CharlieHR client id** and **CharlieHR client secret**. Then turn on **CharlieHR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http charliehr https://charliehr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/charliehr/#connect).

### How do I connect CharlieHR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CharlieHR by UsefulAPI** and the URL `https://charliehr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CharlieHR client id** and **CharlieHR client secret**. Then install **CharlieHR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CharlieHR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CharlieHR client id** and **CharlieHR client secret**. See [Before you connect](https://usefulapi.io/charliehr/#setup) for where to find them.

### Do I put my CharlieHR key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CharlieHR client id** and **CharlieHR client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CharlieHR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CharlieHR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CharlieHR.

### Can the AI change my CharlieHR data?

Yes, if you approve it. 1 of the 27 CharlieHR tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`charliehr_usage_status` is free). They do not change the limits of the CharlieHR API, which still apply. Each subscription covers this CharlieHR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `charliehr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `charliehr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `charliehr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CharlieHR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `charliehr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CharlieHR MCP server page](https://usefulapi.io/charliehr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
