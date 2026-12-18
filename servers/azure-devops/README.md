# Azure DevOps MCP server

> Read pull requests, builds and work items, and create work items or PR comments in Azure DevOps. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Azure DevOps).

- Server URL: https://azure-devops.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/azure-devops/

## Connect Azure DevOps to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Azure DevOps by UsefulAPI, URL https://azure-devops.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Azure%20DevOps%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fazure-devops.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http azure-devops https://azure-devops.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install azure-devops@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Azure DevOps by UsefulAPI' https://azure-devops.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add azure-devops --url https://azure-devops.usefulapi.io/mcp`, then `codex mcp login azure-devops`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Azure DevOps by UsefulAPI, URL https://azure-devops.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Azure DevOps by UsefulAPI, URL https://azure-devops.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://azure-devops.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Organization name (the part after dev.azure.com/)** and **Personal access token (organization scope)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Azure DevOps → **User settings → Personal access tokens**. Choose **Organization** scope (global tokens are being retired), only the read and work-item scopes you need, and a short expiry. The organization is the name in dev.azure.com/\<organization\>. Your token is used only to call the Azure DevOps API on your behalf and is never shown to anyone.

## Example requests

- Which pull requests are waiting for review in our main repository?
- Show me the last 10 failed builds of the release pipeline.
- List the active bugs assigned to the mobile team in the Fabrikam project.
- Create a task titled 'Rotate the staging certificate' in the Ops project.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Azure DevOps server only.

## Tools (16)

### Read only (10)

- `azuredevops_list_projects`: List projects. List the projects in the Azure DevOps organization. Good first call to discover project names.
- `azuredevops_get_project`: Get a project. Get one project's details (name, description, state, visibility).
- `azuredevops_list_repositories`: List repositories. List the Git repositories in a project, with their default branch and web URL.
- `azuredevops_list_pull_requests`: List pull requests. List pull requests in one repository, by default the active ones.
- `azuredevops_get_pull_request`: Get a pull request. Get one pull request: title, description, status, reviewers, source and target branches.
- `azuredevops_list_build_definitions`: List pipelines. List build pipeline definitions in a project, optionally filtered by name.
- `azuredevops_list_builds`: List builds. List recent pipeline runs (builds) in a project, filtered by pipeline, status, result or branch.
- `azuredevops_get_build`: Get a build. Get one pipeline run: status, result, requester, source branch, start and finish times.
- `azuredevops_query_work_items`: Query work items. Run a WIQL query and return the matching work item ids. Use azuredevops\_get\_work\_items for the fields.
- `azuredevops_get_work_items`: Get work items. Get work items by id, with the requested fields (default: the standard fields).

### Changes data (2)

- `azuredevops_create_work_item`: Create a work item. Create one work item (for example a Task or a Bug) in a project. Writes to the tracker; it is not idempotent.
- `azuredevops_create_pull_request_comment`: Comment on a pull request. Post a new comment thread on a pull request. Writes to the repository review; it is not idempotent.

### Your UsefulAPI plan (4)

- `azuredevops_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `azuredevops_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Azure DevOps tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `azuredevops_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Azure DevOps (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `azuredevops_cancel_subscription`: Cancel the paid plan. Cancel every paid Azure DevOps subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run azuredevops\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Azure DevOps in Claude or ChatGPT?

Find pull requests waiting for review. Read a pull request before you review it. Check recent pipeline failures. Query work items. Create a task and comment on a pull request. See [what you can do](https://usefulapi.io/azure-devops/#uses) for the details.

### Is this an official Azure DevOps product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Azure DevOps. The server calls the Azure DevOps API with your own Azure DevOps access, so it sees only the data that your account can see.

### How do I connect Azure DevOps to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Azure DevOps by UsefulAPI** and the URL `https://azure-devops.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Organization name (the part after dev.azure.com/)** and **Personal access token (organization scope)**. Then turn on **Azure DevOps by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http azure-devops https://azure-devops.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/azure-devops/#connect).

### How do I connect Azure DevOps to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Azure DevOps by UsefulAPI** and the URL `https://azure-devops.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Organization name (the part after dev.azure.com/)** and **Personal access token (organization scope)**. Then install **Azure DevOps by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Azure DevOps MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Organization name (the part after dev.azure.com/)** and **Personal access token (organization scope)**. See [Before you connect](https://usefulapi.io/azure-devops/#setup) for where to find them.

### Do I put my Azure DevOps key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Organization name (the part after dev.azure.com/)** and **Personal access token (organization scope)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Azure DevOps credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Azure DevOps API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Azure DevOps.

### Can the AI change my Azure DevOps data?

Yes, if you approve it. 2 of the 12 Azure DevOps tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`azuredevops_usage_status` is free). They do not change the limits of the Azure DevOps API, which still apply. Each subscription covers this Azure DevOps server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `azuredevops_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `azuredevops_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `azuredevops_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Azure DevOps tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `azuredevops_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Azure DevOps MCP server page](https://usefulapi.io/azure-devops/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
