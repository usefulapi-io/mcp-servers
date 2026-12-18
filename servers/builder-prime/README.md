# Builder Prime MCP server

> Read Builder Prime projects and meetings, and create or update them from chat. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Builder Prime).

- Server URL: https://builder-prime.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/builder-prime/

## Connect Builder Prime to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Builder Prime by UsefulAPI, URL https://builder-prime.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Builder%20Prime%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbuilder-prime.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http builder-prime https://builder-prime.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install builder-prime@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Builder Prime by UsefulAPI' https://builder-prime.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add builder-prime --url https://builder-prime.usefulapi.io/mcp`, then `codex mcp login builder-prime`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Builder Prime by UsefulAPI, URL https://builder-prime.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Builder Prime by UsefulAPI, URL https://builder-prime.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://builder-prime.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Builder Prime subdomain** and **Builder Prime Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Verification limitation: real-account authentication, reads and writes have not been tested. Published example-tenant probes return a generic JSON 400 for missing and synthetic keys. This release passed mock integration and hosted Worker tests; real-tenant verification remains outstanding.

In **Admin → Integrations → Open API → Generate New API Key**, create a dedicated key with **projects.read** for login; add meetings.read, employees.read, meetingtypes.read and meetingresults.read for those tools. Add projects.create/edit or meetings.create/edit only if you need writes. Enter just the subdomain, such as johnsfloors. Requested customer/business records pass to your chosen AI client and its LLM provider. Write tools execute immediately; ask your client to show changes and request approval. Revoke this integration key in Builder Prime to stop vendor access. Billing follows the subdomain and key together; replacing the key changes billing identity. Project lists cover changes within the past year. This is an independent integration.

## Example requests

- Show projects in progress and their customer names.
- Which sales meetings are scheduled this week?
- Show the details of project 111.
- Update the status of a project after I review the changes.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per tenant and API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per tenant and API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per tenant and API key, 1,000,000 tool calls / month

Each paid plan covers this Builder Prime server only.

## Tools (18)

### Read only (10)

- `builderprime_list_projects`: List projects. Read projects with projects.read. Pages start at 0, max100. Vendor defaults last-modified-since to one year ago and forbids older dates; this is not a complete all-history report. Response includes customer names available on projects.
- `builderprime_get_project`: Get project. Read one project and its customer/status/value fields. Requires projects.read.
- `builderprime_list_meetings`: List meetings. Read meetings beginning in a required date range (epoch milliseconds). Requires meetings.read; page is zero-based, limit max100.
- `builderprime_get_meeting`: Get meeting. Read one meeting; requires meetings.read.
- `builderprime_list_employees`: List employees. Read employees; requires employees.read. Pagination is zero-based, limit max100.
- `builderprime_get_employee`: Get employee. Read one employee; requires employees.read.
- `builderprime_list_meeting_types`: List meeting types. Read meeting-types; requires meetingtypes.read. Pagination is zero-based, limit max100.
- `builderprime_get_meeting_type`: Get meeting type. Read one meeting type; requires meetingtypes.read.
- `builderprime_list_meeting_results`: List meeting results. Read meeting-results; requires meetingresults.read. Pagination is zero-based, limit max100.
- `builderprime_get_meeting_result`: Get meeting result. Read one meeting result; requires meetingresults.read.

### Changes data (4)

- `builderprime_create_project`: Create project. Create a project attached to an existing client opportunity; projects.create required. Show the exact fields to the user before calling. Executes immediately, may trigger vendor workflows.
- `builderprime_update_project`: Update project. Modify only supplied project fields; projects.edit required. Status names must exactly match the account. Runs immediately; status changes may trigger workflows. No deletion/archiving.
- `builderprime_create_meeting`: Create meeting. Create a meeting for a client opportunity. meetings.create required. Confirm dates, timezone, attendee and type before calling; writes immediately and vendor notifications may occur.
- `builderprime_update_meeting`: Update meeting. Reschedule or edit meeting details; meetings.edit required. Runs immediately, no separate enforced approval. Blank location clears it. Read the existing meeting to check any unchanged start/end time before changing only one date.

### Your UsefulAPI plan (4)

- `builderprime_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `builderprime_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Builder Prime tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `builderprime_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Builder Prime (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `builderprime_cancel_subscription`: Cancel the paid plan. Cancel every paid Builder Prime subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run builderprime\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Builder Prime in Claude or ChatGPT?

Review recent projects. Check upcoming sales meetings. Update a project after reviewing its details. Book a meeting for an existing opportunity. See [what you can do](https://usefulapi.io/builder-prime/#uses) for the details.

### Is this an official Builder Prime product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Builder Prime. The server calls the Builder Prime API with your own Builder Prime access, so it sees only the data that your account can see.

### How do I connect Builder Prime to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Builder Prime by UsefulAPI** and the URL `https://builder-prime.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Builder Prime subdomain** and **Builder Prime Open API key**. Then turn on **Builder Prime by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http builder-prime https://builder-prime.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/builder-prime/#connect).

### How do I connect Builder Prime to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Builder Prime by UsefulAPI** and the URL `https://builder-prime.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Builder Prime subdomain** and **Builder Prime Open API key**. Then install **Builder Prime by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Builder Prime MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Builder Prime subdomain** and **Builder Prime Open API key**. See [Before you connect](https://usefulapi.io/builder-prime/#setup) for where to find them.

### Do I put my Builder Prime key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Builder Prime subdomain** and **Builder Prime Open API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Builder Prime credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Builder Prime API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Builder Prime.

### Can the AI change my Builder Prime data?

Yes, if you approve it. 4 of the 14 Builder Prime tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`builderprime_usage_status` is free). They do not change the limits of the Builder Prime API, which still apply. Each subscription covers this Builder Prime server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `builderprime_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `builderprime_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `builderprime_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Builder Prime tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `builderprime_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Builder Prime MCP server page](https://usefulapi.io/builder-prime/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
