# Trigger.dev MCP server

> Debug background jobs — runs, traces, spans, schedules, queues and deployments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Trigger.dev).

- Server URL: https://trigger-dev.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/trigger-dev/

## Connect Trigger.dev to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Trigger.dev by UsefulAPI, URL https://trigger-dev.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Trigger.dev%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftrigger-dev.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http trigger-dev https://trigger-dev.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install trigger-dev@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Trigger.dev by UsefulAPI' https://trigger-dev.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add trigger-dev --url https://trigger-dev.usefulapi.io/mcp`, then `codex mcp login trigger-dev`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Trigger.dev by UsefulAPI, URL https://trigger-dev.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Trigger.dev by UsefulAPI, URL https://trigger-dev.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://trigger-dev.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trigger.dev secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Copy it from your Trigger.dev project's **API keys** page. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which task runs failed in the last 24 hours?
- Show the trace of our latest failed run to see where it broke.
- What cron schedules do we have and when do they run next?
- Pause the schedule for the nightly report task.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Trigger.dev server only.

## Tools (26)

### Read only (15)

- `trigger_list_runs`: List runs. List task runs, filtered by status, task, tag, queue, schedule or a time window. This is the main read for 'what ran, and what failed?'.
- `trigger_get_run`: Get one run. Fetch a single run's outcome — its status, output, error and attempts.
- `trigger_get_run_trace`: Get a run's trace. Fetch the full execution trace of a run — every span, with timings and nesting. The tool for 'where did this run spend its time, and where did it break?'.
- `trigger_get_run_span`: Get one span of a run. Fetch a single span from a run's trace, with its own logs and attributes.
- `trigger_list_run_events`: List a run's events. List the lifecycle events of one run — queued, dequeued, started, retried, completed.
- `trigger_get_run_metadata`: Get a run's metadata. Fetch the mutable metadata a run has written about itself — progress, checkpoints and custom state.
- `trigger_get_batch_results`: Get a batch's results. Fetch the outcome of every run in a batch.
- `trigger_list_schedules`: List schedules. List the cron schedules configured for tasks, with their next run times.
- `trigger_get_schedule`: Get one schedule. Fetch a single schedule with its cron expression, timezone and active state.
- `trigger_list_queues`: List queues. List task queues with their concurrency limits and current depth — where you look when work is backing up.
- `trigger_get_queue`: Get one queue. Fetch a single queue's concurrency limit, running count and queued count.
- `trigger_get_current_deployment`: Get the current deployment. Fetch the deployment currently serving the key's environment — its version, git ref and status.
- `trigger_list_env_vars`: List environment variables. List the environment variables configured for a project environment. Values may be redacted depending on the key's permissions. READ ONLY — this server exposes no env-var writes.
- `trigger_list_waitpoint_tokens`: List waitpoint tokens. List outstanding waitpoint tokens — runs paused waiting for an external signal.
- `trigger_list_bulk_actions`: List bulk actions. List bulk replay and cancel operations and their progress.

### Changes data (7)

- `trigger_cancel_run`: Cancel a run. Cancel an in-flight run. Note this is the one endpoint on API v2, not v1.
- `trigger_replay_run`: Replay a run. Re-run one specific past run with the same payload. This EXECUTES your production task again — the same side effects it had the first time.
- `trigger_reschedule_run`: Reschedule a delayed run. Change when a delayed run will execute. Only applies to runs that have not started.
- `trigger_add_run_tags`: Add tags to a run. Attach tags to a run so you can filter for it later. Additive and safe.
- `trigger_activate_schedule`: Activate a schedule. Resume a paused schedule so it fires again.
- `trigger_deactivate_schedule`: Deactivate a schedule. Pause a schedule so it stops firing. The usual first move when a scheduled task is misbehaving.
- `trigger_pause_queue`: Pause or resume a queue. Pause a queue so its runs stop being dequeued, or resume it. The containment move when a task is failing in a loop.

### Your UsefulAPI plan (4)

- `trigger_dev_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `trigger_dev_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Trigger.dev tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `trigger_dev_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Trigger.dev (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `trigger_dev_cancel_subscription`: Cancel the paid plan. Cancel every paid Trigger.dev subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run trigger\_dev\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Trigger.dev in Claude or ChatGPT?

Find failed runs and read their errors. Find where a run spent its time or broke. Check queues that are backing up. Review cron schedules and their next runs. Pause or resume a schedule or a queue. Cancel, replay, reschedule or tag a run. See [what you can do](https://usefulapi.io/trigger-dev/#uses) for the details.

### Is this an official Trigger.dev product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Trigger.dev. The server calls the Trigger.dev API with your own Trigger.dev access, so it sees only the data that your account can see.

### How do I connect Trigger.dev to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Trigger.dev by UsefulAPI** and the URL `https://trigger-dev.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Trigger.dev secret key**. Then turn on **Trigger.dev by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http trigger-dev https://trigger-dev.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/trigger-dev/#connect).

### How do I connect Trigger.dev to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Trigger.dev by UsefulAPI** and the URL `https://trigger-dev.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Trigger.dev secret key**. Then install **Trigger.dev by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Trigger.dev MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Trigger.dev secret key**. See [Before you connect](https://usefulapi.io/trigger-dev/#setup) for where to find it.

### Do I put my Trigger.dev key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trigger.dev secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Trigger.dev credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Trigger.dev API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Trigger.dev.

### Can the AI change my Trigger.dev data?

Yes, if you approve it. 7 of the 22 Trigger.dev tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`trigger_dev_usage_status` is free). They do not change the limits of the Trigger.dev API, which still apply. Each subscription covers this Trigger.dev server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `trigger_dev_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `trigger_dev_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `trigger_dev_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Trigger.dev tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `trigger_dev_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Trigger.dev MCP server page](https://usefulapi.io/trigger-dev/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
