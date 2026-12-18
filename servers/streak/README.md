# Streak MCP server

> Read pipelines, boxes and tasks; create boxes, comments and tasks in Streak. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Streak).

- Server URL: https://streak.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/streak/

## Connect Streak to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Streak by UsefulAPI, URL https://streak.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Streak%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstreak.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http streak https://streak.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install streak@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Streak by UsefulAPI' https://streak.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add streak --url https://streak.usefulapi.io/mcp`, then `codex mcp login streak`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Streak by UsefulAPI, URL https://streak.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Streak by UsefulAPI, URL https://streak.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://streak.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Streak API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Gmail: open the Streak sidebar, click **Integrations**, then under **Streak API** click **Create New Key**. The key has the same access as your Streak account; it is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which deals are in the Negotiation stage of my Sales pipeline?
- Move the Globex box to Proposal Sent and set its deal value field to 40000.
- Add a comment on the Acme box summarizing today's call.
- Show me every box that has had no tasks due in the next 30 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Streak server only.

## Tools (23)

### Read only (13)

- `streak_get_current_user`: Get current user. Return the Streak user that owns the API key (email, display name, last seen). Good first call to check the connection.
- `streak_list_pipelines`: List pipelines. List every pipeline the API key can access. Pipelines hold boxes (records).
- `streak_get_pipeline`: Get a pipeline. Return one pipeline by key (name, stages, fields summary).
- `streak_list_stages`: List stages. List the stages of a pipeline in order (use a stage key when creating or moving boxes).
- `streak_list_fields`: List fields. List the custom fields of a pipeline with their keys and types (needed before setting a box field value).
- `streak_list_boxes`: List boxes in a pipeline. List every box (record) in a pipeline: name, stage, assignees, notes and field values.
- `streak_get_box`: Get a box. Return one box (record) by key: name, stage, notes, assignees, fields and linked contacts.
- `streak_search`: Search boxes, contacts and organizations. Search boxes, contacts and organizations by text, optionally limited to pipeline or stage keys.
- `streak_get_box_timeline`: Get a box timeline. Return the activity timeline of a box (stage changes, comments, emails, updates).
- `streak_list_box_comments`: List box comments. List the comments on a box.
- `streak_list_box_threads`: List email threads in a box. List the email threads filed in a box (subjects and participants).
- `streak_list_box_tasks`: List tasks in a box. List the tasks on a box with their status and due dates.
- `streak_get_contact`: Get a contact. Return one contact by key (name, email, phone and custom fields).

### Changes data (6)

- `streak_create_box`: Create a box. Create a box (record) in a pipeline with a name, optional stage, notes and assignees.
- `streak_update_box`: Update a box. Change a box name, notes or stage. Only the fields you pass change.
- `streak_set_box_field`: Set a box field value. Set one custom field value on a box. Text and dropdown use a string, date uses milliseconds, checkbox uses true or false, tag uses an array of option keys.
- `streak_create_box_comment`: Add a comment to a box. Add a comment to a box timeline.
- `streak_create_box_task`: Create a task on a box. Create a task on a box with a text, optional due date and assignees. Status starts as NOT\_DONE.
- `streak_update_task`: Update a task. Change a task text, due date or status (DONE or NOT\_DONE). Only the fields you pass change.

### Your UsefulAPI plan (4)

- `streak_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `streak_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Streak tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `streak_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Streak (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `streak_cancel_subscription`: Cancel the paid plan. Cancel every paid Streak subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run streak\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Streak in Claude or ChatGPT?

Review pipelines, stages and fields. Find boxes by stage or text. Read the history of one box. Check open tasks and comments. Move a box and set a field value. Add a comment or a follow-up task. See [what you can do](https://usefulapi.io/streak/#uses) for the details.

### Is this an official Streak product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Streak. The server calls the Streak API with your own Streak access, so it sees only the data that your account can see.

### How do I connect Streak to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Streak by UsefulAPI** and the URL `https://streak.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Streak API key**. Then turn on **Streak by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http streak https://streak.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/streak/#connect).

### How do I connect Streak to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Streak by UsefulAPI** and the URL `https://streak.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Streak API key**. Then install **Streak by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Streak MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Streak API key**. See [Before you connect](https://usefulapi.io/streak/#setup) for where to find it.

### Do I put my Streak key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Streak API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Streak credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Streak API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Streak.

### Can the AI change my Streak data?

Yes, if you approve it. 6 of the 19 Streak tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`streak_usage_status` is free). They do not change the limits of the Streak API, which still apply. Each subscription covers this Streak server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `streak_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `streak_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `streak_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Streak tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `streak_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Streak MCP server page](https://usefulapi.io/streak/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
