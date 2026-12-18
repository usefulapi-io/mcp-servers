# Cflow MCP server

> Read workflows and records, submit and approve records, add comments in Cflow. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cflow).

- Server URL: https://cflow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cflow/

## Connect Cflow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cflow by UsefulAPI, URL https://cflow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cflow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcflow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cflow https://cflow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cflow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cflow by UsefulAPI' https://cflow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cflow --url https://cflow.usefulapi.io/mcp`, then `codex mcp login cflow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cflow by UsefulAPI, URL https://cflow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cflow by UsefulAPI, URL https://cflow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cflow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cflow region**, **Cflow API key** and **Your user key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Ask your Cflow admin for the API key: Dashboard → Admin → API Settings. Copy your user key from Cflow: Profile → API Key → UserKey. Your keys are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which approvals are pending for me in Cflow right now?
- Show the current stage and status of record 1042 in the Purchase Request workflow.
- List the purchase requests submitted this month and their approval status.
- Approve record 1042 at the Finance stage and add a comment saying the budget is confirmed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cflow server only.

## Tools (19)

### Read only (12)

- `cflow_list_workflows`: List workflows. List all workflows the user key can access. Good first call to find workflow names.
- `cflow_list_stages`: List workflow stages. List the stages of one workflow, with each stage's valid status values (for example Approved or Rejected) and its reviewer role.
- `cflow_get_fields`: Get workflow fields. Get the section fields, table sections and date format of one workflow stage. Use it before cflow\_submit\_record to learn the field names.
- `cflow_list_pending_items`: List pending items for a user. List the records waiting for action from one user (the username in Cflow), with the workflow, stage and pending-since date.
- `cflow_get_record`: Get record details. Get the field values and table rows of one record in a given stage.
- `cflow_get_current_stage`: Get current stage of a record. Get the current stage, its status and the overall status of one record.
- `cflow_list_triggered_workflows`: List workflows triggered by a record. List the workflows that a record has triggered, with their record ids.
- `cflow_search_records`: Search records. Search the records of one workflow stage. Each filter is a field name and its value, sent as a query parameter.
- `cflow_list_records_initiated`: List records initiated in a period. List the records submitted in a date range, 100 per page. The field picks the date to filter on: a form date field's display name, "Submitted Date" or "Updated Date".
- `cflow_list_records_reviewed`: List records reviewed in a period. List the records updated or reviewed by any user in a date range, 100 per page.
- `cflow_list_comments`: List comments on a record. List the comments on one record in a stage, with author and date.
- `cflow_list_clarifications`: List pending clarification questions. List the clarification questions waiting for a response from the user key.

### Changes data (3)

- `cflow_submit_record`: Submit a new record. Create a new record in a workflow stage and submit it, or save it as a draft when is\_draft is true. This creates data in Cflow and is not idempotent: a repeated call creates another record.
- `cflow_update_record_status`: Approve or reject a record. Move a record on by setting its status for the current stage, such as Approved or Rejected (use cflow\_list\_stages for the valid values). This changes the workflow and may notify the next approver.
- `cflow_add_comment`: Add a comment to a record. Add a comment to one record in a stage. The comment is visible to everyone who can open the record.

### Your UsefulAPI plan (4)

- `cflow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cflow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cflow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cflow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cflow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cflow_cancel_subscription`: Cancel the paid plan. Cancel every paid Cflow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cflow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cflow in Claude or ChatGPT?

See which records wait for one user. Track the requests submitted in a period. Find the fields before you submit. Submit a new record. Approve or reject a record with a comment. See [what you can do](https://usefulapi.io/cflow/#uses) for the details.

### Is this an official Cflow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cflow. The server calls the Cflow API with your own Cflow access, so it sees only the data that your account can see.

### How do I connect Cflow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cflow by UsefulAPI** and the URL `https://cflow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cflow region**, **Cflow API key** and **Your user key**. Then turn on **Cflow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cflow https://cflow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cflow/#connect).

### How do I connect Cflow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cflow by UsefulAPI** and the URL `https://cflow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cflow region**, **Cflow API key** and **Your user key**. Then install **Cflow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cflow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cflow region**, **Cflow API key** and **Your user key**. See [Before you connect](https://usefulapi.io/cflow/#setup) for where to find them.

### Do I put my Cflow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cflow region**, **Cflow API key** and **Your user key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cflow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cflow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cflow.

### Can the AI change my Cflow data?

Yes, if you approve it. 3 of the 15 Cflow tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cflow_usage_status` is free). They do not change the limits of the Cflow API, which still apply. Each subscription covers this Cflow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cflow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cflow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cflow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cflow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cflow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cflow MCP server page](https://usefulapi.io/cflow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
