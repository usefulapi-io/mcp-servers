# Taleez MCP server

> Read Taleez recruiting data; create or update candidates and add them to pools or jobs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Taleez).

- Server URL: https://taleez.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/taleez/

## Connect Taleez to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Taleez by UsefulAPI, URL https://taleez.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Taleez%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftaleez.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http taleez https://taleez.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install taleez@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Taleez by UsefulAPI' https://taleez.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add taleez --url https://taleez.usefulapi.io/mcp`, then `codex mcp login taleez`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Taleez by UsefulAPI, URL https://taleez.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Taleez by UsefulAPI, URL https://taleez.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://taleez.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Taleez secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Taleez → account settings → **API & Webhooks** (copy the **secret** key, not the public one) and give it the scopes you want to allow. Candidate read scope is required for login. Candidate contact details, CV/document links, recruiting notes and events you request pass to your chosen AI client and its LLM provider; connect only records you are authorized to share. When requested, tools create or update candidates, set properties or associate them with pools or jobs. They do not hire, reject or delete candidates. Revoke this dedicated key in Taleez to stop vendor access. Billing is per secret key; rotating it starts a new usage and billing identity.

## Example requests

- Which of my jobs are published right now, and how many are in each contract type?
- Show me the pipeline steps and where candidate 4821 stands in each application.
- Find the candidate with the e-mail anna@example.com and list the talent pools she is in.
- Add candidates 4821 and 4822 to the 'Developers 2026' talent pool.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per secret API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per secret API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per secret API key, 1,000,000 tool calls / month

Each paid plan covers this Taleez server only.

## Tools (29)

### Read only (20)

- `taleez_list_jobs`: List jobs. List the job postings of the company (id, label, status DRAFT/PUBLISHED/DONE/SUSPENDED, contract, location, recruiter, unit, tags, visibility, public URL). Filter by status, contract, unit, city, tag, company label or visibility; sort by creation or publication date. Job and profile descriptions are only included with with\_details.
- `taleez_get_job`: Get job. One job posting by id with its full details: descriptions, contract, location, recruiter, unit, tags, custom properties, public and application URLs.
- `taleez_get_job_steps`: Get job pipeline steps. The recruitment pipeline steps of a job in order (id, name, order). Use them to read where each candidate stands.
- `taleez_get_job_statuses`: Get job status history. The status history of a job: each change (date timestamp, status DRAFT/PUBLISHED/SUSPENDED/DONE).
- `taleez_get_job_questions`: Get job application questions. The questions candidates answer when applying to a job (id, label, type, required, choices).
- `taleez_get_job_filters`: Count jobs by filter. The total number of jobs and the job counts per status, contract, city, tag and company label (only values with at least one job). A quick overview of the hiring activity.
- `taleez_list_job_properties`: List job properties. The custom job properties defined in the account (id, name, type, choices).
- `taleez_list_candidates`: List candidates. List the candidates in the company (id, name, mail, phone, language, location, social links, unit, creation date). Filter by exact e-mail address to find one person. Custom properties only with with\_props. Candidates contain personal data: use it only for the user's own recruiting.
- `taleez_get_candidate`: Get candidate. One candidate by id: name, mail, phone, language, location, social links, unit, CV link and custom properties.
- `taleez_get_candidate_applications`: Get candidate applications. Where a candidate stands: every application or association (type SPONTANEOUS, APPLICATION\_TO\_A\_JOB, ASSOCIATED\_TO\_A\_JOB...) with the job id, current pipeline step, rejected/hired dates and the step history.
- `taleez_get_candidate_properties`: Get candidate properties. The custom property values of a candidate (property id, name key, type, value or choices).
- `taleez_get_candidate_pools`: Get candidate pools. The talent pools a candidate belongs to (pool id, name, date added, referrer).
- `taleez_get_candidate_documents`: Get candidate documents. The documents attached to a candidate (CV, cover letter...): id, name, date, size and file URL.
- `taleez_get_candidate_events`: Get candidate events. The events (interviews, calls, meetings) scheduled with a candidate: subject, start/end, location, meeting URL, attendees.
- `taleez_list_candidate_properties`: List candidate properties. The custom candidate properties defined in the account (id, name, type, choices, disabled). Use the ids with taleez\_set\_candidate\_properties.
- `taleez_list_pools`: List talent pools. List the talent pools of the company (id, name, dates, recruiter).
- `taleez_list_pool_candidates`: List pool candidates. The candidates in one talent pool. Custom properties only with with\_props.
- `taleez_list_recruiters`: List recruiters. List the recruiters (users) of the company. Use the ids to read who owns a job or to credit a new candidate.
- `taleez_list_units`: List units. List the units (entities, subsidiaries, sites) of the company. Use the ids to filter jobs.
- `taleez_list_events`: List events. List the company's calendar events (interviews, meetings): subject, start/end timestamps, location, meeting URL, job id, attendees.

