# Basecamp MCP server

> Read projects, to-dos and comments, and create or complete to-dos in Basecamp. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Basecamp).

- Server URL: https://basecamp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/basecamp/

## Connect Basecamp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Basecamp by UsefulAPI, URL https://basecamp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Basecamp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbasecamp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http basecamp https://basecamp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install basecamp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Basecamp by UsefulAPI' https://basecamp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add basecamp --url https://basecamp.usefulapi.io/mcp`, then `codex mcp login basecamp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Basecamp by UsefulAPI, URL https://basecamp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Basecamp by UsefulAPI, URL https://basecamp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://basecamp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Basecamp account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your projects, to-dos, comments and people, and can create to-dos and comments and complete or reopen to-dos when you ask it to. You can revoke access any time in your Basecamp account settings.

## Example requests

- Which to-dos are assigned to me, and which are due this week?
- Show the open to-do lists in our Website project.
- Create a to-do called 'Check the invoice' in the Finance list, due on Friday.
- Search Basecamp for messages about the launch from the last 7 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Basecamp server only.

## Tools (19)

### Read only (11)

- `basecamp_list_projects`: List projects. List the active Basecamp projects this user can see, newest first. Each project has an id, name, description and its dock (tools such as the to-do set).
- `basecamp_get_project`: Get a project. Get one project by id, with its dock (the ids of its tools).
- `basecamp_list_todolists`: List to-do lists in a project. List the active to-do lists in a project. The server reads the project's to-do set first. Basecamp API: GET /projects/{id}.json, then GET /todosets/{id}/todolists.json.
- `basecamp_get_todolist`: Get a to-do list. Get one to-do list by id, with its name, description and counts.
- `basecamp_list_todos`: List to-dos in a to-do list. List the active to-dos in a to-do list: content, assignees, due date and completion state.
- `basecamp_get_todo`: Get a to-do. Get one to-do by id: content, description (HTML), assignees, due and start dates, completion, and the to-do list it is in.
- `basecamp_list_comments`: List comments on a recording. List the comments on a recording (a to-do, message, document or other item) by its id.
- `basecamp_search`: Search Basecamp. Search recordings (to-dos, messages, documents, comments and more) by text, optionally in some projects or within a recent time range.
- `basecamp_list_people`: List people. List the people this user can see in the Basecamp account: id, name, email (where shown) and role flags.
- `basecamp_get_my_profile`: Get my profile. Get the signed-in person's own profile: id, name, email address and time zone.
- `basecamp_list_my_assignments`: List my assignments. List the signed-in person's active assignments (to-dos and cards assigned to them), grouped into priorities (Up Next) and the rest.

### Changes data (4)

- `basecamp_create_todo`: Create a to-do. Create a to-do at the end of a to-do list. Optional: HTML description, assignees, due and start dates. Assignees are notified only when notify is true.
- `basecamp_complete_todo`: Complete a to-do. Mark a to-do as completed. Completing an already completed to-do changes nothing.
- `basecamp_uncomplete_todo`: Reopen a to-do. Mark a completed to-do as open again.
- `basecamp_create_comment`: Add a comment. Post a comment on a recording (to-do, message, document and more). All people subscribed to the recording are notified.

### Your UsefulAPI plan (4)

- `basecamp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `basecamp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Basecamp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `basecamp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Basecamp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `basecamp_cancel_subscription`: Cancel the paid plan. Cancel every paid Basecamp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run basecamp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Basecamp in Claude or ChatGPT?

See what is assigned to you this week. Review the open to-dos of a project. Find the discussion behind a decision. Add a to-do with a due date to a list. Close finished to-dos and reopen the ones that came back. See [what you can do](https://usefulapi.io/basecamp/#uses) for the details.

### Is this an official Basecamp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Basecamp. The server calls the Basecamp API with your own Basecamp access, so it sees only the data that your account can see.

### How do I connect Basecamp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Basecamp by UsefulAPI** and the URL `https://basecamp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Basecamp** login page: sign in and approve the access. Then turn on **Basecamp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http basecamp https://basecamp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/basecamp/#connect).

### How do I connect Basecamp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Basecamp by UsefulAPI** and the URL `https://basecamp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Basecamp** login page: sign in and approve the access. Then install **Basecamp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Basecamp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Basecamp account. You sign in to Basecamp and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Basecamp account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Basecamp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Basecamp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Basecamp at any time.

### Can the AI change my Basecamp data?

Yes, if you approve it. 4 of the 15 Basecamp tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`basecamp_usage_status` is free). They do not change the limits of the Basecamp API, which still apply. Each subscription covers this Basecamp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `basecamp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `basecamp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `basecamp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Basecamp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `basecamp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Basecamp MCP server page](https://usefulapi.io/basecamp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
