# GitHub MCP server

> Read repositories, pull requests, issues and CI runs; create issues and comments in GitHub. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GitHub).

- Server URL: https://github.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/github/

## Connect GitHub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GitHub by UsefulAPI, URL https://github.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GitHub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgithub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http github https://github.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install github@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GitHub by UsefulAPI' https://github.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add github --url https://github.usefulapi.io/mcp`, then `codex mcp login github`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GitHub by UsefulAPI, URL https://github.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GitHub by UsefulAPI, URL https://github.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://github.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GitHub personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in GitHub → **Settings → Developer settings → Personal access tokens**. Grant read access only to the repositories you want the assistant to see; add write access only if you want the issue tools to change things. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my pull requests are still open, and which have failing workflow runs?
- List the open issues labelled bug in octocat/Hello-World, newest first.
- Show the changed files and review status of pull request 42 in our main repo.
- Search GitHub for TypeScript MCP servers with more than 100 stars.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GitHub server only.

## Tools (25)

### Read only (18)

- `github_get_authenticated_user`: Get the authenticated user. Return the GitHub account the token belongs to (login, name, plan, public repo count). Good first call to confirm which account is connected.
- `github_list_my_repos`: List my repositories. List repositories the token can access: owned, collaborator and organization repositories. Filter by visibility or affiliation.
- `github_list_my_orgs`: List my organizations. List the organizations the authenticated user belongs to.
- `github_get_repo`: Get a repository. Return one repository: default branch, visibility, language, stars, open issue count, last push time.
- `github_list_branches`: List branches. List branches of a repository.
- `github_list_releases`: List releases. List releases of a repository, newest first.
- `github_list_commits`: List commits. List commits on a branch, tag or SHA, optionally for one file path or author and a date range.
- `github_get_commit`: Get a commit. Return one commit with its message, author, stats and changed files (with patch text).
- `github_list_issues`: List issues. List issues of a repository. The API also returns pull requests here; check the pull\_request field.
- `github_get_issue`: Get an issue. Return one issue with its body, labels, assignees and state.
- `github_list_issue_comments`: List issue comments. List comments on an issue or pull request conversation.
- `github_list_pull_requests`: List pull requests. List pull requests of a repository.
- `github_get_pull_request`: Get a pull request. Return one pull request: title, body, state, merge status, head and base branches, author.
- `github_list_pull_request_files`: List pull request files. List files changed by a pull request, with status, additions, deletions and patch text.
- `github_list_pull_request_reviews`: List pull request reviews. List reviews on a pull request (approved, changes requested, commented).
- `github_list_workflow_runs`: List workflow runs. List GitHub Actions workflow runs of a repository, newest first. Filter by branch, event, status or actor.
- `github_search_repositories`: Search repositories. Search public and accessible repositories with GitHub qualifiers (language:, stars:, topic:, user:). Search has a lower rate limit than other reads.
- `github_search_issues`: Search issues and pull requests. Search issues and pull requests with qualifiers such as repo:, is:issue, is:pr, is:open, label:, author:. Search has a lower rate limit than other reads.

### Changes data (3)

- `github_create_issue`: Create an issue. Create a new issue in a repository. Visible to everyone who can read the repository. Requires issues write permission.
- `github_add_issue_comment`: Add an issue comment. Post a comment on an issue or pull request conversation. Visible to everyone who can read the repository.
- `github_update_issue`: Update an issue. Change an issue's title, body, state (open or closed), labels or assignees. A given labels or assignees list replaces the current one.

### Your UsefulAPI plan (4)

- `github_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `github_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GitHub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `github_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GitHub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `github_cancel_subscription`: Cancel the paid plan. Cancel every paid GitHub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run github\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GitHub in Claude or ChatGPT?

Check open pull requests and failing workflow runs. Review the files changed in a pull request. Find issues and read their discussion. Open a bug report and add the steps to reproduce. Find popular repositories by topic. See [what you can do](https://usefulapi.io/github/#uses) for the details.

### Is this an official GitHub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GitHub. The server calls the GitHub API with your own GitHub access, so it sees only the data that your account can see.

### How do I connect GitHub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GitHub by UsefulAPI** and the URL `https://github.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GitHub personal access token**. Then turn on **GitHub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http github https://github.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/github/#connect).

### How do I connect GitHub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GitHub by UsefulAPI** and the URL `https://github.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GitHub personal access token**. Then install **GitHub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GitHub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GitHub personal access token**. See [Before you connect](https://usefulapi.io/github/#setup) for where to find it.

### Do I put my GitHub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GitHub personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GitHub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GitHub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GitHub.

### Can the AI change my GitHub data?

Yes, if you approve it. 3 of the 21 GitHub tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`github_usage_status` is free). They do not change the limits of the GitHub API, which still apply. Each subscription covers this GitHub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `github_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `github_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `github_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GitHub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `github_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GitHub MCP server page](https://usefulapi.io/github/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
