# Traffit MCP server

> Read candidates, jobs, stages and clients; add notes to candidates in Traffit. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Traffit).

- Server URL: https://traffit.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/traffit/

## Connect Traffit to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Traffit by UsefulAPI, URL https://traffit.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Traffit%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftraffit.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http traffit https://traffit.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install traffit@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Traffit by UsefulAPI' https://traffit.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add traffit --url https://traffit.usefulapi.io/mcp`, then `codex mcp login traffit`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Traffit by UsefulAPI, URL https://traffit.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Traffit by UsefulAPI, URL https://traffit.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://traffit.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Traffit account**, **Integration client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Traffit open **Settings → Integration with the Traffit API**, click **+ Add client**, tick the scopes you want (API V2), then **Generate Client Secret**. The client id has the form youraccount_clientname. Type the same scopes below. Your secret is used only to call the API for you and to derive a private account id; it is never shown to anyone.

## Example requests

- Which candidates applied to our open jobs in the last 7 days?
- How many candidates are in each stage of the Senior Developer job?
- Show the activity history of candidate 123 and add a note that I called them.
- List our client companies and the contact people for each.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Traffit server only.

## Tools (28)

### Read only (23)

- `traffit_list_candidates`: List candidates. List candidates in the ATS with paging, filters (e.g. created\_at, name, lastname) and sort. Returns total\_count and items. Scope: employee.
- `traffit_get_candidate`: Get a candidate. Get one candidate by id with contact data, status, files list and custom fields. Scope: employee.
- `traffit_get_candidate_tags`: Get candidate tags. List the tags of one candidate. Scope: employee.
- `traffit_get_candidate_jobs`: Get candidate jobs. List the jobs (recruitments) a candidate takes part in. Scope: employee.
- `traffit_get_candidate_activities`: Get candidate activities. List the activity history of one candidate (notes, stage moves, mails). Scope: employee.
- `traffit_get_candidate_files`: Get candidate files. List the files (file names and upload dates) of one candidate. Scope: employee.
- `traffit_get_candidate_sources`: Get candidate sources. List where one candidate came from (source records). Scope: source.
- `traffit_list_jobs`: List jobs. List jobs (recruitments) with paging, filters and sort. Scope: recruitment.
- `traffit_get_job`: Get a job. Get one job (recruitment) by id with client, responsible people, status and custom fields. Scope: recruitment.
- `traffit_list_job_candidates`: List candidates of a job. List the candidates attached to one job. Scope: recruitment.
- `traffit_list_job_states`: List job stages. List the pipeline stages (states) of one job. Scope: recruitment.
- `traffit_get_job_stage_counts`: Count candidates per stage. Count the candidates in each stage of one job. Scope: recruitment.
- `traffit_list_stage_candidates`: List candidates in a job stage. List the candidates that are now in one stage of one job. Get stage ids from traffit\_list\_job\_states. Scope: recruitment.
- `traffit_list_clients`: List clients. List client companies (CRM) with paging, filters and sort. Scope: client.
- `traffit_get_client`: Get a client. Get one client company by id. Scope: client.
- `traffit_list_contacts`: List client contacts. List contact people (crm\_persons) of client companies. Scope: crm\_person.
- `traffit_get_contact`: Get a client contact. Get one contact person by id. Scope: crm\_person.
- `traffit_list_crm_activities`: List CRM activities. List CRM activities (calls, meetings, notes on clients and contacts). Scope: crm\_activity.
- `traffit_list_users`: List users. List users of the Traffit account with their groups and permission groups. Scope: user.
- `traffit_get_user`: Get a user. Get one Traffit user by id. Scope: user.
- `traffit_list_talent_pools`: List talent pools. List talent pools (named groups of candidates). Scope: talent.
- `traffit_list_sources`: List sources. List candidate sources (job boards, referrals). Scope: source.
- `traffit_get_workflow`: Get a workflow. Get one recruitment workflow by id with its stages. Scope: dictionary.

### Changes data (1)

- `traffit_add_candidate_note`: Add a note to a candidate. WRITE: add a text note to one candidate's activity history. Each call adds a new note, so do not repeat a call that succeeded. Scope: employee.

### Your UsefulAPI plan (4)

- `traffit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `traffit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Traffit tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `traffit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Traffit (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `traffit_cancel_subscription`: Cancel the paid plan. Cancel every paid Traffit subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run traffit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Traffit in Claude or ChatGPT?

See the candidates that were added recently. Count the candidates in each stage of a job. Read the history of a candidate. Review client companies and their contacts. Record a note after a call. See [what you can do](https://usefulapi.io/traffit/#uses) for the details.

### Is this an official Traffit product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Traffit. The server calls the Traffit API with your own Traffit access, so it sees only the data that your account can see.

### How do I connect Traffit to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Traffit by UsefulAPI** and the URL `https://traffit.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Traffit account**, **Integration client id** and **Client secret**. Then turn on **Traffit by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http traffit https://traffit.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/traffit/#connect).

### How do I connect Traffit to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Traffit by UsefulAPI** and the URL `https://traffit.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Traffit account**, **Integration client id** and **Client secret**. Then install **Traffit by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Traffit MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Traffit account**, **Integration client id** and **Client secret**. See [Before you connect](https://usefulapi.io/traffit/#setup) for where to find them.

### Do I put my Traffit key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Traffit account**, **Integration client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Traffit credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Traffit API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Traffit.

### Can the AI change my Traffit data?

Yes, if you approve it. 1 of the 24 Traffit tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`traffit_usage_status` is free). They do not change the limits of the Traffit API, which still apply. Each subscription covers this Traffit server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `traffit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `traffit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `traffit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Traffit tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `traffit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Traffit MCP server page](https://usefulapi.io/traffit/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