### Changes data (5)

- `taleez_create_candidate`: Create candidate. WRITE: add a new candidate to the Taleez database (first and last name required; the e-mail, if given, must be unique in the company). Creates a record only: the candidate is not attached to a job and no e-mail is sent by this call. Not idempotent: calling twice with no mail creates two candidates.
- `taleez_update_candidate`: Update candidate. WRITE: change a candidate's name, e-mail, phone, social links or location. The current record is read first and unchanged name, mail and phone are sent back, so only what you pass changes (Taleez' update endpoint otherwise needs first and last name). Social links and location, when given, REPLACE the existing ones (an empty social\_links object removes them all). Overwrites data; no message is sent.
- `taleez_set_candidate_properties`: Set candidate properties. WRITE: set custom property values on a candidate. For a property without choices pass value (DATE as yyyy-MM-dd); for a property with choices pass choices (choice ids, see taleez\_list\_candidate\_properties). An empty choices list removes all selected choices unless append\_choices is true. Overwrites the previous values of the listed properties.
- `taleez_add_candidates_to_pool`: Add candidates to a pool. WRITE: add existing candidates to a talent pool (see taleez\_list\_pools). Adding a candidate already in the pool is harmless. No message is sent.
- `taleez_add_candidates_to_job`: Add candidates to a job. WRITE: associate existing candidates to a job so they appear in its recruitment pipeline (the vendor's 'add candidates to a job'; this is an association made by the recruiter, not a candidate application, and this call sends no message). Pass location\_id for a job with several locations.

### Your UsefulAPI plan (4)

- `taleez_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `taleez_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Taleez tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `taleez_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Taleez (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `taleez_cancel_subscription`: Cancel the paid plan. Cancel every paid Taleez subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run taleez\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Taleez in Claude or ChatGPT?

Review current job postings. Look up a candidate’s applications. Inspect a talent pool. Add candidates to a pool. Update a candidate’s profile. See [what you can do](https://usefulapi.io/taleez/#uses) for the details.

### Is this an official Taleez product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Taleez. The server calls the Taleez API with your own Taleez access, so it sees only the data that your account can see.

### How do I connect Taleez to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Taleez by UsefulAPI** and the URL `https://taleez.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Taleez secret key**. Then turn on **Taleez by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http taleez https://taleez.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/taleez/#connect).

### How do I connect Taleez to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Taleez by UsefulAPI** and the URL `https://taleez.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Taleez secret key**. Then install **Taleez by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Taleez MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Taleez secret key**. See [Before you connect](https://usefulapi.io/taleez/#setup) for where to find it.

### Do I put my Taleez key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Taleez secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Taleez credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Taleez API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Taleez.

### Can the AI change my Taleez data?

Yes, if you approve it. 5 of the 25 Taleez tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`taleez_usage_status` is free). They do not change the limits of the Taleez API, which still apply. Each subscription covers this Taleez server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `taleez_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `taleez_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `taleez_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Taleez tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `taleez_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Taleez MCP server page](https://usefulapi.io/taleez/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
