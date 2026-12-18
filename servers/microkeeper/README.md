# Microkeeper MCP server

> Read staff, rosters, timesheets and leave, and add or update staff in Microkeeper. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Microkeeper).

- Server URL: https://microkeeper.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/microkeeper/

## Connect Microkeeper to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Microkeeper by UsefulAPI, URL https://microkeeper.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Microkeeper%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmicrokeeper.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http microkeeper https://microkeeper.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install microkeeper@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Microkeeper by UsefulAPI' https://microkeeper.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add microkeeper --url https://microkeeper.usefulapi.io/mcp`, then `codex mcp login microkeeper`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Microkeeper by UsefulAPI, URL https://microkeeper.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Microkeeper by UsefulAPI, URL https://microkeeper.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://microkeeper.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Microkeeper business key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Microkeeper, go to **Menu → Settings → General → Global → Developers**, then **Manage Business API Keys**. Keys are shown once. Your key is used only to call the API for your account.

## Example requests

- Who is rostered at our Melbourne site next week?
- Which staff have leave requests in the next month?
- Show the timesheets for the last 7 days for all staff.
- Add Noah Reid to Microkeeper as a new employee with ID MEL-C-031.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Microkeeper server only.

## Tools (15)

### Read only (8)

- `microkeeper_get_employees`: Get employees. Read staff profiles. Give changed\_since (yyyy-mm-dd, up to a year back) for everyone changed since then, or ids with id\_type for specific staff. With neither, returns all active staff. Action get\_employees (HR/Staff, Read Only).
- `microkeeper_get_group_config`: Get groups. Read the account's Groups (teams and sites that staff belong to). Action get\_group\_config (HR/Staff, Read Only).
- `microkeeper_get_locations`: Get locations. Read every Location (site) with its LID, third\_ID, address, active flag and managers. Action get\_locations (Account, Read Only).
- `microkeeper_get_roles`: Get roles. Read every Role (active and inactive) with its ROID and required skills. Action get\_roles (Account, Read Only).
- `microkeeper_get_jobs`: Get jobs. Read Jobs (projects, sites or functions staff clock to). Give JID or JobID lists for specific Jobs; otherwise status all or finished. Action get\_jobs (Account, Read Only).
- `microkeeper_get_roster`: Get roster. Read rostered shifts for every employee at active Locations, for up to 31 days (inclusive). Action get\_roster (Roster, Read Only).
- `microkeeper_get_timesheet`: Get timesheets. Read worked shifts for up to 31 days (inclusive), for all staff or the usernames given. Action get\_timesheet (Roster, Read Only).
- `microkeeper_get_leave`: Get leave requests. Read leave requests that start, end or run through a date range: type, dates and status. Action get\_leave (Payroll, Read Only).

### Changes data (3)

- `microkeeper_upsert_employees`: Add or update employees. Add new staff or update existing ones (matched by EmployeeID, then eusername, then EID). Only the fields you send change. A new employee gets a login email only if you set welcome. Action upsert\_employees (HR/Staff, Read/Write).
- `microkeeper_upsert_locations`: Add or update locations. Add Locations or update them (matched by LID, or by third\_ID). Locations you do not send stay as they are. Action upsert\_locations (Account, Read/Write).
- `microkeeper_update_jobs`: Add or update jobs. Add Jobs or update them (matched by JobID, or by JID; JID 0 adds). Jobs you do not send are not changed. Action update\_jobs (Account, Read/Write).

### Your UsefulAPI plan (4)

- `microkeeper_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `microkeeper_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Microkeeper tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `microkeeper_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Microkeeper (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `microkeeper_cancel_subscription`: Cancel the paid plan. Cancel every paid Microkeeper subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run microkeeper\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Microkeeper in Claude or ChatGPT?

See who is rostered at a site. Check worked hours for a period. Find staff on leave. Add a new employee or update staff details. Review jobs and groups. See [what you can do](https://usefulapi.io/microkeeper/#uses) for the details.

### Is this an official Microkeeper product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Microkeeper. The server calls the Microkeeper API with your own Microkeeper access, so it sees only the data that your account can see.

### How do I connect Microkeeper to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Microkeeper by UsefulAPI** and the URL `https://microkeeper.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Microkeeper business key**. Then turn on **Microkeeper by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http microkeeper https://microkeeper.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/microkeeper/#connect).

### How do I connect Microkeeper to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Microkeeper by UsefulAPI** and the URL `https://microkeeper.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Microkeeper business key**. Then install **Microkeeper by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Microkeeper MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Microkeeper business key**. See [Before you connect](https://usefulapi.io/microkeeper/#setup) for where to find it.

### Do I put my Microkeeper key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Microkeeper business key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Microkeeper credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Microkeeper API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Microkeeper.

### Can the AI change my Microkeeper data?

Yes, if you approve it. 3 of the 11 Microkeeper tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`microkeeper_usage_status` is free). They do not change the limits of the Microkeeper API, which still apply. Each subscription covers this Microkeeper server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `microkeeper_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `microkeeper_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `microkeeper_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Microkeeper tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `microkeeper_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Microkeeper MCP server page](https://usefulapi.io/microkeeper/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
