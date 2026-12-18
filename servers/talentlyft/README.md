# TalentLyft MCP server

> Read jobs, candidates and applications; add candidate notes and move applications in TalentLyft. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TalentLyft).

- Server URL: https://talentlyft.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/talentlyft/

## Connect TalentLyft to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TalentLyft by UsefulAPI, URL https://talentlyft.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TalentLyft%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftalentlyft.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http talentlyft https://talentlyft.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install talentlyft@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TalentLyft by UsefulAPI' https://talentlyft.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add talentlyft --url https://talentlyft.usefulapi.io/mcp`, then `codex mcp login talentlyft`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TalentLyft by UsefulAPI, URL https://talentlyft.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TalentLyft by UsefulAPI, URL https://talentlyft.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://talentlyft.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TalentLyft Access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in TalentLyft → profile icon → **Integrations** → **TalentLyft Access token settings**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which jobs are open right now, and how many candidates applied to each?
- Show me the candidates who applied to the sales manager job this week.
- Move Anna Berg's application for the support role to the interview stage.
- Add a note to the candidate Jan de Vries saying the reference check is done.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TalentLyft server only.

## Tools (18)

### Read only (12)

- `talentlyft_list_jobs`: List jobs. List jobs in the TalentLyft account, filterable by status and text. Use the returned job ids with talentlyft\_get\_job and talentlyft\_list\_job\_stages.
- `talentlyft_get_job`: Get a job. Get one job by id, including its details.
- `talentlyft_list_job_stages`: List job stages. List the hiring stages of one job, in order. Use a stage id with talentlyft\_move\_application\_to\_stage.
- `talentlyft_list_candidates`: List candidates. List candidates, optionally only those who applied for some jobs or were created after a date. Returns candidate ids for talentlyft\_get\_candidate.
- `talentlyft_get_candidate`: Get a candidate. Get one candidate by id, with contact details, tags, and the list of applications (each with its job and stage).
- `talentlyft_list_candidate_activities`: List candidate activities. List the timeline activities of one candidate (notes, stage moves, and other events).
- `talentlyft_get_application`: Get a candidate application. Get one application of a candidate (one candidate for one job), with its stage, evaluation and answers.
- `talentlyft_list_pipelines`: List pipelines. List the hiring pipelines (the stage sets that jobs use).
- `talentlyft_list_departments`: List departments. List the departments of the company.
- `talentlyft_list_members`: List members. List the team members of the company (recruiters and managers), with their ids. Use a member id as the author of a note or a stage move.
- `talentlyft_list_rejection_reasons`: List rejection reasons. List the rejection reasons that the company uses when it disqualifies a candidate.
- `talentlyft_list_events`: List events. List calendar events (interviews and meetings), filterable by date range, job, candidate, or member.

### Changes data (2)

- `talentlyft_add_candidate_note`: Add a note to a candidate. Write a note on a candidate's timeline, as the given team member. The note is visible to the team. Each call creates a new note.
- `talentlyft_move_application_to_stage`: Move an application to a stage. Move one candidate application to another hiring stage of its job, as the given team member. TalentLyft may send the candidate or the team the usual stage notifications.

### Your UsefulAPI plan (4)

- `talentlyft_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `talentlyft_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TalentLyft tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `talentlyft_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TalentLyft (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `talentlyft_cancel_subscription`: Cancel the paid plan. Cancel every paid TalentLyft subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run talentlyft\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TalentLyft in Claude or ChatGPT?

See open jobs and their hiring stages. Review candidates who applied to a job. Review interviews on the calendar. Add a note to a candidate's timeline. Move an application to another stage. See [what you can do](https://usefulapi.io/talentlyft/#uses) for the details.

### Is this an official TalentLyft product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TalentLyft. The server calls the TalentLyft API with your own TalentLyft access, so it sees only the data that your account can see.

### How do I connect TalentLyft to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TalentLyft by UsefulAPI** and the URL `https://talentlyft.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TalentLyft Access token**. Then turn on **TalentLyft by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http talentlyft https://talentlyft.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/talentlyft/#connect).

### How do I connect TalentLyft to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TalentLyft by UsefulAPI** and the URL `https://talentlyft.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TalentLyft Access token**. Then install **TalentLyft by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TalentLyft MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TalentLyft Access token**. See [Before you connect](https://usefulapi.io/talentlyft/#setup) for where to find it.

### Do I put my TalentLyft key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TalentLyft Access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TalentLyft credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TalentLyft API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TalentLyft.

### Can the AI change my TalentLyft data?

Yes, if you approve it. 2 of the 14 TalentLyft tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`talentlyft_usage_status` is free). They do not change the limits of the TalentLyft API, which still apply. Each subscription covers this TalentLyft server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `talentlyft_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `talentlyft_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `talentlyft_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TalentLyft tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `talentlyft_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TalentLyft MCP server page](https://usefulapi.io/talentlyft/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
