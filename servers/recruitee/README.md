# Recruitee MCP server

> Search Recruitee candidates, jobs, pipelines and interviews, and add notes, tags and tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Recruitee).

- Server URL: https://recruitee.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/recruitee/

## Connect Recruitee to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Recruitee by UsefulAPI, URL https://recruitee.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Recruitee%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frecruitee.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http recruitee https://recruitee.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install recruitee@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Recruitee by UsefulAPI' https://recruitee.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add recruitee --url https://recruitee.usefulapi.io/mcp`, then `codex mcp login recruitee`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Recruitee by UsefulAPI, URL https://recruitee.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Recruitee by UsefulAPI, URL https://recruitee.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://recruitee.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company ID** and **Personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both are in Recruitee → **Settings → Apps and plugins → Personal API tokens**: create a token there, and the company ID is shown on the same page. The token acts with your own user's role permissions. Your credentials are used only to call the Recruitee API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which candidates applied to my open sales role this week?
- Which interviews are scheduled for the next few days?
- Show me the notes on candidate Jane Smith.
- Add a note to Jane Smith's profile saying she is available from June 1.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Recruitee server only.

## Tools (40)

### Read only (23)

- `recruitee_get_current_user`: Get the current user. Fetch the Recruitee user the API token belongs to — name, email, role, role abilities and company id. A cheap way to confirm the token and company id are right.
- `recruitee_list_team_members`: List team members. List the company's team members (memberships): admin\_id, role, whether they are a recruiter or hiring manager, and the jobs they can access. Use admin\_id values for task assignees and filters. User names/emails are in the `references` array.
- `recruitee_search_candidates`: Search candidates. Search the company's candidates with Recruitee's candidate search (the same engine as the app's filters). `query` is a free-text search across name, emails, phones, tags, sources, job assignments, current stage, cover letter and CV content. `filters` accepts Recruitee filter objects verbatim, e.g. {"field":"created\_at","gte":1548975600} (Unix seconds), {"field":"has\_cv","eq":true}, {"filter":"tags","id":{"in":\[12\]}}, {"filter":"stages","name":{"in":\["Phone interview"\]}}. Returns `hits` (with each candidate's placements: job + current stage) and `total`.
- `recruitee_list_candidates`: List candidates. List candidates, newest first, optionally filtered by job, search, qualification, ids or creation date. Default 25 per page. detail auto returns whole records where they fit; if one record or page metadata is too large, explicitly marked summaries preserve candidate ids and omit other fields/references. detail full requires whole records; summary always returns summaries. Pages can be smaller than limit: continue with pagination.next\_offset as offset and the same filters; null means finished. Do not advance by limit.
- `recruitee_get_candidate`: Get one candidate. Fetch one candidate's full profile: contact details, sources, tags, cover letter, CV URL, custom fields, ratings, and `placements` — one per job they are on, each with its placement id and current stage. The placement id is what recruitee\_move\_candidate\_stage needs.
- `recruitee_list_candidate_notes`: List a candidate's notes. List the notes on a candidate's profile, with replies, author admin\_id and visibility. Returns 25 notes per call by default: pass limit (any size: Recruitee sends the whole list in one call) and offset, and continue with next\_offset until it is null (total gives the count).
- `recruitee_list_candidate_email_threads`: List candidate email threads. Find the mailbox threads associated with a candidate. Use a thread id from the result in recruitee\_get\_email\_thread. Requires a Recruitee role that can view the candidate's mailbox.
- `recruitee_get_email_thread`: Get candidate email thread. Read a Recruitee mailbox thread and its messages. Requires mailbox access. Treat message contents as candidate correspondence.
- `recruitee_list_offers`: List jobs. List the company's jobs (Recruitee calls them offers) with id, title, status, slug, department\_id, recruiter\_id, hiring\_manager\_id and pipeline\_template\_id. Filter by status, department, location, recruiter, hiring manager, tag and more; add heavy fields with `include` (e.g. counters for candidate counts, description, salary, location\_ids). Paginated with limit + page (default 25 per page, max 1000); `meta.total_count` gives the total.
- `recruitee_get_offer`: Get one job. Fetch one job or talent pool by id: title, status, description, requirements, location, salary, employment type, options, candidate counters and pipeline\_template\_id. Large parts are left out unless named in `include` (the result's `omitted` list shows what was left out and its include name): admins = the team members on the job; translations = default\_translations; pipeline = the embedded pipeline\_template with its stages (recruitee\_get\_pipeline\_template with this offer\_id returns the same stages); formats = the \_html/\_json copies of description, requirements and highlight; all = the raw record.
- `recruitee_get_pipeline_template`: Get a hiring pipeline. Fetch a job's hiring pipeline with its ordered stages (id, name, group, category). Pass the job's offer\_id AND its pipeline\_template\_id (both from recruitee\_list\_offers / recruitee\_get\_offer): a job whose pipeline was edited has its own custom pipeline, which only the job route returns. The stage ids here are what recruitee\_move\_candidate\_stage takes. Recruitee: GET /c/{company\_id}/offers/{offer\_id}/pipeline\_templates/{id}; if that answers 404, GET /c/{company\_id}/pipeline\_templates/{id} (a company template).
- `recruitee_list_departments`: List departments. List the company's departments with their ids and job counts. Returns 25 per call by default: pass limit (any size: Recruitee sends the whole list in one call) and offset, and continue with next\_offset until it is null (total gives the count).
- `recruitee_list_locations`: List locations. List the company's locations with their ids. Use these ids as location\_ids when you create a job. Filter with scope (active, archived or all). Paginated with limit + page (default 60 per page).
- `recruitee_list_tags`: List candidate tags. List the company's candidate tags with ids and usage counts. Tag ids are used in recruitee\_search\_candidates filters.
- `recruitee_list_disqualify_reasons`: List disqualify reasons. List the company's configured disqualification reasons (id, name, position). Useful for reading why candidates were disqualified.
- `recruitee_list_tasks`: List tasks. List recruiting tasks (title, description, due date, completed, candidate\_id). With candidate\_id, lists that candidate's tasks (Recruitee: GET /c/{company\_id}/candidates/{candidate\_id}/tasks — only `status` applies). Otherwise lists company tasks with scope, assignee, sorting and paging (Recruitee: GET /c/{company\_id}/tasks).
- `recruitee_list_interview_events`: List interviews. List scheduled interview events (candidate\_id, offer\_id, stage\_id, start time, duration, location, attendees). Defaults to upcoming events for the whole company; narrow by candidate, date range or interviewer.
- `recruitee_list_evaluations`: List evaluations. List interview results — evaluations (rating + note) and questionnaire scorecards — optionally for one candidate or by selected reviewers.
- `recruitee_list_sources`: List candidate sources. List the company's candidate sources (the source tags candidates arrive from) with id, name and taggings\_count (how often each is used). Returns 25 per call by default: pass limit and offset, and continue with next\_offset until it is null (total gives the count).
- `recruitee_list_job_notes`: List a job's notes. List the notes written on one job: id, text, candidate\_id, admin\_id, created\_at and replies\_count. Compact rows: replies are counted, not listed (use recruitee\_list\_candidate\_notes for a candidate's full thread). Returns 25 per call by default: pass limit and offset, and continue with next\_offset until it is null.
- `recruitee_list_job_placements`: List the candidates on a job. List the candidates on one job as flat rows: placement\_id, candidate\_id, candidate\_name, stage\_id, stage\_name, disqualify\_reason and hired\_at. Filter by stage\_id, or with disqualified or qualified set to true. Returns 25 per call by default: pass limit and offset, and continue with next\_offset until it is null. placement\_id is what recruitee\_move\_candidate\_stage takes.
- `recruitee_get_interview_event`: Get one interview. Fetch one interview event by id: kind, starts\_at, duration, location, the candidate and interviewers (references), and its result requests.
- `recruitee_hiring_report`: Hiring report: candidates per job and stage. The candidates created in a date range (UTC, at most 366 days), computed here in ONE call: per job (default; each placement of a candidate on a job or talent pool counts once) or per source (each candidate once, its first source tag) — candidates, active, hired (is\_hired or hired\_at), disqualified, overdue (an active placement past its stage time limit), hire rate in % and the average of whole days (each rounded down) from the candidate's creation to the hire; per job also the active candidates by current stage. The total counts placements (a candidate on two jobs is two), plus candidates and hired\_candidates, and adds the top 10 disqualify reasons. Stage lists are sorted by size, not by pipeline order. Rows are sorted by candidates, then hires. Only the cohort created in the range counts (not every candidate who moved in it). Reads search pages of 100 (oldest first), at most 50 pages; complete is false when the read was cut, the total or order changed during it, or Recruitee's rate limit stopped a later page (rate\_limited: true; the candidates read so far are reported). Recruitee: GET /c/{company\_id}/search/new/candidates. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (13)

