# ProofHub MCP server

> Read projects, tasks, comments, people and time entries; create tasks and comments in ProofHub. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ProofHub).

- Server URL: https://proofhub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/proofhub/

## Connect ProofHub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ProofHub by UsefulAPI, URL https://proofhub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ProofHub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fproofhub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http proofhub https://proofhub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install proofhub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ProofHub by UsefulAPI' https://proofhub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add proofhub --url https://proofhub.usefulapi.io/mcp`, then `codex mcp login proofhub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ProofHub by UsefulAPI, URL https://proofhub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ProofHub by UsefulAPI, URL https://proofhub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://proofhub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ProofHub company** and **ProofHub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your company is the part before **.proofhub.com** in your address. Find your key under your profile menu → **API access** (the official docs also describe 5 clicks on the profile picture). The key acts as your user, so the assistant sees only what you can see.

## Example requests

- Which tasks in our Website Redesign project are overdue?
- List the open tasks assigned to Maria across all projects.
- Create a task 'Send final invoice' in the Finance to-do list, due on 2026-11-30.
- Mark task 1234 in the Launch list as complete.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ProofHub server only.

## Tools (20)

### Read only (12)

- `proofhub_list_projects`: List projects. List all projects in the ProofHub account the key belongs to. Start here to find project ids.
- `proofhub_get_project`: Get project. Get one project by id: name, status, dates and the people on it.
- `proofhub_list_todolists`: List to-do lists. List the to-do lists (task lists) of one project.
- `proofhub_list_tasks`: List tasks in a to-do list. List the tasks of one to-do list with title, assignees, labels, dates and completion.
- `proofhub_get_task`: Get task. Get one task with its description, dates, assignees, labels and progress.
- `proofhub_list_task_comments`: List task comments. List the comments on one task.
- `proofhub_search_all_tasks`: Search tasks across projects. List tasks across the whole account, filtered by project, label or completion. Paged: when the reply has more records, call again with a higher start.
- `proofhub_list_topics`: List discussion topics. List the discussion topics of one project.
- `proofhub_list_labels`: List labels. List the task labels of the account. Use the ids in task filters.
- `proofhub_list_people`: List people. List the people (users) of the account with their roles and emails, one page at a time (limit default 25). ProofHub returns the whole list, so this tool slices it: when next\_offset is not null, call again with offset set to next\_offset.
- `proofhub_get_person`: Get person. Get one person by id.
- `proofhub_list_time_entries`: List time entries. List logged time entries across the account, paged. When the reply is full, call again with a higher start.

### Changes data (4)

- `proofhub_create_task`: Create task. Create a task in a to-do list. Writes to the account. Each call makes a new task, so do not retry blindly.
- `proofhub_set_task_completed`: Mark task complete or open. Mark one task completed (true) or open again (false). Setting the same value twice is harmless.
- `proofhub_update_task`: Update task. WRITE: change the fields you pass on one task. Ask the user before calling. Omitted fields stay as they are; the reply is the updated task.
- `proofhub_add_task_comment`: Add task comment. Post a comment on one task, as the key's user. Each call posts a new comment, so do not retry blindly.

### Your UsefulAPI plan (4)

- `proofhub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `proofhub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ProofHub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `proofhub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ProofHub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `proofhub_cancel_subscription`: Cancel the paid plan. Cancel every paid ProofHub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run proofhub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ProofHub in Claude or ChatGPT?

Find overdue and open tasks across projects. Review a project and its to-do lists. Read a task and its comments. Check logged time across the account. Create a task or post a comment. Mark a task complete or open it again. See [what you can do](https://usefulapi.io/proofhub/#uses) for the details.

### Is this an official ProofHub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ProofHub. The server calls the ProofHub API with your own ProofHub access, so it sees only the data that your account can see.

### How do I connect ProofHub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ProofHub by UsefulAPI** and the URL `https://proofhub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ProofHub company** and **ProofHub API key**. Then turn on **ProofHub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http proofhub https://proofhub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/proofhub/#connect).

### How do I connect ProofHub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ProofHub by UsefulAPI** and the URL `https://proofhub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ProofHub company** and **ProofHub API key**. Then install **ProofHub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ProofHub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ProofHub company** and **ProofHub API key**. See [Before you connect](https://usefulapi.io/proofhub/#setup) for where to find them.

### Do I put my ProofHub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ProofHub company** and **ProofHub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ProofHub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ProofHub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ProofHub.

### Can the AI change my ProofHub data?

Yes, if you approve it. 4 of the 16 ProofHub tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`proofhub_usage_status` is free). They do not change the limits of the ProofHub API, which still apply. Each subscription covers this ProofHub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `proofhub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `proofhub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `proofhub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ProofHub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `proofhub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ProofHub MCP server page](https://usefulapi.io/proofhub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
