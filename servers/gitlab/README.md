# GitLab MCP server

> Read projects, issues, merge requests and pipelines; create issues and comments in GitLab. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GitLab).

- Server URL: https://gitlab.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gitlab/

## Connect GitLab to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GitLab by UsefulAPI, URL https://gitlab.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GitLab%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgitlab.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gitlab https://gitlab.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gitlab@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GitLab by UsefulAPI' https://gitlab.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gitlab --url https://gitlab.usefulapi.io/mcp`, then `codex mcp login gitlab`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GitLab by UsefulAPI, URL https://gitlab.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GitLab by UsefulAPI, URL https://gitlab.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gitlab.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your GitLab account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your projects, issues, merge requests, pipelines and branches, and can create issues and comments when you ask it to. You can revoke access any time in GitLab → Preferences → Applications.

## Example requests

- Which merge requests are open in my main project and who reviews them?
- Show the failed pipelines on the main branch from this week.
- List the open issues labelled bug, oldest first.
- Open an issue titled 'Fix the login redirect' in my project with a short description.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GitLab server only.

## Tools (20)

### Read only (14)

- `gitlab_whoami`: Show the signed-in user. Return the GitLab user this token belongs to (id, username, name). Good first call to check the connection.
- `gitlab_list_projects`: List projects. List projects visible to the token. Set membership to true to list only the projects you belong to.
- `gitlab_get_project`: Get a project. Return one project: path, default branch, visibility, topics and links.
- `gitlab_list_groups`: List groups. List groups visible to the token, optionally filtered by name.
- `gitlab_list_issues`: List issues. List issues in a project, filtered by state, labels, assignee or author.
- `gitlab_get_issue`: Get an issue. Return one issue by its project-scoped iid: title, description, state, labels and assignees.
- `gitlab_list_issue_notes`: List issue comments. List the comments (notes) on an issue, oldest first by default.
- `gitlab_list_merge_requests`: List merge requests. List merge requests in a project, filtered by state, branches or author.
- `gitlab_get_merge_request`: Get a merge request. Return one merge request by its project-scoped iid: title, state, branches, author, reviewers and merge status.
- `gitlab_list_pipelines`: List pipelines. List CI/CD pipelines in a project, filtered by status or branch or tag.
- `gitlab_get_pipeline`: Get a pipeline. Return one pipeline: status, ref, commit sha, duration and who triggered it.
- `gitlab_list_pipeline_jobs`: List pipeline jobs. List the jobs of one pipeline with their stage, status and duration.
- `gitlab_list_branches`: List branches. List branches of a repository, optionally filtered by name.
- `gitlab_list_commits`: List commits. List commits on a branch, tag or sha, optionally in a time window or touching one path.

### Changes data (2)

- `gitlab_create_issue`: Create an issue. Create a new issue in a project with a title, optional description and optional labels.
- `gitlab_create_issue_note`: Add an issue comment. Add a comment (note) to an existing issue.

### Your UsefulAPI plan (4)

- `gitlab_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gitlab_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GitLab tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gitlab_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GitLab (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gitlab_cancel_subscription`: Cancel the paid plan. Cancel every paid GitLab subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gitlab\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GitLab in Claude or ChatGPT?

Review open merge requests. Find failed pipelines on a branch. Triage open issues. Open an issue with a description and labels. Add a status comment to an issue. See [what you can do](https://usefulapi.io/gitlab/#uses) for the details.

### Is this an official GitLab product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GitLab. The server calls the GitLab API with your own GitLab access, so it sees only the data that your account can see.

### How do I connect GitLab to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GitLab by UsefulAPI** and the URL `https://gitlab.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **GitLab** login page: sign in and approve the access. Then turn on **GitLab by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gitlab https://gitlab.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gitlab/#connect).

### How do I connect GitLab to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GitLab by UsefulAPI** and the URL `https://gitlab.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **GitLab** login page: sign in and approve the access. Then install **GitLab by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GitLab MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A GitLab account. You sign in to GitLab and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your GitLab account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GitLab credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GitLab API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in GitLab at any time.

### Can the AI change my GitLab data?

Yes, if you approve it. 2 of the 16 GitLab tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gitlab_usage_status` is free). They do not change the limits of the GitLab API, which still apply. Each subscription covers this GitLab server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gitlab_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gitlab_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gitlab_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GitLab tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gitlab_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GitLab MCP server page](https://usefulapi.io/gitlab/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
