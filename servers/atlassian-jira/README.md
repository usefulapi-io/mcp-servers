# Atlassian Jira MCP server

> Search issues, read history, and create issues, add comments or move issues in Atlassian Jira. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Atlassian Jira).

- Server URL: https://atlassian-jira.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/atlassian-jira/

## Connect Atlassian Jira to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Atlassian Jira by UsefulAPI, URL https://atlassian-jira.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Atlassian%20Jira%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fatlassian-jira.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http atlassian-jira https://atlassian-jira.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install atlassian-jira@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Atlassian Jira by UsefulAPI' https://atlassian-jira.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add atlassian-jira --url https://atlassian-jira.usefulapi.io/mcp`, then `codex mcp login atlassian-jira`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Atlassian Jira by UsefulAPI, URL https://atlassian-jira.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Atlassian Jira by UsefulAPI, URL https://atlassian-jira.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://atlassian-jira.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Atlassian Jira account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads issues, projects, comments and workflow states, and can create issues, add comments and move issues when you ask it to. You can revoke access any time in your Atlassian account's connected apps.

## Example requests

- Which issues are assigned to me and still open?
- Show the open bugs in project PROJ created this week.
- What changed on PROJ-123 in the last three days?
- Add a comment to PROJ-123 saying the fix is in review.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Atlassian Jira server only.

## Tools (23)

### Read only (16)

- `jira_get_current_user`: Get current user. Return the signed-in Jira user (accountId, name, email, time zone).
- `jira_find_users`: Find users. Search users by name or email fragment. Returns accountId values for other tools.
- `jira_search_issues`: Search issues. Search issues with JQL (for example "project = PROJ AND status = 'In Progress'"). Returns one page plus nextPageToken. Default fields: summary, status, assignee, priority, issuetype, project, updated, labels.
- `jira_get_issue`: Get issue. Return one issue with its fields (summary, status, assignee, priority, description).
- `jira_get_issue_comments`: Get issue comments. List the comments on an issue.
- `jira_get_issue_transitions`: Get issue transitions. List the workflow transitions open for an issue now (use the id with jira\_transition\_issue).
- `jira_get_issue_changelog`: Get issue changelog. List the change history of an issue (who changed which field, and when).
- `jira_get_issue_worklogs`: Get issue worklogs. List the time-tracking worklogs on an issue.
- `jira_search_projects`: Search projects. List projects, optionally filtered by a name or key fragment.
- `jira_get_project`: Get project. Return one project (key, name, lead, issue types).
- `jira_get_project_statuses`: Get project statuses. List the statuses used by each issue type in one project.
- `jira_list_fields`: List fields. List all system and custom fields with their ids (use these ids in the fields parameters).
- `jira_list_priorities`: List priorities. List the issue priorities (names and ids) of the site.
- `jira_list_issue_types`: List issue types. List the issue types the signed-in user can see (Bug, Task, Story, and so on).
- `jira_list_statuses`: List statuses. List all workflow statuses of the site.
- `jira_get_my_filters`: Get my filters. List the saved filters owned by the signed-in user; with includeFavourites, also their favourite filters.

### Changes data (3)

- `jira_create_issue`: Create issue. WRITE: create one issue in a project. Plain-text description. Jira: POST /issue. Only creates; does not edit or delete.
- `jira_add_comment`: Add comment. WRITE: add one plain-text comment to an issue. Jira: POST /issue/{issueIdOrKey}/comment. Does not edit or delete comments.
- `jira_transition_issue`: Transition issue. WRITE: move an issue to a new status by transition id (from jira\_get\_issue\_transitions).

### Your UsefulAPI plan (4)

- `jira_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jira_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Atlassian Jira tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jira_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Atlassian Jira (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jira_cancel_subscription`: Cancel the paid plan. Cancel every paid Atlassian Jira subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jira\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Atlassian Jira in Claude or ChatGPT?

See your open work. Review what changed on an issue. Check the workflow of a project. Create a new issue. Move an issue and explain the change. See [what you can do](https://usefulapi.io/atlassian-jira/#uses) for the details.

### Is this an official Atlassian Jira product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Atlassian Jira. The server calls the Atlassian Jira API with your own Atlassian Jira access, so it sees only the data that your account can see.

### How do I connect Atlassian Jira to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Atlassian Jira by UsefulAPI** and the URL `https://atlassian-jira.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Atlassian Jira** login page: sign in and approve the access. Then turn on **Atlassian Jira by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http atlassian-jira https://atlassian-jira.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/atlassian-jira/#connect).

### How do I connect Atlassian Jira to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Atlassian Jira by UsefulAPI** and the URL `https://atlassian-jira.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Atlassian Jira** login page: sign in and approve the access. Then install **Atlassian Jira by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Atlassian Jira MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An Atlassian Jira account. You sign in to Atlassian Jira and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Atlassian Jira account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Atlassian Jira credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Atlassian Jira API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Atlassian Jira at any time.

### Can the AI change my Atlassian Jira data?

Yes, if you approve it. 3 of the 19 Atlassian Jira tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jira_usage_status` is free). They do not change the limits of the Atlassian Jira API, which still apply. Each subscription covers this Atlassian Jira server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jira_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jira_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jira_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Atlassian Jira tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jira_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Atlassian Jira MCP server page](https://usefulapi.io/atlassian-jira/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
