# Depot MCP server

> Inspect Depot builds, CI runs, job logs and Actions runners; retry or cancel CI runs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Depot).

- Server URL: https://depot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/depot/

## Connect Depot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Depot by UsefulAPI, URL https://depot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Depot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdepot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http depot https://depot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install depot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Depot by UsefulAPI' https://depot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add depot --url https://depot.usefulapi.io/mcp`, then `codex mcp login depot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Depot by UsefulAPI, URL https://depot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Depot by UsefulAPI, URL https://depot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://depot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Depot Organization API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in the [Depot dashboard](https://depot.dev/orgs) → **Organization Settings → API Tokens**. Depot derives the organization from the token. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which CI runs failed recently and what was the diagnosis?
- How many container builds did we run this month and how many minutes did caching save?
- Show me the latest failed build steps for my main project.
- Show the failed jobs in my latest failed run and their error messages.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Depot server only.

## Tools (28)

### Read only (19)

- `depot_list_projects`: List projects. List the organization's Depot projects. A project is an isolated container-build cache (region, hardware, cache policy). Use the returned projectId with the build and registry tools. Depot: ProjectService/ListProjects.
- `depot_get_project`: Get a project. Get one Depot project — name, region, hardware size, cache policy, build timeout and autoscaling. Depot: ProjectService/GetProject.
- `depot_list_builds`: List builds for a project. List container builds in a project, newest first: status (STATUS\_RUNNING / FAILED / SUCCESS / ERROR / CANCELED), timestamps, build duration, time saved by cache, and cached vs total steps. Depot: core BuildService/ListBuilds.
- `depot_get_build`: Get a build. Get one container build's status, timestamps, duration, time saved and cached/total step counts. Depot: core BuildService/GetBuild.
- `depot_get_build_steps`: List a build's steps. List the BuildKit steps of a container build: name, digest, start/end time, cache state (CACHED / UNCACHED), any error, and whether it has logs. Find the failing step here, then pass its digest to depot\_get\_build\_step\_logs. Depot: build.v1 BuildService/GetBuildSteps.
- `depot_get_build_step_logs`: Get a build step's logs. Get the log lines (message + timestamp) of one container-build step, identified by its digest from depot\_get\_build\_steps. Depot: build.v1 BuildService/GetBuildStepLogs.
- `depot_list_registry_images`: List registry images. List the images stored in a project's Depot Registry: tag, digest, pushedAt and sizeBytes. Depot: build.v1 RegistryService/ListImages.
- `depot_get_usage`: Get organization usage. Get the organization's Depot usage over a window: container builds per project (build count, minutes saved, minutes billed), GitHub Actions jobs per repo/workflow/runner (minutes elapsed and billed), storage, and agent sandboxes. Depot: UsageService/GetUsage.
- `depot_ci_list_runs`: List Depot CI runs. List Depot CI runs, newest first. Filter by status (default: running + queued — pass \["failed"\] to find failures), repo, commit SHA prefix, trigger event, or pull request number (requires repo). Depot: CIService/ListRuns.
- `depot_ci_get_run_status`: Get a CI run's status tree. Get a Depot CI run's status with its nested workflows, jobs and attempts (ids, keys, statuses, error messages). This is how to find the workflowId / jobId / attemptId for the log, diagnosis and retry tools. Depot: CIService/GetRunStatus.
- `depot_ci_list_workflows`: List Depot CI workflows. List Depot CI workflows across runs, newest first, with per-status job counts. Filter by name/path text, repo, status, trigger, SHA prefix or PR number. Depot: CIService/ListWorkflows.
- `depot_ci_get_job`: Get a CI job. Get one Depot CI job: status, conclusion, error message, timestamps, runner config (labels, image, CPUs, memory), matrix values, parent run/workflow context, dependencies and attempt history. Depot: CIService/GetJob.
- `depot_ci_get_job_logs`: Get a CI job's logs. Get persisted log lines for a Depot CI job attempt, oldest first (step key/name, timestamp, line number, body). Pass job\_id to read the job's latest attempt, or attempt\_id for a specific one — exactly one. Pass nextPageToken back as page\_token for more lines. Depot: CIService/GetJobAttemptLogs.
- `depot_ci_get_failure_diagnosis`: Diagnose a CI failure. Get Depot's failure diagnosis for a CI run, workflow, job or attempt. For runs and workflows, identical failures are grouped by error fingerprint; for a job or attempt it is a focused diagnosis with evidence. Empty when no failure evidence is found. The best first call when a run failed. Depot: CIService/GetFailureDiagnosis.
- `depot_gha_list_jobs`: List GitHub Actions jobs on Depot runners. List GitHub Actions jobs that ran on Depot-managed runners, newest first: status, conclusion, runner label, requested CPU/memory, duration, billable time and GitHub URL. Defaults to the last 30 days (max window 90 days). Depot: GithubActionsService/ListGithubActionsJobs.
- `depot_gha_search_logs`: Search GitHub Actions logs. Search GitHub Actions log lines from Depot runners, newest match first (job, workflow, step, timestamp, body, lineId). Defaults to the last hour (max window 30 days). Filter by repository, workflow, runner label, action or compute id. Depot: GithubActionsService/SearchGithubActionsLogs.
- `depot_gha_get_analytics`: Get GitHub Actions analytics. Get time-bucketed GitHub Actions analytics for Depot runners: job counts (successful/failed/cancelled), failure rate, elapsed and billable seconds, average duration — as totals plus hourly or daily buckets. Defaults to the last 30 days (max 90). Depot: GithubActionsService/GetGithubActionsAnalytics.
- `depot_gha_list_recommendations`: List runner-size recommendations. List Depot's runner-size recommendations from job CPU and memory metrics: SIZE\_UP when average CPU or memory reaches 90%, SIZE\_DOWN when both averages stay ≤30% and peaks ≤70%, with current vs suggested size and per-minute price. Defaults to the last 30 days. Depot: GithubActionsService/ListGithubActionsRecommendations.
- `depot_cache_list_entries`: List cache entries. List Depot Cache entries of one type, optionally by key prefix: key, size in bytes, name and creation time (Depot returns no last-access time and no repository). Retention and size limits are set only in the dashboard (Organization Settings), not through the API. Depot: CacheService/ListEntries on cache.depot.dev.

