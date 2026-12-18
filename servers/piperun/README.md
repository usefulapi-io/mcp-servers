# PipeRun MCP server

> Read deals, people, companies and activities; create records and update deals in PipeRun. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PipeRun).

- Server URL: https://piperun.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/piperun/

## Connect PipeRun to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PipeRun by UsefulAPI, URL https://piperun.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PipeRun%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpiperun.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http piperun https://piperun.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install piperun@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PipeRun by UsefulAPI' https://piperun.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add piperun --url https://piperun.usefulapi.io/mcp`, then `codex mcp login piperun`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PipeRun by UsefulAPI, URL https://piperun.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PipeRun by UsefulAPI, URL https://piperun.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://piperun.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PipeRun API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Open your user area in PipeRun (left side, under your photo) and copy your API token. The token gives this MCP server the same access as your PipeRun user, so keep it private.

## Example requests

- Which deals in our sales pipeline have had no activity for more than five days?
- Show the open deals owned by Carla and their total value.
- Create a follow-up call for the deal with Acme tomorrow at 10:00.
- Move the Globex deal to the proposal stage.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PipeRun server only.

## Tools (24)

### Read only (14)

- `piperun_list_deals`: List deals. List deals (oportunidades) with filters for pipeline, stage, person, company, owner, title and last update date. Returns one page and meta.cursor.next.
- `piperun_get_deal`: Get a deal. Get one deal (oportunidade) by id, with its pipeline, stage, owner and value.
- `piperun_list_persons`: List persons. List people (pessoas, contacts) with filters for name, company, job title and last update date. Returns one page and meta.cursor.next.
- `piperun_get_person`: Get a person. Get one person (pessoa) by id.
- `piperun_list_companies`: List companies. List companies (empresas) with filters for name, CNPJ, segment, manager and last update date.
- `piperun_get_company`: Get a company. Get one company (empresa) by id.
- `piperun_list_activities`: List activities. List activities (atividades: tasks, calls, meetings) with filters for deal, owner, status and start date. Status: 0 open, 2 done, 4 no-show.
- `piperun_get_activity`: Get an activity. Get one activity (atividade) by id.
- `piperun_list_pipelines`: List pipelines. List pipelines (funis) of the account. Use the ids in deal tools.
- `piperun_list_stages`: List stages. List the stages (etapas de funil) of the account, optionally of one pipeline.
- `piperun_list_items`: List items. List products, services and recurring items (itens) with name, category and reference code.
- `piperun_list_notes`: List notes. List notes (notas) written on a deal, company or person.
- `piperun_list_users`: List users. List users (usuários) of the account, for example to find an owner id.
- `piperun_get_user`: Get a user. Get one user (usuário) by id.

### Changes data (6)

- `piperun_create_deal`: Create a deal. Create a deal (oportunidade) in a pipeline stage. Creates a new record in the CRM.
- `piperun_update_deal`: Update a deal. Change fields of one deal (oportunidade): move it to another stage, rename it, change its value, owner, person, company or temperature. Only the fields you send change.
- `piperun_create_person`: Create a person. Create a person (pessoa, contact) with optional company and contact lists. Creates a new record.
- `piperun_update_person`: Update a person. Change the name, company or job title of one person (pessoa). Only the fields you send change.
- `piperun_create_company`: Create a company. Create a company (empresa). Creates a new record.
- `piperun_create_activity`: Create an activity. Create an activity (task, call or meeting) for a user, optionally linked to a deal. Status: 0 open, 2 done, 4 no-show. Creates a new record.

### Your UsefulAPI plan (4)

- `piperun_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `piperun_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PipeRun tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `piperun_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PipeRun (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `piperun_cancel_subscription`: Cancel the paid plan. Cancel every paid PipeRun subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run piperun\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PipeRun in Claude or ChatGPT?

Find deals that have gone quiet. Plan a follow-up call for a deal. Move a deal to another stage. Add a new company, contact and deal. Read the notes on a deal. See [what you can do](https://usefulapi.io/piperun/#uses) for the details.

### Is this an official PipeRun product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PipeRun. The server calls the PipeRun API with your own PipeRun access, so it sees only the data that your account can see.

### How do I connect PipeRun to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PipeRun by UsefulAPI** and the URL `https://piperun.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PipeRun API token**. Then turn on **PipeRun by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http piperun https://piperun.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/piperun/#connect).

### How do I connect PipeRun to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PipeRun by UsefulAPI** and the URL `https://piperun.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PipeRun API token**. Then install **PipeRun by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PipeRun MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PipeRun API token**. See [Before you connect](https://usefulapi.io/piperun/#setup) for where to find it.

### Do I put my PipeRun key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PipeRun API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PipeRun credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PipeRun API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PipeRun.

### Can the AI change my PipeRun data?

Yes, if you approve it. 6 of the 20 PipeRun tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`piperun_usage_status` is free). They do not change the limits of the PipeRun API, which still apply. Each subscription covers this PipeRun server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `piperun_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `piperun_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `piperun_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PipeRun tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `piperun_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PipeRun MCP server page](https://usefulapi.io/piperun/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
