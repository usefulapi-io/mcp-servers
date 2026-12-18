# Recruit CRM MCP server

> Search candidates, jobs, deals and tasks; add candidates, notes and tasks in Recruit CRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Recruit CRM).

- Server URL: https://recruit-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/recruit-crm/

## Connect Recruit CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Recruit CRM by UsefulAPI, URL https://recruit-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Recruit%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frecruit-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http recruit-crm https://recruit-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install recruit-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Recruit CRM by UsefulAPI' https://recruit-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add recruit-crm --url https://recruit-crm.usefulapi.io/mcp`, then `codex mcp login recruit-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Recruit CRM by UsefulAPI, URL https://recruit-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Recruit CRM by UsefulAPI, URL https://recruit-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://recruit-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Recruit CRM API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Recruit CRM → **Admin Settings → API & Integrations**. Only the Account Owner can copy it, and the API needs the Business plan or higher. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which candidates did we add this week for the Senior Accountant job?
- Show the open jobs for our client Acme and who is assigned to each.
- Find candidates in Berlin with a Python skill and list their latest notes.
- Add a follow-up task for candidate jane-doe-1234 to call her on Monday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Recruit CRM server only.

## Tools (35)

### Read only (28)

- `recruitcrm_search_candidates`: Search candidates. Search candidates by name, email, phone, location, position, dates or owner. Enter at least one filter besides sort\_by and sort\_order.
- `recruitcrm_list_candidates`: List candidates. List all candidates, one page at a time.
- `recruitcrm_get_candidate`: Get a candidate. Get one candidate by slug, with contact details, status, owner and custom fields.
- `recruitcrm_count_candidates`: Count candidates. Count candidates that match the search filters, without returning them.
- `recruitcrm_get_candidate_work_history`: Get candidate work history. List a candidate's work experience entries.
- `recruitcrm_get_candidate_education_history`: Get candidate education history. List a candidate's education entries.
- `recruitcrm_get_candidate_hiring_stage`: Get candidate hiring stage for a job. Get a candidate's current hiring stage for one job.
- `recruitcrm_list_jobs`: List jobs. List all jobs, one page at a time.
- `recruitcrm_search_jobs`: Search jobs. Search jobs by name, status, location, company or contact.
- `recruitcrm_get_job`: Get a job. Get one job by slug, with its company, contact, location, status and custom fields.
- `recruitcrm_get_job_assigned_candidates`: List candidates assigned to a job. List the candidates assigned to one job, with an optional status filter.
- `recruitcrm_search_companies`: Search companies. Search companies by name, website, owner or dates.
- `recruitcrm_get_company`: Get a company. Get one company by slug, with address, industry, owner and custom fields.
- `recruitcrm_search_contacts`: Search contacts. Search client contacts by name, email, phone, company or owner.
- `recruitcrm_get_contact`: Get a contact. Get one contact by slug, with company, designation and custom fields.
- `recruitcrm_search_deals`: Search deals. Search deals by name, stage, company, contact, candidate, job or closing date.
- `recruitcrm_get_deal`: Get a deal. Get one deal by slug, with stage, value and linked records.
- `recruitcrm_search_tasks`: Search tasks. Search tasks by title, linked record, start date, owner or last update.
- `recruitcrm_get_task`: Get a task. Get one task by id, with its status, reminder and linked records.
- `recruitcrm_search_notes`: Search notes. Search notes by linked record and date.
- `recruitcrm_search_meetings`: Search meetings. Search meetings by title, linked record, start date, owner or last update.
- `recruitcrm_search_placements`: Search placements. Search placements by candidate, company, job, deal or contact.
- `recruitcrm_search_invoices`: Search invoices. Search invoices by issue or due date, status, or linked record.
- `recruitcrm_list_users`: List users. List the users (team members) of the account, with role and status.
- `recruitcrm_list_hiring_pipelines`: List hiring pipelines. List the hiring pipelines of the account (id and name).
- `recruitcrm_get_pipeline_stages`: Get pipeline stages. List the hiring stages of one hiring pipeline.
- `recruitcrm_list_hotlists`: List hotlists. List hotlists (saved candidate lists), one page at a time.
- `recruitcrm_list_custom_fields`: List custom fields. List the custom field definitions of one record type, with their ids and names.

### Changes data (3)

- `recruitcrm_create_task`: Create a task. Create a task linked to one candidate, company, contact, job or deal. Creates a new record in the account.
- `recruitcrm_create_note`: Create a note. Add a note to one candidate, company, contact, job or deal. Creates a new record in the account.
- `recruitcrm_create_candidate`: Create a candidate. Create a candidate record. Creates a new record in the account.

### Your UsefulAPI plan (4)

- `recruitcrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `recruitcrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Recruit CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `recruitcrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Recruit CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `recruitcrm_cancel_subscription`: Cancel the paid plan. Cancel every paid Recruit CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run recruitcrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Recruit CRM in Claude or ChatGPT?

Search candidates by location, position or owner. Review open jobs and the candidates assigned to them. Check deals and placements for a client company. Add a candidate and a follow-up task. Add a note after a call. See [what you can do](https://usefulapi.io/recruit-crm/#uses) for the details.

### Is this an official Recruit CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Recruit CRM. The server calls the Recruit CRM API with your own Recruit CRM access, so it sees only the data that your account can see.

### How do I connect Recruit CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Recruit CRM by UsefulAPI** and the URL `https://recruit-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Recruit CRM API token**. Then turn on **Recruit CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http recruit-crm https://recruit-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/recruit-crm/#connect).

### How do I connect Recruit CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Recruit CRM by UsefulAPI** and the URL `https://recruit-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Recruit CRM API token**. Then install **Recruit CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Recruit CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Recruit CRM API token**. See [Before you connect](https://usefulapi.io/recruit-crm/#setup) for where to find it.

### Do I put my Recruit CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Recruit CRM API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Recruit CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Recruit CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Recruit CRM.

### Can the AI change my Recruit CRM data?

Yes, if you approve it. 3 of the 31 Recruit CRM tools can create or change data. The other 28 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`recruitcrm_usage_status` is free). They do not change the limits of the Recruit CRM API, which still apply. Each subscription covers this Recruit CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `recruitcrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `recruitcrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `recruitcrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Recruit CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `recruitcrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Recruit CRM MCP server page](https://usefulapi.io/recruit-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
