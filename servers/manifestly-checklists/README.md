# Manifestly MCP server

> Read workflows, runs and tasks, start runs, complete tasks and add comments in Manifestly. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Manifestly).

- Server URL: https://manifestly-checklists.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/manifestly-checklists/

## Connect Manifestly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Manifestly by UsefulAPI, URL https://manifestly-checklists.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Manifestly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmanifestly-checklists.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http manifestly-checklists https://manifestly-checklists.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install manifestly-checklists@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Manifestly by UsefulAPI' https://manifestly-checklists.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add manifestly-checklists --url https://manifestly-checklists.usefulapi.io/mcp`, then `codex mcp login manifestly-checklists`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Manifestly by UsefulAPI, URL https://manifestly-checklists.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Manifestly by UsefulAPI, URL https://manifestly-checklists.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://manifestly-checklists.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Manifestly AI agent API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

AI Agents is a Manifestly beta that Manifestly support turns on for your account. Then an account admin adds an agent under **Settings → Users → AI agents** (or a department's AI Agents tab) with a name, department, role and webhook URL (Manifestly sends the agent's work notices there; this server does not need them), and Manifestly issues the agent its own API key. Copy it right away: Manifestly shows the full key only once (you can rotate it later). The agent can do only what its role and department allow. Manifestly's API policy requires every AI agent action to be attributed to a specific user, so use an agent key, not an integration key from Settings → Integrations. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which runs of our onboarding workflow are still open, and who is assigned to each open task?
- Show the tasks due this week that are assigned to me.
- Start a new run of the month-end close workflow and set it due on the last day of the month.
- Add a comment to the signature step of run 1234 saying the contract was sent.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Manifestly server only.

## Tools (23)

### Read only (16)

- `manifestlychecklists_whoami`: Show the connected account. Show which Manifestly user or key is connected, and the account name and id. Good first call to check the key works.
- `manifestlychecklists_list_workflows`: List workflows. List workflows (reusable checklists or process templates) with step counts, department and tags.
- `manifestlychecklists_get_workflow`: Get a workflow. Get one workflow with its roles, tags, duration settings and steps.
- `manifestlychecklists_list_workflow_steps`: List workflow steps. List the steps (tasks) of one workflow, with their order, kind and data settings.
- `manifestlychecklists_list_runs`: List runs. List runs (live executions of workflows) that the key can see, with state, due date and progress.
- `manifestlychecklists_get_run`: Get a run. Get one run with its state, due date, participants, progress and first steps.
- `manifestlychecklists_get_run_summary`: Get a run summary. Get a summary of one run: sections, overall progress and kind, in a compact form.
- `manifestlychecklists_list_run_steps`: List run steps. List the tasks of one run with their outcome (completed, skipped or not completed), assignee and due date.
- `manifestlychecklists_get_run_step`: Get a run step. Get one task of a run: title, outcome, assignment, data and the actions the key may take.
- `manifestlychecklists_list_run_step_comments`: List run step comments. List the comments on one task of a run.
- `manifestlychecklists_list_assignments`: List assignments. List the tasks assigned to the connected user, across runs, with due dates and state.
- `manifestlychecklists_list_users`: List users. List users visible to the key, with their type (User or AiAgent) and memberships.
- `manifestlychecklists_list_departments`: List departments. List departments (teams) visible to the key.
- `manifestlychecklists_list_roles`: List roles. List roles that workflow steps can be assigned to, with their members.
- `manifestlychecklists_list_data_tables`: List data tables. List data tables (shared lookup tables used by workflow steps) with row and column counts.
- `manifestlychecklists_list_data_table_rows`: List data table rows. List the rows of one data table.

### Changes data (3)

- `manifestlychecklists_create_run`: Start a new run. Start a new run of a workflow. This creates a live run that people are assigned to. Pass idempotency\_key when you may retry.
- `manifestlychecklists_change_run_step_state`: Complete, reopen or start a run step. Change the state of one task of a run: complete, uncomplete (reopen) or start it. Completing a task that is already complete returns an error.
- `manifestlychecklists_add_run_step_comment`: Add a comment to a run step. Add a comment to one task of a run. Visible to everyone who can see the run.

### Your UsefulAPI plan (4)

- `manifestlychecklists_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `manifestlychecklists_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Manifestly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `manifestlychecklists_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Manifestly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `manifestlychecklists_cancel_subscription`: Cancel the paid plan. Cancel every paid Manifestly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run manifestlychecklists\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Manifestly in Claude or ChatGPT?

Follow the open runs and their unfinished tasks. Check the tasks assigned to the connected user. Review the progress of a run. Check a workflow before you start a run. Start a run and add context for the team. Complete or reopen a task in a run. See [what you can do](https://usefulapi.io/manifestly-checklists/#uses) for the details.

### Is this an official Manifestly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Manifestly. The server calls the Manifestly API with your own Manifestly access, so it sees only the data that your account can see.

### How do I connect Manifestly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Manifestly by UsefulAPI** and the URL `https://manifestly-checklists.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Manifestly AI agent API key**. Then turn on **Manifestly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http manifestly-checklists https://manifestly-checklists.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/manifestly-checklists/#connect).

### How do I connect Manifestly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Manifestly by UsefulAPI** and the URL `https://manifestly-checklists.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Manifestly AI agent API key**. Then install **Manifestly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Manifestly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Manifestly AI agent API key**. See [Before you connect](https://usefulapi.io/manifestly-checklists/#setup) for where to find it.

### Do I put my Manifestly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Manifestly AI agent API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Manifestly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Manifestly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Manifestly.

### Can the AI change my Manifestly data?

Yes, if you approve it. 3 of the 19 Manifestly tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`manifestlychecklists_usage_status` is free). They do not change the limits of the Manifestly API, which still apply. Each subscription covers this Manifestly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `manifestlychecklists_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `manifestlychecklists_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `manifestlychecklists_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Manifestly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `manifestlychecklists_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Manifestly MCP server page](https://usefulapi.io/manifestly-checklists/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
