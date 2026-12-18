# Quire MCP server

> Search tasks and read projects, comments, members and reminders in Quire. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Quire).

- Server URL: https://quire.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/quire/

## Connect Quire to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Quire by UsefulAPI, URL https://quire.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Quire%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fquire.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http quire https://quire.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install quire@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Quire by UsefulAPI' https://quire.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add quire --url https://quire.usefulapi.io/mcp`, then `codex mcp login quire`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Quire by UsefulAPI, URL https://quire.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Quire by UsefulAPI, URL https://quire.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://quire.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Quire account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your organizations, projects, tasks, comments, statuses, tags and reminders. It makes no changes. You can revoke access any time in Quire → Settings → Authorized apps.

## Example requests

- Which tasks are assigned to me in the Marketing project?
- What is the status of the launch project's root tasks?
- Show me the comments on task 42 in project launch-2026.
- List the projects in my organization that are not archived.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Quire server only.

## Tools (17)

### Read only (13)

- `quire_get_current_user`: Get the signed-in user. Get the Quire account this server is connected to: name, email, id and profile URL.
- `quire_list_organizations`: List organizations. List the Quire organizations (workspaces) the user can access. Use the ids with quire\_list\_projects.
- `quire_list_projects`: List projects. List the projects in one organization that the user authorized. Archived projects are left out unless archived is true.
- `quire_get_project`: Get a project. Get one project by id: name, description, statuses and settings.
- `quire_list_project_members`: List project members. List the members of a project, the current user first. Members who have not authorized this app show only id, oid and name, unless the user granted contacts access.
- `quire_list_statuses`: List statuses. List the status values of a project (name, color and numeric value). Pass a value to quire\_list\_tasks or quire\_search\_tasks as status.
- `quire_list_tags`: List tags. List the tags of a project and the global tags of its organization. Use project\_id '-' for tags on personal tasks.
- `quire_list_tasks`: List root tasks. List the root tasks of a project. Pages with limit and cursor: when the last item has a cursor, call again with that cursor and the same limit and status.
- `quire_list_subtasks`: List subtasks. List the direct subtasks of one task. Pages with limit and cursor like quire\_list\_tasks.
- `quire_get_task`: Get a task. Get one task with its full record: name, description, status, assignees, due date, tags and custom fields.
- `quire_search_tasks`: Search tasks. Search the tasks of a project, most recently edited first. Pass at least one filter; the call returns 400 without one. Default page is 30. Pages with limit and cursor, repeating the same filters (not with sublist).
- `quire_list_comments`: List task comments. List all comments of one task, in one response with no paging: pinned first, then newest first.
- `quire_list_reminders`: List task reminders. List the reminders the user can see on one task.

### Your UsefulAPI plan (4)

- `quire_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `quire_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Quire tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `quire_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Quire (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `quire_cancel_subscription`: Cancel the paid plan. Cancel every paid Quire subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run quire\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Quire in Claude or ChatGPT?

Find the tasks assigned to you in a project. Track the status of a project's root tasks. Read the discussion and reminders on a task. Check who works on a project and how tasks are tagged. Confirm which Quire account is connected. See [what you can do](https://usefulapi.io/quire/#uses) for the details.

### Is this an official Quire product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Quire. The server calls the Quire API with your own Quire access, so it sees only the data that your account can see.

### How do I connect Quire to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Quire by UsefulAPI** and the URL `https://quire.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Quire** login page: sign in and approve the access. Then turn on **Quire by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http quire https://quire.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/quire/#connect).

### How do I connect Quire to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Quire by UsefulAPI** and the URL `https://quire.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Quire** login page: sign in and approve the access. Then install **Quire by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Quire MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Quire account. You sign in to Quire and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Quire account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Quire credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Quire API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Quire at any time.

### Can the AI change my Quire data?

All 13 Quire tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`quire_usage_status` is free). They do not change the limits of the Quire API, which still apply. Each subscription covers this Quire server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `quire_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `quire_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `quire_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Quire tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `quire_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Quire MCP server page](https://usefulapi.io/quire/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
