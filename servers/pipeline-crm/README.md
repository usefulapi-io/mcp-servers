# Pipeline CRM MCP server

> Manage Pipeline CRM deals, people, companies, notes and calendar entries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pipeline CRM).

- Server URL: https://pipeline-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pipeline-crm/

## Connect Pipeline CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pipeline CRM by UsefulAPI, URL https://pipeline-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pipeline%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpipeline-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pipeline-crm https://pipeline-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pipeline-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pipeline CRM by UsefulAPI' https://pipeline-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pipeline-crm --url https://pipeline-crm.usefulapi.io/mcp`, then `codex mcp login pipeline-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pipeline CRM by UsefulAPI, URL https://pipeline-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pipeline CRM by UsefulAPI, URL https://pipeline-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pipeline-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API token (or legacy api_key)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Pipeline CRM under your **profile → API tokens** (an account admin may first need to grant you access). Choose Read only if you only need reports. With an older **api_key** (Admin → API Keys), also enter the **app key** from Admin → API Integrations; with an API token, leave the app key empty. Your credentials are used only to call the Pipeline CRM API on your behalf; they are never shown to anyone.

## Example requests

- How many deals do I have in each stage and what is their total value?
- Show my open deals expected to close this month.
- Find the contact Jane Smith and show her notes.
- Add a note to the Acme Ltd deal: sent the proposal today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Pipeline CRM server only.

## Tools (34)

### Read only (21)

- `pipelinecrm_get_profile`: Get my profile. The Pipeline CRM user this credential acts as: id, name and whether they are an account admin. The user's api\_key is never returned.
- `pipelinecrm_list_users`: List users. List the users of the Pipeline CRM account (id, name, email, team, admin flag). Use the ids as owners of deals, people and companies. api\_key values are never returned.
- `pipelinecrm_get_user`: Get user. One user of the account by id. The user's api\_key is never returned.
- `pipelinecrm_list_deals`: List deals. List or search deals with stage, owner, company, primary contact, value, probability and expected close date. Filter by name, stage, pipeline, status, owner, company, contact, archived flag, value range and created, expected-close, closed or modified dates. Money values come back as decimal strings.
- `pipelinecrm_get_deal`: Get deal. One deal by id with owner, company, people, stage, status, loss/won reasons, tags, custom fields and the next task.
- `pipelinecrm_deal_totals_by_stage`: Deal totals by stage. Count and total value of the deals visible to the user in every deal stage: the pipeline summary.
- `pipelinecrm_list_deal_notes`: List notes on a deal. List the notes (activities) logged on one deal, with author, category and content.
- `pipelinecrm_list_people`: List people (leads and contacts). List or search people (leads and contacts) with email, phones, position, company, owner, lead status and tags. Use search for a quick match on name, email or company name, or filter precisely.
- `pipelinecrm_get_person`: Get person. One person (lead or contact) by id with all contact details, company, owner, tags and custom fields.
- `pipelinecrm_list_person_deals`: List deals of a person. List the deals one person is associated with.
- `pipelinecrm_list_person_notes`: List notes on a person. List the notes (activities) logged on one person.
- `pipelinecrm_list_companies`: List companies. List or search companies with address, website, phones, owner, tags and pipeline totals.
- `pipelinecrm_get_company`: Get company. One company by id with address, phones, website, owner, tags and custom fields.
- `pipelinecrm_list_company_people`: List people at a company. List the people (leads and contacts) who work at one company.
- `pipelinecrm_list_notes`: List notes. List notes (called activities in the Pipeline CRM app) attached to a deal, person or company. Pass at least one of deal\_id, person\_id, company\_id. Filter by text, category, author and created date.
- `pipelinecrm_get_note`: Get note. One note (activity) by id with its content, author, category, associations and comments.
- `pipelinecrm_list_calendar_entries`: List tasks and events. List calendar entries: tasks (a due date) and events (a start and end time) tied to deals, people or companies. Filter by kind, owner, a date range, and completed, incomplete or late.
- `pipelinecrm_get_calendar_entry`: Get task or event. One calendar entry (task or event) by id.
- `pipelinecrm_list_deal_stages`: List deal stages. List the deal stages with id, name, default win probability and the pipeline each belongs to. Use the ids to filter or move deals.
- `pipelinecrm_list_deal_pipelines`: List deal pipelines. List the deal pipelines (each has its own stages) with id, name and which one is the default.
- `pipelinecrm_list_lookup`: List lookup values. List one set of account lookup values to get ids for filters and writes. kind: deal\_statuses, deal\_loss\_reasons, deal\_won\_reasons, deal\_tags, lead\_statuses, lead\_sources, contact\_tags, company\_tags, note\_categories, event\_categories, task\_priorities, task\_statuses, teams.

