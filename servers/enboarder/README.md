# Enboarder MCP server

> Read workflows, forms and brands; launch, update and cancel workflows in Enboarder. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Enboarder).

- Server URL: https://enboarder.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/enboarder/

## Connect Enboarder to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Enboarder by UsefulAPI, URL https://enboarder.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Enboarder%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fenboarder.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http enboarder https://enboarder.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install enboarder@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Enboarder by UsefulAPI' https://enboarder.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add enboarder --url https://enboarder.usefulapi.io/mcp`, then `codex mcp login enboarder`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Enboarder by UsefulAPI, URL https://enboarder.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Enboarder by UsefulAPI, URL https://enboarder.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://enboarder.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Data region** and **Enboarder API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in Enboarder → **Settings → Integration → Extensions**. An admin must switch the REST API on there. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which onboarding workflows are active in Enboarder?
- Show the new hires launched this month and their status.
- List the answers submitted to our IT equipment form.
- Move the start date of workflow EXT-1001 to 2026-12-01.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Enboarder server only.

## Tools (19)

### Read only (12)

- `enboarder_list_workflows`: List workflows. List workflow definitions (id, name, isActive). Start here to find workflow ids.
- `enboarder_get_workflow_properties`: Get workflow properties. List the categories, custom fields and stakeholders (managers) configured for one workflow.
- `enboarder_get_workflow_data`: Get workflow data. List launched workflow instances (employee, status, start date, custom fields, managers) across all workflows. By default the last year. Returns up to one page; pass next\_key for more.
- `enboarder_get_workflow_data_by_id`: Get data for one workflow. List launched instances of ONE workflow (employee, status, start date, custom fields, managers). By default the last year.
- `enboarder_list_forms`: List forms. List forms (id, name).
- `enboarder_get_form_properties`: Get form properties. List the questions (field names, types, options) of one form.
- `enboarder_get_form_data`: Get form submissions. Get form submissions with questions, answers and the workflow custom fields. 500 records per page; pass next\_key for more.
- `enboarder_get_profile`: Get profile. Get one employee profile by its external id (contact details, profile fields, optionally active workflows).
- `enboarder_list_brands`: List brands. List brands of the account.
- `enboarder_list_locations`: List locations. List locations of the account.
- `enboarder_list_categories`: List categories. List categories of the account.
- `enboarder_list_custom_fields`: List custom fields. List custom fields of the account.

### Changes data (3)

- `enboarder_launch_workflow`: Launch a workflow (basic). WRITE: start an onboarding workflow for one employee with one manager (this can send messages to the employee and manager). Needs the employee full name, one contact (email or mobile), the manager full name and contact, and the start date. mode 0 (default) does not launch if the external id already exists.
- `enboarder_update_workflow`: Update a running workflow. WRITE: change a running workflow found by its external id (partial update: send only what changes, for example start\_date or custom fields). Fails if the workflow is complete or cancelled.
- `enboarder_cancel_workflow`: Cancel a workflow. WRITE (cannot be undone): cancel a running workflow found by its external id. mode ALL (default) cancels every workflow with that external id.

### Your UsefulAPI plan (4)

- `enboarder_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `enboarder_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Enboarder tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `enboarder_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Enboarder (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `enboarder_cancel_subscription`: Cancel the paid plan. Cancel every paid Enboarder subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run enboarder\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Enboarder in Claude or ChatGPT?

See which workflows exist. Review the data of a workflow. Read form submissions. Start onboarding for a new hire. Correct or stop a running workflow. See [what you can do](https://usefulapi.io/enboarder/#uses) for the details.

### Is this an official Enboarder product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Enboarder. The server calls the Enboarder API with your own Enboarder access, so it sees only the data that your account can see.

### How do I connect Enboarder to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Enboarder by UsefulAPI** and the URL `https://enboarder.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Data region** and **Enboarder API key**. Then turn on **Enboarder by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http enboarder https://enboarder.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/enboarder/#connect).

### How do I connect Enboarder to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Enboarder by UsefulAPI** and the URL `https://enboarder.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Data region** and **Enboarder API key**. Then install **Enboarder by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Enboarder MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Data region** and **Enboarder API key**. See [Before you connect](https://usefulapi.io/enboarder/#setup) for where to find them.

### Do I put my Enboarder key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Data region** and **Enboarder API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Enboarder credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Enboarder API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Enboarder.

### Can the AI change my Enboarder data?

Yes, if you approve it. 3 of the 15 Enboarder tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`enboarder_usage_status` is free). They do not change the limits of the Enboarder API, which still apply. Each subscription covers this Enboarder server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `enboarder_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `enboarder_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `enboarder_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Enboarder tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `enboarder_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Enboarder MCP server page](https://usefulapi.io/enboarder/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
