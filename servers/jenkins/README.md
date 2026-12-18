# Jenkins MCP server

> Read jobs, builds, logs, the build queue and agents; start builds in Jenkins. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Jenkins).

- Server URL: https://jenkins.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jenkins/

## Connect Jenkins to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Jenkins by UsefulAPI, URL https://jenkins.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jenkins%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjenkins.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jenkins https://jenkins.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jenkins@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Jenkins by UsefulAPI' https://jenkins.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jenkins --url https://jenkins.usefulapi.io/mcp`, then `codex mcp login jenkins`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Jenkins by UsefulAPI, URL https://jenkins.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Jenkins by UsefulAPI, URL https://jenkins.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jenkins.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jenkins address**, **Jenkins user name** and **Jenkins API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Jenkins: open your user page (your name, top right), choose **Configure**, then under **API Token** click **Add new Token**. Use the token, not your password. The address must be the public https address you log in at (for example https://ci.example.com, or https://example.com/jenkins). The token acts with your user's permissions and is used only to call your Jenkins on your behalf; it is never shown to anyone.

## Example requests

- Which of our jobs failed in the last 24 hours?
- Show me the end of the log for the last failed build of deploy-prod.
- What is waiting in the build queue, and is any agent offline?
- Start a build of the staging job with ENV set to staging.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Jenkins server only.

## Tools (13)

### Read only (8)

- `jenkins_get_server`: Get server info. Get the Jenkins controller summary: mode, description, executor count, whether it is quieting down (shutting down for restart), and whether security is on.
- `jenkins_list_jobs`: List jobs. List the jobs at the top level, or inside a folder, with their status colour (blue = success, red = failed, yellow = unstable, grey = never built, \*\_anime = running).
- `jenkins_get_job`: Get a job. Get one job: buildable state, next build number, health score, last build, last successful and failed builds, and the parameters a build can take.
- `jenkins_list_builds`: List builds. List the most recent builds of a job, newest first, with result (SUCCESS, FAILURE, UNSTABLE, ABORTED, or null while running), timing and display name. Jenkins API: GET /job/\<path\>/api/json with a builds range.
- `jenkins_get_build`: Get a build. Get one build: result, timing, what started it, the agent it ran on, and the commits it built (changeSets).
- `jenkins_get_build_log`: Get a build log (tail). Get the end of a build's console log, where the error usually is. Returns the last tail\_bytes bytes (default 20000, max 200000) and the total log size.
- `jenkins_get_queue`: Get the build queue. List the items waiting in the build queue, with why each waits, whether it is blocked or stuck, and which job it will run.
- `jenkins_list_nodes`: List agents (nodes). List the build agents with their executors, labels and state: offline, idle, temporarily offline, and the offline reason.

### Changes data (1)

- `jenkins_trigger_build`: Start a build. Queue a new build of a job, with optional string parameters (for example {"ENV": "staging"}). The job runs with its own permissions, so this can deploy or change systems. Returns the queue item URL.

### Your UsefulAPI plan (4)

- `jenkins_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jenkins_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jenkins tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jenkins_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jenkins (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jenkins_cancel_subscription`: Cancel the paid plan. Cancel every paid Jenkins subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jenkins\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Jenkins in Claude or ChatGPT?

Find failed builds and read the error. Check the build queue and the agents. Review the state of a job. Start a build with parameters. See [what you can do](https://usefulapi.io/jenkins/#uses) for the details.

### Is this an official Jenkins product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Jenkins. The server calls the Jenkins API with your own Jenkins access, so it sees only the data that your account can see.

### How do I connect Jenkins to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Jenkins by UsefulAPI** and the URL `https://jenkins.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Jenkins address**, **Jenkins user name** and **Jenkins API token**. Then turn on **Jenkins by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jenkins https://jenkins.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jenkins/#connect).

### How do I connect Jenkins to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Jenkins by UsefulAPI** and the URL `https://jenkins.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Jenkins address**, **Jenkins user name** and **Jenkins API token**. Then install **Jenkins by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Jenkins MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Jenkins address**, **Jenkins user name** and **Jenkins API token**. See [Before you connect](https://usefulapi.io/jenkins/#setup) for where to find them.

### Do I put my Jenkins key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jenkins address**, **Jenkins user name** and **Jenkins API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Jenkins credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Jenkins API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Jenkins.

### Can the AI change my Jenkins data?

Yes, if you approve it. 1 of the 9 Jenkins tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jenkins_usage_status` is free). They do not change the limits of the Jenkins API, which still apply. Each subscription covers this Jenkins server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jenkins_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jenkins_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jenkins_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Jenkins tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jenkins_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Jenkins MCP server page](https://usefulapi.io/jenkins/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
