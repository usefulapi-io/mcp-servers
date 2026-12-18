# Action1 MCP server

> Read endpoints, missing updates, CVE vulnerabilities, installed software and reports in Action1. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Action1).

- Server URL: https://action1.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/action1/

## Connect Action1 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Action1 by UsefulAPI, URL https://action1.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Action1%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faction1.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http action1 https://action1.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install action1@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Action1 by UsefulAPI' https://action1.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add action1 --url https://action1.usefulapi.io/mcp`, then `codex mcp login action1`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Action1 by UsefulAPI, URL https://action1.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Action1 by UsefulAPI, URL https://action1.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://action1.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Action1 region**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Action1 open **Configuration | Users & API Credentials** and click **New API Credentials**. Give them a role that only reads what you need. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which of our endpoints are offline or still need a reboot?
- List the missing critical updates across all organizations, grouped by endpoint.
- Which endpoints are affected by CVE-2021-44228, and is it on the CISA KEV list?
- Show the installed software on the finance endpoints and the last time each inventory scan ran.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Action1 server only.

## Tools (20)

### Read only (16)

- `action1_list_organizations`: List organizations. List the Action1 organizations these API credentials can reach, with their ids. Call this first: most other tools need an organization id.
- `action1_get_current_user`: Get the API user. Get the settings and roles of the user behind these API credentials. Use it to check what the credentials can see.
- `action1_search`: Search Action1. Search endpoints, software and other Action1 objects in one organization by text.
- `action1_list_endpoints`: List managed endpoints. List the managed endpoints (computers) of one organization or of all organizations, with status, OS, last-seen time and update state. Filter by status, update state, OS or reboot need.
- `action1_get_endpoint`: Get a managed endpoint. Get one managed endpoint: name, OS, hardware, agent version, last seen and status.
- `action1_list_endpoint_groups`: List endpoint groups. List the endpoint groups (dynamic or manual sets of endpoints) of one organization.
- `action1_list_group_endpoints`: List endpoints in a group. List the endpoints in one endpoint group, with the same filters as action1\_list\_endpoints.
- `action1_list_missing_updates`: List missing updates. List the software updates (patches) that endpoints still miss, across one organization or all organizations. Filter by approval status and severity.
- `action1_list_package_updates`: List updates for a package. List the updates of one software package and the endpoints they affect.
- `action1_list_vulnerabilities`: List vulnerable software. List the CVE vulnerabilities found on endpoints in one organization or all organizations, with CVSS score, remediation deadline and affected endpoint counts.
- `action1_get_vulnerability`: Get a CVE in an organization. Get one CVE as Action1 sees it in one organization: CVSS vector, exploitability, CISA KEV flag, remediation status and deadline.
- `action1_list_vulnerability_endpoints`: List endpoints affected by a CVE. List the endpoints in one organization or all organizations that a CVE affects, with the software involved.
- `action1_list_installed_software`: List installed software. List the software installed across the endpoints of one organization (the software inventory).
- `action1_list_automation_instances`: List automation runs. List automation runs (instances) of one organization with their status and completion.
- `action1_list_reports`: List reports. List the Action1 report definitions available to these credentials (built-in and custom). Use the report ids with action1\_get\_report\_rows. Returns one page of the list (limit, offset).
- `action1_get_report_rows`: Get report rows. Get the rows of one Action1 report for one organization. Use action1\_list\_reports for report ids.

### Your UsefulAPI plan (4)

- `action1_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `action1_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Action1 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `action1_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Action1 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `action1_cancel_subscription`: Cancel the paid plan. Cancel every paid Action1 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run action1\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Action1 in Claude or ChatGPT?

Find endpoints that are offline or need a reboot. List missing critical updates. Check whether a CVE affects your endpoints. Review installed software and automation runs. Read Action1 reports. See [what you can do](https://usefulapi.io/action1/#uses) for the details.

### Is this an official Action1 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Action1. The server calls the Action1 API with your own Action1 access, so it sees only the data that your account can see.

### How do I connect Action1 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Action1 by UsefulAPI** and the URL `https://action1.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Action1 region**, **Client ID** and **Client secret**. Then turn on **Action1 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http action1 https://action1.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/action1/#connect).

### How do I connect Action1 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Action1 by UsefulAPI** and the URL `https://action1.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Action1 region**, **Client ID** and **Client secret**. Then install **Action1 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Action1 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Action1 region**, **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/action1/#setup) for where to find them.

### Do I put my Action1 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Action1 region**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Action1 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Action1 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Action1.

### Can the AI change my Action1 data?

All 16 Action1 tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`action1_usage_status` is free). They do not change the limits of the Action1 API, which still apply. Each subscription covers this Action1 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `action1_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `action1_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `action1_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Action1 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `action1_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Action1 MCP server page](https://usefulapi.io/action1/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
