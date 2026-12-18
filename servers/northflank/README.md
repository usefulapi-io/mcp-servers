# Northflank MCP server

> Inspect and control your Northflank projects, services, jobs, and builds from your AI assistant. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Northflank).

- Server URL: https://northflank.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/northflank/

## Connect Northflank to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Northflank by UsefulAPI, URL https://northflank.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Northflank%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnorthflank.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http northflank https://northflank.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install northflank@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Northflank by UsefulAPI' https://northflank.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add northflank --url https://northflank.usefulapi.io/mcp`, then `codex mcp login northflank`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Northflank by UsefulAPI, URL https://northflank.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Northflank by UsefulAPI, URL https://northflank.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://northflank.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Northflank API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Northflank → **account/team settings → API tokens**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Create a service from my connected GitHub repository with a Dockerfile, HTTP health check and inherited environment secrets.
- List my services and show which ones are paused.
- Show how much processor power and memory the worker service used in the last hour.
- Show the worker service's build history, including branches and results.
- Scale the worker service to 2 instances.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Northflank server only.

## Tools (28)

### Read only (15)

- `northflank_list_repositories`: List connected GitHub repositories. List GitHub repositories accessible through Northflank's linked GitHub accounts, with repository URLs and account logins for northflank\_create\_combined\_service. Does not connect a new GitHub account.
- `northflank_list_plans`: List deployment plans. List Northflank deployment plan IDs, CPU, RAM and vendor prices. Choose an explicit deploymentPlan for northflank\_create\_combined\_service; these are Northflank infrastructure charges, separate from UsefulAPI.
- `northflank_list_projects`: List projects. List projects for the authenticated token (or a specific team). Good first call to discover project ids. GET /v1/projects (team: GET /v1/teams/{teamId}/projects).
- `northflank_get_project`: Get project. Get details of a single project, including region, cluster and associated services/jobs/addons.
- `northflank_list_services`: List services. List services in a project (build / deployment / combined) with their build+deployment status.
- `northflank_get_service`: Get service. Get details and current status of a single service.
- `northflank_list_jobs`: List jobs. List jobs (manual / cron) in a project.
- `northflank_get_job`: Get job. Get details of a single job, including build/deploy config and cron schedule.
- `northflank_list_addons`: List addons. List addons (managed databases / services) in a project with their status.
- `northflank_get_addon`: Get addon. Get details and status of a single addon.
- `northflank_list_service_builds`: List service builds. List a build service's build runs / history (branch, sha, status, timestamps).
- `northflank_get_service_metrics`: Get service metrics. Get CPU / memory metrics for a service's containers. GET /v1/projects/{projectId}/services/{serviceId}/metrics. Use queryType=single (default) for a current snapshot or queryType=range with duration/startTime/endTime.
- `northflank_list_secret_groups`: List secret groups. List a project's secret groups — METADATA ONLY (id, name, type, priority, restrictions). Does NOT return secret values.
- `northflank_list_domains`: List domains. List custom domains for the account (or a team), with verification status. GET /v1/domains (team: GET /v1/teams/{teamId}/domains).
- `northflank_list_addon_types`: List addon types. List the managed addon type IDs (for example postgresql) that northflank\_create\_addon accepts.

### Changes data (9)

- `northflank_create_combined_service`: Create GitHub build and deployment service (incurs charges). MUTATING: create a combined service that builds a connected GitHub repository and deploys it. May incur Northflank build/compute charges and expose the selected HTTP port publicly. Confirm the repository, branch, plan, port and inherited-secret access with the user, then pass confirm=true. Supply absolute Dockerfile/context paths. environmentSecretReferences maps runtime variable names to existing inherited variable NAMES (for example DATABASE\_URL: DB\_CONNECTION becomes ${DB\_CONNECTION}); never supply secret values. Secret groups must already apply to this service through project scope, existing tags or stageId. This tool does not change secret-group restrictions. A successful creation is not proof of a successful build or healthy deployment: inspect the service and build history. Never blindly retry an uncertain creation; list services first.
- `northflank_trigger_service_build`: Trigger service build (mutates infra). MUTATING: start a new build for a build/combined service. With an empty body it builds the latest commit on the linked branch; optionally target a branch, a specific commit sha, or a pull request.
- `northflank_restart_service`: Restart service (mutates infra). MUTATING: restart all running containers of a service.
- `northflank_scale_service`: Scale service (mutates infra). MUTATING: set the number of running instances (replicas) for a service.
- `northflank_pause_service`: Pause service (mutates infra). MUTATING: pause a service, scaling it to zero running instances.
- `northflank_resume_service`: Resume service (mutates infra). MUTATING: resume a paused service. Optionally set the instance count and CI/CD/autoscaling state to restore.
- `northflank_run_job`: Run job (incurs charges). WRITE: start a new run of an existing job now. Compute charges may apply. Ask the user before running, then pass confirm=true. A run is not idempotent: never retry an uncertain run automatically; check the job's runs in Northflank first.
- `northflank_create_job`: Create job from GitHub (incurs charges). WRITE: create a manual job, or a cron job when cronSchedule is set, that builds a connected GitHub repository with a Dockerfile. Compute charges apply; a cron job runs on its schedule. Ask the user before creating, then pass confirm=true. Use a repository from northflank\_list\_repositories and a plan from northflank\_list\_plans. cronTimeZone defaults to UTC; concurrencyPolicy defaults to forbid. Never resubmit this create call; if the outcome is unknown, check northflank\_list\_jobs with the same teamId.
- `northflank_create_addon`: Create managed addon (incurs charges). WRITE: create a managed addon such as a database. The type comes from northflank\_list\_addon\_types. Plan, storage and replicas are charged. storage (MB) is needed for types with persistent storage. Ask the user before creating, then pass confirm=true. Never resubmit this create call; if the outcome is unknown, check northflank\_list\_addons with the same teamId.

### Your UsefulAPI plan (4)

- `northflank_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `northflank_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Northflank tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `northflank_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Northflank (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `northflank_cancel_subscription`: Cancel the paid plan. Cancel every paid Northflank subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run northflank\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Northflank in Claude or ChatGPT?

Deploy a connected GitHub repository. List our projects and services and see which are paused. Check the CPU and memory use of a service. Review the build history of a service. Start a build for a service. Scale, restart, pause or resume a service. See [what you can do](https://usefulapi.io/northflank/#uses) for the details.

### Is this an official Northflank product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Northflank. The server calls the Northflank API with your own Northflank access, so it sees only the data that your account can see.

### How do I connect Northflank to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Northflank by UsefulAPI** and the URL `https://northflank.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Northflank API token**. Then turn on **Northflank by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http northflank https://northflank.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/northflank/#connect).

### How do I connect Northflank to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Northflank by UsefulAPI** and the URL `https://northflank.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Northflank API token**. Then install **Northflank by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Northflank MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Northflank API token**. See [Before you connect](https://usefulapi.io/northflank/#setup) for where to find it.

### Do I put my Northflank key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Northflank API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Northflank credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Northflank API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Northflank.

### Can the AI change my Northflank data?

Yes, if you approve it. 9 of the 24 Northflank tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`northflank_usage_status` is free). They do not change the limits of the Northflank API, which still apply. Each subscription covers this Northflank server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `northflank_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `northflank_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `northflank_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Northflank tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `northflank_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Northflank MCP server page](https://usefulapi.io/northflank/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
