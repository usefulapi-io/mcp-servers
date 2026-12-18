# Ceipal MCP server

> Read job postings, applicants, submissions, clients, vendors, interviews and placements in Ceipal. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ceipal).

- Server URL: https://ceipal.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ceipal/

## Connect Ceipal to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ceipal by UsefulAPI, URL https://ceipal.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ceipal%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fceipal.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ceipal https://ceipal.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ceipal@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ceipal by UsefulAPI' https://ceipal.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ceipal --url https://ceipal.usefulapi.io/mcp`, then `codex mcp login ceipal`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ceipal by UsefulAPI, URL https://ceipal.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ceipal by UsefulAPI, URL https://ceipal.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ceipal.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Admin email**, **API password** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An administrator sets the API password and creates the API key in the Ceipal ATS Admin Panel (API settings). Ask your Ceipal account representative if API access is not on for your account. Your details are used only to call your own Ceipal account and are never shown to anyone.

## Example requests

- Which open job postings were added in the last 7 days, and who is the recruiter for each?
- Find the applicant with the email jane@example.com and show her skills and work authorization.
- List the submissions for our Java developer job and their pipeline status.
- Which consultants are on the bench right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ceipal server only.

## Tools (28)

### Read only (24)

- `ceipal_list_job_postings`: List job postings. List job postings, one page at a time. Read only. GET /v2/getJobPostingsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_job_requisitions`: List job requisitions. List job requisitions, one page at a time. Read only. GET /v2/getRequisitionsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_applicants`: List applicants. List applicants (candidates), one page at a time. Read only. GET /v2/getApplicantsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_submissions`: List submissions. List submissions of applicants to a job, one page at a time. Read only. GET /v2/getSubmissionsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_talent_bench`: List talent bench. List bench consultants, one page at a time. Read only. GET /v2/getBenchList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_clients`: List clients. List clients, one page at a time. Read only. GET /v2/getClientsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_client_notes`: List client notes. List notes of a client or lead, one page at a time. Read only. GET /v2/getClientNotesList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_client_contacts`: List client contacts. List client contacts, one page at a time. Read only. GET /v2/getClientContactsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_leads`: List leads. List sales leads, one page at a time. Read only. GET /v2/getLeadsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_vendors`: List vendors. List vendors (staffing partners), one page at a time. Read only. GET /v2/getVendorsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_interviews`: List interviews. List interviews, one page at a time. Read only. GET /v2/getInterviewsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_placements`: List placements. List placements, one page at a time. Read only. GET /v2/getPlacementsList/. Reads are limited to 60 a minute per account token.
- `ceipal_list_users`: List users. List users of the Ceipal account, one page at a time. Read only. GET /v2/getUsersList/. Reads are limited to 60 a minute per account token.
- `ceipal_get_job_posting`: Get job posting. Get one job posting by its encrypted id from ceipal\_list\_job\_postings. Read only.
- `ceipal_get_job_requisition`: Get job requisition. Get one job requisition by its encrypted id from ceipal\_list\_job\_requisitions. Read only.
- `ceipal_get_applicant`: Get applicant. Get one applicant with documents and custom fields by its encrypted id from ceipal\_list\_applicants. Read only.
- `ceipal_get_submission`: Get submission. Get one submission by its encrypted id from ceipal\_list\_submissions. Read only.
- `ceipal_get_bench_consultant`: Get bench consultant. Get one bench consultant by its encrypted id from ceipal\_list\_talent\_bench. Read only.
- `ceipal_get_client`: Get client. Get one client with contacts and accounts by its encrypted id from ceipal\_list\_clients. Read only.
- `ceipal_get_lead`: Get lead. Get one sales lead with contacts by its encrypted id from ceipal\_list\_leads. Read only.
- `ceipal_get_vendor`: Get vendor. Get one vendor with contacts by its encrypted id from ceipal\_list\_vendors. Read only.
- `ceipal_get_interview`: Get interview. Get one interview by its encrypted id from ceipal\_list\_interviews. Read only.
- `ceipal_get_placement`: Get placement. Get one placement with pay details by its encrypted id from ceipal\_list\_placements. Read only.
- `ceipal_get_user`: Get user. Get one user by its encrypted id from ceipal\_list\_users. Read only.

### Your UsefulAPI plan (4)

- `ceipal_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ceipal_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ceipal tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ceipal_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ceipal (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ceipal_cancel_subscription`: Cancel the paid plan. Cancel every paid Ceipal subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ceipal\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ceipal in Claude or ChatGPT?

Review the applicants for a job. Prepare for an interview. Check the talent bench. Review a client account. Track placements and vendors. See [what you can do](https://usefulapi.io/ceipal/#uses) for the details.

### Is this an official Ceipal product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ceipal. The server calls the Ceipal API with your own Ceipal access, so it sees only the data that your account can see.

### How do I connect Ceipal to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ceipal by UsefulAPI** and the URL `https://ceipal.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Admin email**, **API password** and **API key**. Then turn on **Ceipal by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ceipal https://ceipal.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ceipal/#connect).

### How do I connect Ceipal to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ceipal by UsefulAPI** and the URL `https://ceipal.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Admin email**, **API password** and **API key**. Then install **Ceipal by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ceipal MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Admin email**, **API password** and **API key**. See [Before you connect](https://usefulapi.io/ceipal/#setup) for where to find them.

### Do I put my Ceipal key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Admin email**, **API password** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ceipal credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ceipal API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ceipal.

### Can the AI change my Ceipal data?

All 24 Ceipal tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ceipal_usage_status` is free). They do not change the limits of the Ceipal API, which still apply. Each subscription covers this Ceipal server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ceipal_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ceipal_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ceipal_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ceipal tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ceipal_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ceipal MCP server page](https://usefulapi.io/ceipal/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