### Changes data (5)

- `depot_cache_delete_entries`: Delete cache entries. WRITE — deletes cached build data; a later build rebuilds it. Delete Depot Cache entries by exact key. Without confirm it only previews: it shows which keys exist, with their size, and deletes nothing. Show the preview to the user, then call again with confirm: true. Depot: CacheService/DeleteEntry on cache.depot.dev.
- `depot_create_project`: Create a project. WRITE. Create a Depot container-build project (an isolated build cache). Idempotent by name: if an active project with the same name exists, that project is returned. Defaults: cache 50 GB / 14 days, hardware HARDWARE\_16X32 on AWS builders. Depot: ProjectService/CreateProject.
- `depot_ci_retry_job`: Retry a CI job. WRITE — starts compute. Retry one failed or cancelled Depot CI job, plus any skipped jobs that depend on it. Fails if a dependent job already started; use depot\_ci\_retry\_failed\_jobs then. Depot: CIService/RetryJob.
- `depot_ci_retry_failed_jobs`: Retry a workflow's failed jobs. WRITE — starts compute. Retry only the failed and cancelled jobs in a Depot CI workflow, plus skipped jobs that depend on them. Jobs that succeeded are left alone. Depot: CIService/RetryFailedJobs.
- `depot_ci_cancel_run`: Cancel a CI run. WRITE — stops work in progress. Cancel a queued or running Depot CI run and all of its unfinished workflows, jobs and attempts. Cancelled jobs can be retried afterwards with depot\_ci\_retry\_failed\_jobs. Depot: CIService/CancelRun.

### Your UsefulAPI plan (4)

- `depot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `depot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Depot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `depot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Depot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `depot_cancel_subscription`: Cancel the paid plan. Cancel every paid Depot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run depot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Depot in Claude or ChatGPT?

Find failed CI runs and their cause. Find the failing step of a container build. Check build usage and time saved by cache. Review GitHub Actions jobs on Depot runners. Check runner size recommendations. Retry failed CI jobs or cancel a run. See [what you can do](https://usefulapi.io/depot/#uses) for the details.

### Is this an official Depot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Depot. The server calls the Depot API with your own Depot access, so it sees only the data that your account can see.

### How do I connect Depot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Depot by UsefulAPI** and the URL `https://depot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Depot Organization API token**. Then turn on **Depot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http depot https://depot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/depot/#connect).

### How do I connect Depot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Depot by UsefulAPI** and the URL `https://depot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Depot Organization API token**. Then install **Depot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Depot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Depot Organization API token**. See [Before you connect](https://usefulapi.io/depot/#setup) for where to find it.

### Do I put my Depot key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Depot Organization API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Depot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Depot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Depot.

### Can the AI change my Depot data?

Yes, if you approve it. 5 of the 24 Depot tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`depot_usage_status` is free). They do not change the limits of the Depot API, which still apply. Each subscription covers this Depot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `depot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `depot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `depot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Depot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `depot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Depot MCP server page](https://usefulapi.io/depot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
