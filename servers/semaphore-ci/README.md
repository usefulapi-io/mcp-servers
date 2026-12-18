# Semaphore CI MCP server

> Read pipelines, job logs, agents and flaky tests; rebuild, stop or terminate runs in Semaphore CI. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Semaphore CI).

- Server URL: https://semaphore-ci.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/semaphore-ci/

## Connect Semaphore CI to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Semaphore CI by UsefulAPI, URL https://semaphore-ci.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Semaphore%20CI%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsemaphore-ci.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http semaphore-ci https://semaphore-ci.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install semaphore-ci@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Semaphore CI by UsefulAPI' https://semaphore-ci.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add semaphore-ci --url https://semaphore-ci.usefulapi.io/mcp`, then `codex mcp login semaphore-ci`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Semaphore CI by UsefulAPI, URL https://semaphore-ci.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Semaphore CI by UsefulAPI, URL https://semaphore-ci.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://semaphore-ci.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Semaphore organization name** and **Semaphore personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The organization name is the "acme" part of acme.semaphoreci.com. Create the token in Semaphore → **Account settings → API token**. The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Why did the last pipeline on main fail? Show me the log of the failed job.
- Which of our self-hosted agents are running right now?
- Show the deployment history of our production target for the last month.
- Which tests have been flaky on main with a pass rate under 80%?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Semaphore CI server only.

## Tools (35)

### Read only (28)

- `semaphore_get_pipeline`: Get a pipeline. Get one pipeline: its state, result, branch, blocks and jobs. Set detailed=true only when you need full block and job detail (costly).
- `semaphore_list_pipelines`: List pipelines. List pipelines for a project or a workflow, newest first, with filters by branch, creation and finish time. Give project\_id or wf\_id.
- `semaphore_list_plumber_workflows`: List workflows. List workflows (runs started by a commit, branch or pull request) for a project.
- `semaphore_get_plumber_workflow`: Get a workflow. Get one workflow run by id: its commit, branch, trigger and pipeline list.
- `semaphore_list_promotions`: List promotions. List the promotions (manual or automatic deployment steps) of one pipeline.
- `semaphore_get_job`: Get a job. Get one job: its name, state, result, machine type and timing.
- `semaphore_get_job_logs`: Get job logs. Get the log events of one job (command output, timestamps, exit codes). Use it to explain a failed job.
- `semaphore_list_agents`: List agents. List running agents (cloud and self-hosted), optionally for one agent type. Use the cursor from the response for the next page.
- `semaphore_get_agent`: Get an agent. Get one agent by name: its state, agent type, version and current job.
- `semaphore_list_self_hosted_agent_types`: List self-hosted agent types. List the self-hosted agent types of the organization and their settings.
- `semaphore_get_self_hosted_agent_type`: Get a self-hosted agent type. Get one self-hosted agent type and its settings.
- `semaphore_list_members`: List organization members. List organization members: users by default, or service accounts or groups with member\_type. Paginated.
- `semaphore_list_project_members`: List project members. List the members and their project roles for one project.
- `semaphore_list_roles`: List roles. List the organization and project roles and the permissions each role grants.
- `semaphore_get_role`: Get a role. Get one role and its permissions.
- `semaphore_list_permissions`: List permissions. List the permissions available at organization or project scope.
- `semaphore_list_groups`: List groups. List the groups of the organization and their members. Paginated.
- `semaphore_list_service_accounts`: List service accounts. List the service accounts of the organization (names and state, never tokens).
- `semaphore_list_deployment_targets`: List deployment targets. List the deployment targets of one project (for example production or staging).
- `semaphore_get_deployment_target`: Get a deployment target. Get one deployment target: its rules, active state and environment variable names.
- `semaphore_get_deployment_target_history`: Get deployment history. Get the deployment history of one target: who deployed what, from which git reference and when. Use the cursor fields to page.
- `semaphore_get_pre_flight_checks`: Get pre-flight checks. Get the pre-flight checks (setup commands run before each job) of a project, or of the organization when project\_id is omitted.
- `semaphore_list_artifacts`: List artifacts. List the artifact files and folders under a project, workflow or job scope. Lists only; it returns no download link.
- `semaphore_list_flaky_tests`: List flaky tests. List the flaky tests of a project: tests whose pass rate is below a threshold on a branch.
- `semaphore_get_flaky_test`: Get a flaky test. Get one flaky test record: its pass rate and history.
- `semaphore_get_performance_insights`: Get pipeline performance. Get the run time of one pipeline file over time (per day or per range).
- `semaphore_get_reliability_insights`: Get pipeline reliability. Get the pass rate of one pipeline file over time. Stopped pipelines are excluded.
- `semaphore_get_frequency_insights`: Get pipeline frequency. Get how often one pipeline file ran over time.

### Changes data (3)

- `semaphore_partial_rebuild_pipeline`: Rebuild failed pipeline jobs. Start a partial rebuild of a pipeline: only failed and blocked parts run again. It uses machine time. Reuse the same request\_token to retry safely.
- `semaphore_stop_job`: Stop a job. Stop one running job. The job ends with a stopped result and cannot resume.
- `semaphore_terminate_workflow`: Terminate a workflow. Terminate one workflow run: all its pipelines stop. It cannot resume.

### Your UsefulAPI plan (4)

- `semaphore_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `semaphore_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Semaphore CI tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `semaphore_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Semaphore CI (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `semaphore_cancel_subscription`: Cancel the paid plan. Cancel every paid Semaphore CI subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run semaphore\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Semaphore CI in Claude or ChatGPT?

Find out why a job failed. Browse the pipelines and workflows of a project. Track flaky tests and pipeline reliability. Check running agents and deployment history. Rebuild failed parts or stop a running job. See [what you can do](https://usefulapi.io/semaphore-ci/#uses) for the details.

### Is this an official Semaphore CI product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Semaphore CI. The server calls the Semaphore CI API with your own Semaphore CI access, so it sees only the data that your account can see.

### How do I connect Semaphore CI to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Semaphore CI by UsefulAPI** and the URL `https://semaphore-ci.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Semaphore organization name** and **Semaphore personal API token**. Then turn on **Semaphore CI by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http semaphore-ci https://semaphore-ci.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/semaphore-ci/#connect).

### How do I connect Semaphore CI to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Semaphore CI by UsefulAPI** and the URL `https://semaphore-ci.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Semaphore organization name** and **Semaphore personal API token**. Then install **Semaphore CI by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Semaphore CI MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Semaphore organization name** and **Semaphore personal API token**. See [Before you connect](https://usefulapi.io/semaphore-ci/#setup) for where to find them.

### Do I put my Semaphore CI key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Semaphore organization name** and **Semaphore personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Semaphore CI credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Semaphore CI API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Semaphore CI.

### Can the AI change my Semaphore CI data?

Yes, if you approve it. 3 of the 31 Semaphore CI tools can create or change data. The other 28 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`semaphore_usage_status` is free). They do not change the limits of the Semaphore CI API, which still apply. Each subscription covers this Semaphore CI server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `semaphore_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `semaphore_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `semaphore_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Semaphore CI tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `semaphore_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Semaphore CI MCP server page](https://usefulapi.io/semaphore-ci/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