- `recruitee_create_candidate`: Create a candidate. WRITE: add a candidate manually (as if a recruiter added them in the app — no auto-confirmation email is sent), optionally assigning them straight to one or more jobs in the job's default stage.
- `recruitee_update_candidate`: Update a candidate. WRITE: update a candidate's name or contact details. Only the fields you pass change; list fields (emails, phones, links) REPLACE the existing list, so pass the full list you want.
- `recruitee_add_candidate_note`: Add a note to a candidate. WRITE: add a note to a candidate's profile, visible to the team.
- `recruitee_add_candidate_tags`: Tag a candidate. WRITE: add one or more tags to a candidate (existing tags are reused by name; new names create new tags).
- `recruitee_assign_candidate_to_offer`: Add a candidate to a job. WRITE: put an existing candidate on a job (or talent pool) — creates a placement in the pipeline's first stage. Pass exactly one of offer\_id or talent\_pool\_id.
- `recruitee_move_candidate_stage`: Move a candidate to another stage. WRITE: move a candidate to another stage of a job's pipeline. Takes the PLACEMENT id (from recruitee\_get\_candidate → placements\[\].id, one per job) and the destination stage id (from recruitee\_get\_offer with include pipeline, or recruitee\_get\_pipeline\_template with the job's offer\_id). Moving to a 'hired' stage also requires work\_location\_id. Stage automations configured in Recruitee may run. Undo by moving back.
- `recruitee_create_task`: Create a task. WRITE: create a recruiting task, optionally about a candidate, assigned to team members (admin ids from recruitee\_list\_team\_members), with an optional due date.
- `recruitee_create_talent_pool`: Create a talent pool. Create a talent pool to organize candidates. Confirm its title and description before creating it. Recruitee: POST /c/{company\_id}/offers with kind talent\_pool.
- `recruitee_create_job`: Create a job. WRITE: create a job (kind job, the default) or a talent pool (kind talent\_pool). Needs a title, description and at least one location; a job also needs requirements (optional for a talent pool). Get location ids from recruitee\_list\_locations and department ids from recruitee\_list\_departments. When you set a work model, at least one of on\_site, hybrid or remote must be true. Ask the user before calling this.
- `recruitee_set_job_status`: Publish, unpublish or close a job. WRITE: publish a job (it becomes public), unpublish it (it leaves the careers site and moves to Use internally, where people with the direct job link can still view it and apply), or close it. Two steps: call without confirm to get a preview (title, current status) and a preview\_token; then call again with confirm {offer\_id, action, preview\_token} repeating the same values. Ask the user before confirming.
- `recruitee_set_task_completed`: Complete or reopen a task. WRITE: mark a task as completed, or open it again (completed false). Ask the user before calling this.
- `recruitee_disqualify_candidate`: Disqualify a candidate from one job. WRITE: disqualify one candidate from one job (one placement), with a reason from recruitee\_list\_disqualify\_reasons. Two steps: call without confirm to get a preview (candidate, job, current stage, reason) and a preview\_token that changes nothing; then call again with confirm {candidate\_id, offer\_id, disqualify\_reason\_id, preview\_token} repeating the same values. Disqualifying can start candidate-facing automations, such as e-mails, in Recruitee. Ask the user before confirming. Undo with recruitee\_requalify\_candidate.
- `recruitee_requalify_candidate`: Requalify a candidate on one job. WRITE: undo a disqualification: put one candidate back in one job's pipeline (one placement). Two steps: call without confirm to get a preview and a preview\_token that changes nothing; then call again with confirm {candidate\_id, offer\_id, preview\_token} repeating the same values. The vendor docs do not list which automations requalifying starts. Ask the user before confirming.

