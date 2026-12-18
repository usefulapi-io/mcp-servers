# CATS MCP server

> Read CATS candidates, jobs and pipelines, and make explicitly confirmed recruiting changes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CATS).

- Server URL: https://cats-ats.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cats-ats/

## Connect CATS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CATS by UsefulAPI, URL https://cats-ats.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CATS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcats-ats.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cats-ats https://cats-ats.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cats-ats@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CATS by UsefulAPI' https://cats-ats.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cats-ats --url https://cats-ats.usefulapi.io/mcp`, then `codex mcp login cats-ats`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CATS by UsefulAPI, URL https://cats-ats.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CATS by UsefulAPI, URL https://cats-ats.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cats-ats.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CATS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in CATS under **Settings → Administration → API** (a v3 key; old Transaction Codes do not work). Authorize UsefulAPI and your chosen AI client to process only the recruiting data you are entitled to share. Keep government IDs, health data, personal financial data and other CATS Prohibited Data out of this workflow. Use an authorized key appropriate for this workflow; the key-generation form offers no read-only scope selector. CATS documents a rolling 500 API requests per hour (the counter scope is unspecified). Writes require explicit confirmation and may cause configured account automation or webhooks. Requests are not replayed automatically. Your key is used only to call the CATS API on your behalf; it is never shown to anyone.

## Example requests

- List the latest candidates, one page at a time.
- Show the jobs in the recruiting pipeline.
- Summarize the activity history for candidate 123.
- Create a follow-up task after I confirm its details.

## Pricing

- Free: $0 per connected CATS site, 50 tool calls / month
- Pro: $15/mo · $150/yr per connected CATS site, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per connected CATS site, 100,000 tool calls / month
- Max: $95/mo · $950/yr per connected CATS site, 1,000,000 tool calls / month

Each paid plan covers this CATS server only.

## Tools (38)

### Read only (30)

- `cats_get_site`: Get CATS site. The CATS site (account) this API key belongs to: id, mode (recruiter or employer) and subdomain.
- `cats_list_users`: List users. List the CATS users (recruiters) with id, name, title and access level. Use the ids as owner or assignee.
- `cats_list_candidates`: List candidates. List candidates (personal data: name, emails, address, employer, skills, notes), one page at a time, max 100 per page. Use cats\_search\_candidates or cats\_filter\_candidates to find specific people.
- `cats_get_candidate`: Get candidate. One candidate by id (personal data).
- `cats_search_candidates`: Search candidates. Free-text search over candidates (name, email, skills, resume text...), paged.
- `cats_filter_candidates`: Filter candidates. Filter candidates by fields (read-only, although it is a POST): first\_name, last\_name, title, emails.primary, address.city/state/postal\_code, country\_code, current\_employer, key\_skills, notes, dates (date\_created, date\_modified), owner\_id, is\_hot... Each condition is {field, filter, value}; filters: exactly, contains, between {gte,lte}, greater\_than, less\_than, is\_empty, geo\_distance. Paged.
- `cats_list_candidate_pipelines`: List a candidate's pipelines. The jobs a candidate is in the pipeline for, with rating, workflow and current status id.
- `cats_list_candidate_activities`: List a candidate's activities. The activity log of a candidate (calls, meetings, notes, pipeline changes), paged.
- `cats_list_candidate_tasks`: List a candidate's tasks. Tasks attached to a candidate.
- `cats_list_candidate_attachments`: List a candidate's attachments (metadata). File names, sizes and whether each file is a resume, for a candidate's attachments. Metadata only: file contents are never downloaded.
- `cats_list_jobs`: List jobs. List job orders with title, location, company, recruiter, status and workflow ids, dates. Paged.
- `cats_get_job`: Get job. One job order by id, with its description.
- `cats_search_jobs`: Search jobs. Free-text search over job orders, paged.
- `cats_list_job_pipelines`: List a job's pipeline. The candidates in the pipeline of a job: pipeline id, candidate id, rating and current status id. Paged.
- `cats_list_job_statuses`: List job statuses. The statuses a job order can have (Active, OnHold, Closed...).
- `cats_list_pipelines`: List pipelines. List candidate-to-job pipelines (candidate id, job id, rating, workflow id, status id), paged.
- `cats_get_pipeline`: Get pipeline. One pipeline (a candidate on a job) by id.
- `cats_filter_pipelines`: Filter pipelines. Filter pipelines by id, candidate\_id, job\_id, status\_id, rating, date\_created or date\_modified (read-only, although it is a POST). Each condition is {field, filter, value}. Paged.
- `cats_get_pipeline_status_history`: Get pipeline status history. The status changes of a pipeline over time (status, who, when).
- `cats_list_workflows`: List pipeline workflows. The pipeline workflows (sets of statuses such as Contacted, Interviewing, Offered).
- `cats_list_workflow_statuses`: List workflow statuses. The statuses of one pipeline workflow (id, title, prerequisites, triggers). Use the ids with cats\_change\_pipeline\_status.
- `cats_list_companies`: List companies. List client companies (name, address, website, owner), paged.
- `cats_get_company`: Get company. One company by id.
- `cats_search_companies`: Search companies. Free-text search over companies, paged.
- `cats_list_contacts`: List contacts. List client contacts (personal data: name, title, emails, company), paged.
- `cats_get_contact`: Get contact. One client contact by id (personal data).
- `cats_search_contacts`: Search contacts. Free-text search over client contacts, paged.
- `cats_list_tasks`: List tasks. List tasks (description, priority 1-5, due date, assignee, completion, the record it is about), paged.
- `cats_get_task`: Get task. One task by id.
- `cats_list_activities`: List activities. The site-wide activity log (calls, emails logged, meetings, notes) with the record each is about, paged.

