# Workable MCP server

> Read jobs, candidates and interviews; comment on and move candidates in Workable. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Workable).

- Server URL: https://workable.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/workable/

## Connect Workable to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Workable by UsefulAPI, URL https://workable.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Workable%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fworkable.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http workable https://workable.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install workable@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Workable by UsefulAPI' https://workable.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add workable --url https://workable.usefulapi.io/mcp`, then `codex mcp login workable`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Workable by UsefulAPI, URL https://workable.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Workable by UsefulAPI, URL https://workable.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://workable.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workable account subdomain** and **Workable API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Workable → **Integrations** (an admin account). Give it only the scopes you need; read scopes such as **r_jobs** and **r_candidates** cover most tools. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which candidates are in the interview stage for our open engineering roles?
- Show me all scheduled interviews for this week and who is on each one.
- Add a comment to Jane Doe's candidate record that the reference check is done.
- Move candidate 1234 to the offer stage for the Senior Analyst job.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Workable server only.

## Tools (18)

### Read only (12)

- `workable_list_accounts`: List accounts. List the Workable accounts this API token can access, with the subdomain and name. Good first call to confirm the connection.
- `workable_list_stages`: List pipeline stages. List the account's recruitment pipeline stages (slug, name, kind). Use the slugs as stage filters and as target\_stage in workable\_move\_candidate.
- `workable_list_disqualification_reasons`: List disqualification reasons. List the account's disqualification reasons. Read-only reference data.
- `workable_list_members`: List team members. List the account's hiring team members (id, name, email, roles, status). Use a member id as member\_id when writing a comment or moving a candidate.
- `workable_list_jobs`: List jobs. List the account's jobs (shortcode, title, state, created and updated times). Filter by state or by time.
- `workable_get_job`: Get a job. Get one job by its shortcode, with its full details.
- `workable_list_job_stages`: List a job's stages. List the recruitment pipeline stages of one job, in order.
- `workable_list_recruiters`: List external recruiters. List the account's external recruiters, optionally for one job. Read-only.
- `workable_list_candidates`: List candidates. List candidates, optionally for one job, one stage or one email address. Returns name, stage, job and time fields.
- `workable_get_candidate`: Get a candidate. Get one candidate by id: profile, job, stage, tags, disqualification state and source.
- `workable_list_candidate_activities`: List a candidate's activity. List the activity stream of one candidate (stage moves, comments, ratings, emails).
- `workable_list_events`: List scheduled events. List scheduled calls, interviews and meetings, with their start and end times and the candidate and job.

### Changes data (2)

- `workable_add_candidate_comment`: Add a comment to a candidate. WRITE: post a comment on a candidate's timeline, as the given team member. Visible to the hiring team.
- `workable_move_candidate`: Move a candidate to a stage. WRITE: move a candidate to another pipeline stage, as the given team member. Moving to a hired stage is refused: hiring stays in Workable. Moving to the same stage again changes nothing.

### Your UsefulAPI plan (4)

- `workable_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `workable_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Workable tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `workable_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Workable (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `workable_cancel_subscription`: Cancel the paid plan. Cancel every paid Workable subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run workable\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Workable in Claude or ChatGPT?

See who is in each pipeline stage. Review scheduled interviews. Read a candidate's full history. Post a comment as a team member. Move a candidate to another stage. See [what you can do](https://usefulapi.io/workable/#uses) for the details.

### Is this an official Workable product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Workable. The server calls the Workable API with your own Workable access, so it sees only the data that your account can see.

### How do I connect Workable to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Workable by UsefulAPI** and the URL `https://workable.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Workable account subdomain** and **Workable API access token**. Then turn on **Workable by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http workable https://workable.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/workable/#connect).

### How do I connect Workable to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Workable by UsefulAPI** and the URL `https://workable.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Workable account subdomain** and **Workable API access token**. Then install **Workable by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Workable MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Workable account subdomain** and **Workable API access token**. See [Before you connect](https://usefulapi.io/workable/#setup) for where to find them.

### Do I put my Workable key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workable account subdomain** and **Workable API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Workable credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Workable API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Workable.

### Can the AI change my Workable data?

Yes, if you approve it. 2 of the 14 Workable tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`workable_usage_status` is free). They do not change the limits of the Workable API, which still apply. Each subscription covers this Workable server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `workable_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `workable_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `workable_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Workable tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `workable_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Workable MCP server page](https://usefulapi.io/workable/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
