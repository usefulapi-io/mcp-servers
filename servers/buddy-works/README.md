# Buddy.Works MCP server

> List pipelines, runs and pull requests; start or cancel runs and open pull requests in Buddy.Works. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Buddy.Works).

- Server URL: https://buddy-works.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/buddy-works/

## Connect Buddy.Works to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Buddy.Works by UsefulAPI, URL https://buddy-works.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Buddy.Works%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbuddy-works.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http buddy-works https://buddy-works.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install buddy-works@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Buddy.Works by UsefulAPI' https://buddy-works.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add buddy-works --url https://buddy-works.usefulapi.io/mcp`, then `codex mcp login buddy-works`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Buddy.Works by UsefulAPI, URL https://buddy-works.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Buddy.Works by UsefulAPI, URL https://buddy-works.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://buddy-works.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buddy.Works region** and **Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it under your avatar (top right) → **Security** → **Personal Access Tokens** → +. Use a token with the scopes you need, for example Pipelines to start runs. The token acts as its creator, and the workspace must allow API access (it is off by default). Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which pipelines failed in the last 24 hours in my web project?
- Start a run of the production pipeline on main.
- Show me the log lines of the failed deploy step in run 42.
- Open a pull request from feature/login into main with a short description.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Buddy.Works server only.

## Tools (22)

### Read only (15)

- `buddyworks_get_user`: Get the authorized user. Return the user the Personal Access Token belongs to.
- `buddyworks_list_workspaces`: List workspaces. List the workspaces this user can access. Start here to get the workspace domain.
- `buddyworks_get_workspace`: Get a workspace. Return one workspace: name, domain, owner, SSO and public-pipeline settings.
- `buddyworks_list_members`: List workspace members. List the members of a workspace with their roles.
- `buddyworks_list_projects`: List projects. List the projects in a workspace with their status and default branch.
- `buddyworks_get_project`: Get a project. Return one project: repository URLs, default branch and pull-request settings.
- `buddyworks_list_pipelines`: List pipelines. List the pipelines of a project with their last execution status.
- `buddyworks_list_executions`: List pipeline runs. List the recent executions (runs) of one pipeline: status, branch, creator and dates. Buddy API: GET .../pipelines/{id}/executions.
- `buddyworks_get_execution`: Get a pipeline run. Return one execution: status, revisions, trigger and timing. Buddy API: GET .../pipelines/{id}/executions/{execution\_id}.
- `buddyworks_get_action_logs`: Get action log lines. Return a slice of the console output of one action in a run, for debugging a failed step. Buddy API: GET .../executions/{execution\_id}/action\_executions/{action\_execution\_id}/logs.
- `buddyworks_list_environments`: List environments. List the deployment environments of a workspace, optionally only those of one project.
- `buddyworks_get_environment`: Get an environment. Return one environment: its variables' access rules, targets and allowed pipelines.
- `buddyworks_list_branches`: List branches. List the branches of a project's repository. Buddy API: GET .../projects/{project}/repository/branches.
- `buddyworks_list_pull_requests`: List pull requests. List the pull requests of a project's repository. Buddy API: GET .../projects/{project}/repository/pulls.
- `buddyworks_get_pull_request`: Get a pull request. Return one pull request: title, branches, state, mergeability and labels. Buddy API: GET .../repository/pulls/{number}.

### Changes data (3)

- `buddyworks_run_pipeline`: Start a pipeline run. Start a new run of a pipeline on a branch. A run can deploy to live environments, so call it only when the user asks. Each call starts a new run. Buddy API: POST .../pipelines/{id}/executions.
- `buddyworks_cancel_execution`: Cancel a pipeline run. Cancel a running execution. Stops its remaining actions. Buddy API: PATCH .../executions/{execution\_id} with operation CANCEL.
- `buddyworks_create_pull_request`: Open a pull request. Open a pull request from a head branch into a base branch. Not idempotent: a second call opens another pull request. Buddy API: POST .../repository/pulls.

### Your UsefulAPI plan (4)

- `buddyworks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `buddyworks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Buddy.Works tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `buddyworks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Buddy.Works (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `buddyworks_cancel_subscription`: Cancel the paid plan. Cancel every paid Buddy.Works subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run buddyworks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Buddy.Works in Claude or ChatGPT?

Find failed pipeline runs and read the log. Review open pull requests before a release. Start a pipeline run on a branch. Cancel a run that is still running. Open a pull request from a feature branch. See [what you can do](https://usefulapi.io/buddy-works/#uses) for the details.

### Is this an official Buddy.Works product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Buddy.Works. The server calls the Buddy.Works API with your own Buddy.Works access, so it sees only the data that your account can see.

### How do I connect Buddy.Works to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Buddy.Works by UsefulAPI** and the URL `https://buddy-works.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Buddy.Works region** and **Personal Access Token**. Then turn on **Buddy.Works by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http buddy-works https://buddy-works.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/buddy-works/#connect).

### How do I connect Buddy.Works to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Buddy.Works by UsefulAPI** and the URL `https://buddy-works.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Buddy.Works region** and **Personal Access Token**. Then install **Buddy.Works by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Buddy.Works MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Buddy.Works region** and **Personal Access Token**. See [Before you connect](https://usefulapi.io/buddy-works/#setup) for where to find them.

### Do I put my Buddy.Works key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buddy.Works region** and **Personal Access Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Buddy.Works credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Buddy.Works API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Buddy.Works.

### Can the AI change my Buddy.Works data?

Yes, if you approve it. 3 of the 18 Buddy.Works tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`buddyworks_usage_status` is free). They do not change the limits of the Buddy.Works API, which still apply. Each subscription covers this Buddy.Works server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `buddyworks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `buddyworks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `buddyworks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Buddy.Works tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `buddyworks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Buddy.Works MCP server page](https://usefulapi.io/buddy-works/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