### Changes data (4)

- `cats_add_candidate_activity`: Add an activity (note) to a candidate. WRITE: Requires confirm:true. log an activity (a call, meeting, note...) on a candidate's record. It only records the entry in CATS: no email/SMS-send request is made, even for type 'email' or 'text\_message'. Creates a new entry each time (not idempotent).
- `cats_create_task`: Create a task. WRITE: Requires confirm:true. create a task in CATS, optionally about a candidate, contact, company or job and assigned to a user. Creates a new task each time (not idempotent); CATS may notify the assignee.
- `cats_change_pipeline_status`: Move a candidate to another pipeline status. WRITE: Requires confirm:true. change the status of a pipeline (move a candidate to another stage of a job's workflow, e.g. Interviewing, Offered, Rejected). Get the pipeline id from cats\_list\_candidate\_pipelines and the status id from cats\_list\_workflow\_statuses. Requires confirm:true. Requests that status triggers (which can e-mail people or change records) be suppressed: every trigger attached to the target status is sent with fire=false. CATS remains responsible for enforcing its trigger semantics; independently configured webhooks may still run. The change is recorded in the pipeline's status history.
- `cats_create_candidate`: Create a candidate. WRITE: Requires confirm:true. create one candidate record (personal data) with name, optional contact details and notes. Refuses when CATS finds a duplicate (check\_duplicate=true, the default). Creates a new record each time (not idempotent); no email-send request is made to the candidate and no login is created.

### Your UsefulAPI plan (4)

- `cats_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cats_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CATS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cats_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CATS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cats_cancel_subscription`: Cancel the paid plan. Cancel every paid CATS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cats\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CATS in Claude or ChatGPT?

Find a specific candidate. Review a job’s pipeline. Read candidate history. Create a follow-up task. Record a human-selected stage. See [what you can do](https://usefulapi.io/cats-ats/#uses) for the details.

### Is this an official CATS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CATS. The server calls the CATS API with your own CATS access, so it sees only the data that your account can see.

### How do I connect CATS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CATS by UsefulAPI** and the URL `https://cats-ats.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CATS API key**. Then turn on **CATS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cats-ats https://cats-ats.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cats-ats/#connect).

### How do I connect CATS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CATS by UsefulAPI** and the URL `https://cats-ats.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CATS API key**. Then install **CATS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CATS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CATS API key**. See [Before you connect](https://usefulapi.io/cats-ats/#setup) for where to find it.

### Do I put my CATS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CATS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CATS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CATS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CATS.

### Can the AI change my CATS data?

Yes, if you approve it. 4 of the 34 CATS tools can create or change data. The other 30 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cats_usage_status` is free). They do not change the limits of the CATS API, which still apply. Each subscription covers this CATS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cats_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cats_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cats_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CATS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cats_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CATS MCP server page](https://usefulapi.io/cats-ats/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
