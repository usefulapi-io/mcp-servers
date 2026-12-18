# Crelate MCP server

> Search contacts, jobs and companies; read notes, tasks and stages; add notes and tasks in Crelate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Crelate).

- Server URL: https://crelate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/crelate/

## Connect Crelate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Crelate by UsefulAPI, URL https://crelate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Crelate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcrelate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http crelate https://crelate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install crelate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Crelate by UsefulAPI' https://crelate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add crelate --url https://crelate.usefulapi.io/mcp`, then `codex mcp login crelate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Crelate by UsefulAPI, URL https://crelate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Crelate by UsefulAPI, URL https://crelate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://crelate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Crelate API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Crelate → **Settings → My Settings & Preferences**. Your organization admin must turn on API access for your user (Settings → Advanced Settings → User Roles). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the candidate named Maria Lopez and show her open jobs.
- Which candidates moved to the interview stage on the Senior Nurse job this week?
- List the tasks due this week for my recruiters.
- Add a note to the Acme Ltd company record: called the hiring manager, follow up Monday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Crelate server only.

## Tools (22)

### Read only (16)

- `crelate_get_current_user`: Get current user. Return the Crelate user that the API key belongs to, with the user's id, name, email and time zone. Use it to check which account is connected.
- `crelate_get_organization`: Get organization. Return the Crelate organization (company name, display name, time zone) for this API key.
- `crelate_list_users`: List users. List the users (recruiters and staff) in the organization, with their ids, names and emails. Use the ids as owner\_ids in other tools.
- `crelate_search_contacts`: Search contacts. Keyword search across all contacts by name, contact number, or other indexed text. Returns each match with its id, title and status. For the record type, call crelate\_get\_contact with fields \["RecordType"\].
- `crelate_list_contacts`: List contacts. List contacts with filters: ids, emails, tag names, owners, record types (candidate, sales, and others), and modification dates. Returns Data plus Metadata.MoreRecords for paging.
- `crelate_get_contact`: Get a contact. Return one contact by id: name, email and phone fields, owners, tags, status, and last activity dates.
- `crelate_search_jobs`: Search jobs. Keyword search across all jobs (open roles and projects) by job name or number.
- `crelate_list_jobs`: List jobs. List jobs with filters: company ids, owners, open or published state, tags, and modification dates. Returns Data plus Metadata.MoreRecords for paging.
- `crelate_get_job`: Get a job. Return one job by id: name, company, owners, status, open and published state, and dates.
- `crelate_get_job_stage_history`: Get job stage history. Return the stage-change history of candidates on one job: who moved from which stage to which, and when. Optionally limit it to one contact.
- `crelate_list_workflow_statuses`: List pipeline stages. List the workflow statuses (pipeline stages) that candidates and jobs move through, with their ids and names. Use the ids to read stage history.
- `crelate_search_companies`: Search companies. Keyword search across all companies (clients and other organizations) by name.
- `crelate_list_companies`: List companies. List companies with filters: ids, names, owners, tags, and modification dates. Returns Data plus Metadata.MoreRecords for paging.
- `crelate_get_company`: Get a company. Return one company by id: name, owners, tags, status and dates.
- `crelate_list_notes`: List notes. List note activities. Filter by the record they are attached to (parent\_id, a contact, company or job id), by author or by modification date.
- `crelate_list_tasks`: List tasks. List task activities (to-dos with a due date). Filter by the record they are attached to, by owner, or by completion state.

### Changes data (2)

- `crelate_create_note`: Add a note. Add a note to a contact, company or job (a note activity). Writes a new record every time it runs.
- `crelate_create_task`: Create a task. Create a task (a to-do with a due date) on a contact, company or job. Writes a new record every time it runs.

### Your UsefulAPI plan (4)

- `crelate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `crelate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Crelate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `crelate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Crelate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `crelate_cancel_subscription`: Cancel the paid plan. Cancel every paid Crelate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run crelate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Crelate in Claude or ChatGPT?

Find a contact and read the record. Follow candidates through the pipeline. Review open tasks for recruiters. Add a note after a client call. Create a follow-up task. See [what you can do](https://usefulapi.io/crelate/#uses) for the details.

### Is this an official Crelate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Crelate. The server calls the Crelate API with your own Crelate access, so it sees only the data that your account can see.

### How do I connect Crelate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Crelate by UsefulAPI** and the URL `https://crelate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Crelate API key**. Then turn on **Crelate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http crelate https://crelate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/crelate/#connect).

### How do I connect Crelate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Crelate by UsefulAPI** and the URL `https://crelate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Crelate API key**. Then install **Crelate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Crelate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Crelate API key**. See [Before you connect](https://usefulapi.io/crelate/#setup) for where to find it.

### Do I put my Crelate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Crelate API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Crelate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Crelate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Crelate.

### Can the AI change my Crelate data?

Yes, if you approve it. 2 of the 18 Crelate tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`crelate_usage_status` is free). They do not change the limits of the Crelate API, which still apply. Each subscription covers this Crelate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `crelate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `crelate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `crelate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Crelate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `crelate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Crelate MCP server page](https://usefulapi.io/crelate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
