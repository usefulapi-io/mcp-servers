# Redmine MCP server

> List projects, issues and time entries; create and update issues, log time in Redmine. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Redmine).

- Server URL: https://redmine.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/redmine/

## Connect Redmine to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Redmine by UsefulAPI, URL https://redmine.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Redmine%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fredmine.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http redmine https://redmine.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install redmine@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Redmine by UsefulAPI' https://redmine.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add redmine --url https://redmine.usefulapi.io/mcp`, then `codex mcp login redmine`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Redmine by UsefulAPI, URL https://redmine.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Redmine by UsefulAPI, URL https://redmine.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://redmine.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Redmine instance address** and **Your Redmine API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Redmine, turn on the REST web service under **Administration → Settings → API**. Then copy your key from **My account → API access key**. Enter the root https address of your instance, without a path. The key acts with your Redmine user's permissions.

## Example requests

- Which open issues are assigned to me?
- Show issue 1234 with its journal notes.
- Log 1.5 hours on issue 1234 for today.
- List the projects and their trackers.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Redmine server only.

## Tools (16)

### Read only (9)

- `redmine_get_current_user`: Get the current user. Show the Redmine user that the API key belongs to: id, login, name, and admin flag.
- `redmine_list_projects`: List projects. List the projects the connected user can see. Optionally include trackers, issue categories, enabled modules, time-entry activities, or issue custom fields.
- `redmine_get_project`: Get project details. Get one project by numeric id or identifier. Optionally include its trackers, categories, modules, activities, or custom fields.
- `redmine_list_issues`: List issues. List issues with optional filters. Redmine returns open issues only unless status\_id says otherwise. Date filters use an operator, e.g. \>=2026-01-01 or \>\<2026-01-01|2026-01-31.
- `redmine_get_issue`: Get issue details. Get one issue by numeric id. Optionally include its journals (notes and changes), children, attachments, relations, changesets, watchers, or allowed statuses.
- `redmine_list_time_entries`: List time entries. List logged time, optionally filtered by project, user, and an inclusive spent-on date range.
- `redmine_list_trackers`: List trackers. List all trackers (issue types such as Bug or Feature) with their default status.
- `redmine_list_issue_statuses`: List issue statuses. List all issue statuses with their ids and whether each one closes the issue.
- `redmine_list_enumerations`: List priorities or activities. List the issue priorities or the time-entry activities, with their ids. Use these ids in issue and time-entry tools.

### Changes data (3)

- `redmine_create_issue`: Create an issue. Create one issue in a project, as the connected user. Only the listed fields are sent; custom fields are not set.
- `redmine_update_issue`: Update an issue or add a note. Change selected fields on one issue, or add a note with notes (private\_notes makes it private). Omitted fields stay unchanged; null clears a date.
- `redmine_add_time_entry`: Log time. Log time on one issue or one project, as the connected user. Hours are decimal; spent\_on uses YYYY-MM-DD.

### Your UsefulAPI plan (4)

- `redmine_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `redmine_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Redmine tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `redmine_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Redmine (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `redmine_cancel_subscription`: Cancel the paid plan. Cancel every paid Redmine subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run redmine\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Redmine in Claude or ChatGPT?

List open issues and read one in detail. Review time logged on a project. Log hours on an issue. Create an issue in a project. Change an issue status or add a note. See [what you can do](https://usefulapi.io/redmine/#uses) for the details.

### Is this an official Redmine product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Redmine. The server calls the Redmine API with your own Redmine access, so it sees only the data that your account can see.

### How do I connect Redmine to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Redmine by UsefulAPI** and the URL `https://redmine.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Redmine instance address** and **Your Redmine API key**. Then turn on **Redmine by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http redmine https://redmine.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/redmine/#connect).

### How do I connect Redmine to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Redmine by UsefulAPI** and the URL `https://redmine.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Redmine instance address** and **Your Redmine API key**. Then install **Redmine by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Redmine MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Redmine instance address** and **Your Redmine API key**. See [Before you connect](https://usefulapi.io/redmine/#setup) for where to find them.

### Do I put my Redmine key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Redmine instance address** and **Your Redmine API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Redmine credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Redmine API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Redmine.

### Can the AI change my Redmine data?

Yes, if you approve it. 3 of the 12 Redmine tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`redmine_usage_status` is free). They do not change the limits of the Redmine API, which still apply. Each subscription covers this Redmine server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `redmine_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `redmine_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `redmine_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Redmine tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `redmine_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Redmine MCP server page](https://usefulapi.io/redmine/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