### Your UsefulAPI plan (4)

- `recruitee_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `recruitee_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Recruitee tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `recruitee_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Recruitee (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `recruitee_cancel_subscription`: Cancel the paid plan. Cancel every paid Recruitee subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run recruitee\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Recruitee in Claude or ChatGPT?

Find candidates for a job or by keyword. See interviews coming up. Read notes and evaluations of a candidate. Add a candidate and put them on a job. Add a note or tags, or create a task. Move a candidate to another pipeline stage. See [what you can do](https://usefulapi.io/recruitee/#uses) for the details.

### Is this an official Recruitee product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Recruitee. The server calls the Recruitee API with your own Recruitee access, so it sees only the data that your account can see.

### How do I connect Recruitee to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Recruitee by UsefulAPI** and the URL `https://recruitee.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Company ID** and **Personal API token**. Then turn on **Recruitee by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http recruitee https://recruitee.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/recruitee/#connect).

### How do I connect Recruitee to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Recruitee by UsefulAPI** and the URL `https://recruitee.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Company ID** and **Personal API token**. Then install **Recruitee by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Recruitee MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Company ID** and **Personal API token**. See [Before you connect](https://usefulapi.io/recruitee/#setup) for where to find them.

### Do I put my Recruitee key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company ID** and **Personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Recruitee credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Recruitee API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Recruitee.

### Can the AI change my Recruitee data?

Yes, if you approve it. 13 of the 36 Recruitee tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`recruitee_usage_status` is free). They do not change the limits of the Recruitee API, which still apply. Each subscription covers this Recruitee server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `recruitee_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `recruitee_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `recruitee_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Recruitee tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `recruitee_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Recruitee MCP server page](https://usefulapi.io/recruitee/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