### Changes data (9)

- `pipelinecrm_create_deal`: Create deal. WRITE: create a deal. Give the owner (user id), stage id, value, expected close date and company or primary contact when known; a new company is created from company\_name if no company\_id is given. No email is sent to the owner.
- `pipelinecrm_update_deal`: Update deal. WRITE: change fields of a deal; only the fields you pass change. Move it to another stage with stage\_id. Setting probability to 100 or 0 closes the deal as won or lost; give won/loss reason ids when you do. Archive with archived: true. No email is sent to a new owner.
- `pipelinecrm_create_person`: Create person. WRITE: create a lead or contact. Pass at least a first or last name or an email. No email is sent to the owner.
- `pipelinecrm_update_person`: Update person. WRITE: change fields of a person; only the fields you pass change. Pass type Contact to convert a lead.
- `pipelinecrm_create_company`: Create company. WRITE: create a company.
- `pipelinecrm_update_company`: Update company. WRITE: change fields of a company; only the fields you pass change.
- `pipelinecrm_add_note`: Add note. WRITE: log a note (activity) on a deal, person or company. Pass at least one of deal\_id, person\_id, company\_id.
- `pipelinecrm_create_calendar_entry`: Create task or event. WRITE: create a task (CalendarTask, optional due date) or an event (CalendarEvent, start\_time and end\_time required), optionally tied to a deal, person or company.
- `pipelinecrm_update_calendar_entry`: Update task or event. WRITE: change a task or event; only the fields you pass change. Pass complete: true to mark a task done.

### Your UsefulAPI plan (4)

- `pipelinecrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pipelinecrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pipeline CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pipelinecrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pipeline CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pipelinecrm_cancel_subscription`: Cancel the paid plan. Cancel every paid Pipeline CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pipelinecrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pipeline CRM in Claude or ChatGPT?

Summarize your pipeline by deal stage. Find open deals expected to close soon. Find a contact and read their notes and deals. Create or update a deal, update a person, add a company. Add notes, create tasks or events, or complete tasks. See [what you can do](https://usefulapi.io/pipeline-crm/#uses) for the details.

### Is this an official Pipeline CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pipeline CRM. The server calls the Pipeline CRM API with your own Pipeline CRM access, so it sees only the data that your account can see.

### How do I connect Pipeline CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pipeline CRM by UsefulAPI** and the URL `https://pipeline-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API token (or legacy api_key)**. Then turn on **Pipeline CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pipeline-crm https://pipeline-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pipeline-crm/#connect).

### How do I connect Pipeline CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pipeline CRM by UsefulAPI** and the URL `https://pipeline-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API token (or legacy api_key)**. Then install **Pipeline CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pipeline CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API token (or legacy api_key)**. See [Before you connect](https://usefulapi.io/pipeline-crm/#setup) for where to find it.

### Do I put my Pipeline CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API token (or legacy api_key)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pipeline CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pipeline CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pipeline CRM.

### Can the AI change my Pipeline CRM data?

Yes, if you approve it. 9 of the 30 Pipeline CRM tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pipelinecrm_usage_status` is free). They do not change the limits of the Pipeline CRM API, which still apply. Each subscription covers this Pipeline CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pipelinecrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pipelinecrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pipelinecrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pipeline CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pipelinecrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pipeline CRM MCP server page](https://usefulapi.io/pipeline-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
