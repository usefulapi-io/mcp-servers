# Loxo MCP server

> Search candidates, jobs, placements, deals and the activity log; read scorecards in Loxo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Loxo).

- Server URL: https://loxo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/loxo/

## Connect Loxo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Loxo by UsefulAPI, URL https://loxo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Loxo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Floxo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http loxo https://loxo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install loxo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Loxo by UsefulAPI' https://loxo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add loxo --url https://loxo.usefulapi.io/mcp`, then `codex mcp login loxo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Loxo by UsefulAPI, URL https://loxo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Loxo by UsefulAPI, URL https://loxo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://loxo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Loxo agency slug** and **Loxo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Loxo → **Settings → API Keys** (only account admins can see that page). The agency slug is in your Loxo URL. Ask Loxo Support if you cannot find it. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which candidates are in the pipeline for our open engineering job?
- Show me the placements from this quarter.
- What did we log in the activity log for this candidate last week?
- List the open deals owned by me.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Loxo server only.

## Tools (23)

### Read only (19)

- `loxo_get_current_user`: Get current user. Return the Loxo user the API key belongs to (id, name, email). Use it to answer 'who am I' or to check the key.
- `loxo_search_people`: Search people. Search or list people in the agency CRM (candidates, contacts, talent) with a Lucene query and filters. Use loxo\_get\_person for one record.
- `loxo_get_person`: Get a person. Get one person (candidate, contact or talent) by id, with profile fields.
- `loxo_search_companies`: Search companies. Search or list companies (accounts, employers, clients) in the agency CRM. Use loxo\_get\_company for one record.
- `loxo_get_company`: Get a company. Get one company by id.
- `loxo_search_jobs`: Search jobs. Search or list jobs (recruiting searches, requisitions, openings) with filters. Use loxo\_get\_job for one record.
- `loxo_get_job`: Get a job. Get one job by id, with its details.
- `loxo_search_candidates`: Search candidates. Search candidates across the agency's hiring pipelines. Each result has the person, the job and the current workflow stage. Use the owner and stage filters for pipeline questions.
- `loxo_list_job_candidates`: List candidates for a job. List the candidates in one job's hiring pipeline.
- `loxo_get_job_candidate`: Get a job candidate. Get one candidate entry (a person in one job's pipeline) by its candidate id. This id is not a person id.
- `loxo_search_placements`: Search placements. Search or list placements (hires, hired candidates, filled positions). Use loxo\_get\_placement for one record.
- `loxo_get_placement`: Get a placement. Get one placement by id.
- `loxo_search_deals`: Search deals. Search or list deals (sales pipeline opportunities). Use loxo\_get\_deal for one record.
- `loxo_get_deal`: Get a deal. Get one deal (sales pipeline opportunity) by id.
- `loxo_search_person_events`: Search activity log. Search the activity log (person events: calls, emails, notes, meetings, interviews).
- `loxo_list_scorecards`: List scorecards. List scorecards (candidate interview feedback and ratings), filtered by person or job.
- `loxo_get_scorecard`: Get a scorecard. Get one scorecard by id.
- `loxo_list_workflow_stages`: List workflow stages. List the stages of a hiring workflow (the job pipeline by default). Use the stage ids in candidate searches.
- `loxo_list_job_statuses`: List job statuses. List the job status values of the agency (for example open or closed).

### Your UsefulAPI plan (4)

- `loxo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `loxo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Loxo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `loxo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Loxo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `loxo_cancel_subscription`: Cancel the paid plan. Cancel every paid Loxo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run loxo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Loxo in Claude or ChatGPT?

Review a job's hiring pipeline. Find candidates by owner or stage. Report placements for a period. Check open sales deals. Read interview feedback. Review the activity log. See [what you can do](https://usefulapi.io/loxo/#uses) for the details.

### Is this an official Loxo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Loxo. The server calls the Loxo API with your own Loxo access, so it sees only the data that your account can see.

### How do I connect Loxo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Loxo by UsefulAPI** and the URL `https://loxo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Loxo agency slug** and **Loxo API key**. Then turn on **Loxo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http loxo https://loxo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/loxo/#connect).

### How do I connect Loxo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Loxo by UsefulAPI** and the URL `https://loxo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Loxo agency slug** and **Loxo API key**. Then install **Loxo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Loxo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Loxo agency slug** and **Loxo API key**. See [Before you connect](https://usefulapi.io/loxo/#setup) for where to find them.

### Do I put my Loxo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Loxo agency slug** and **Loxo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Loxo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Loxo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Loxo.

### Can the AI change my Loxo data?

All 19 Loxo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`loxo_usage_status` is free). They do not change the limits of the Loxo API, which still apply. Each subscription covers this Loxo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `loxo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `loxo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `loxo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Loxo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `loxo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Loxo MCP server page](https://usefulapi.io/loxo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
