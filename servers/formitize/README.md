# Formitize MCP server

> Read jobs, form templates, submitted forms and assets; create and update CRM tasks in Formitize. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Formitize).

- Server URL: https://formitize.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/formitize/

## Connect Formitize to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Formitize by UsefulAPI, URL https://formitize.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Formitize%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fformitize.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http formitize https://formitize.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install formitize@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Formitize by UsefulAPI' https://formitize.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add formitize --url https://formitize.usefulapi.io/mcp`, then `codex mcp login formitize`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Formitize by UsefulAPI, URL https://formitize.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Formitize by UsefulAPI, URL https://formitize.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://formitize.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Formitize API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Formitize → **Settings → API → API Tokens**. Include the **forms read** permission: the login check reads your form templates. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which jobs are still open for this week, and who is assigned to each?
- Show me the latest submitted inspection forms for job 245.
- List the CRM tasks assigned to user 45 that are due this month.
- Create a follow-up task for client 77 and assign it to user 45.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Formitize server only.

## Tools (19)

### Read only (13)

- `formitize_list_jobs`: List jobs. List jobs (work orders). Returns unfinished jobs by default; set finished to true for finished jobs. Up to 500 per call.
- `formitize_get_job`: Get a job. Get one job by id: client, contact, title, job and order numbers, status, forms attached to the job and invoice id.
- `formitize_get_job_history`: Get job history. Get the change history of one job: edits, status changes and their times.
- `formitize_list_form_templates`: List form templates. List the form templates in the account (id, title, dates). Use the id with formitize\_get\_form\_template.
- `formitize_get_form_template`: Get a form template. Get one form template with its field layout (elements and their types).
- `formitize_list_submitted_forms`: List submitted forms. List submitted forms (form entries), newest first, 200 per page. Filter by title, job, template or modified date.
- `formitize_get_submitted_form`: Get a submitted form. Get one submitted form with its answers, the submitting user, the job and the GPS position.
- `formitize_list_asset_types`: List asset types. List the asset types (schemas) with their column names. Use the id with formitize\_list\_assets.
- `formitize_list_assets`: List assets. List the assets of one asset type, with their schema columns.
- `formitize_get_asset`: Get an asset. Get one asset by id, with its asset type schema, client, location and field values.
- `formitize_list_lookup_databases`: List lookup databases. List the lookup database tables with their column names.
- `formitize_list_tasks`: List CRM tasks. List CRM tasks with optional filters. Paginated.
- `formitize_get_task`: Get a CRM task. Get one CRM task with its related client or job and attachments.

### Changes data (2)

- `formitize_create_task`: Create a CRM task. WRITE: create a new CRM task. Each call makes a new task, so do not repeat it.
- `formitize_update_task`: Update a CRM task. WRITE: update a CRM task. Only the fields you pass change. Repeating the same call gives the same result.

### Your UsefulAPI plan (4)

- `formitize_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `formitize_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Formitize tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `formitize_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Formitize (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `formitize_cancel_subscription`: Cancel the paid plan. Cancel every paid Formitize subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run formitize\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Formitize in Claude or ChatGPT?

Check which jobs are still open. Review the newest submitted forms for a job. Read the field layout of a form template. Look up assets and lookup database tables. Follow up on CRM tasks. Create and update CRM tasks. See [what you can do](https://usefulapi.io/formitize/#uses) for the details.

### Is this an official Formitize product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Formitize. The server calls the Formitize API with your own Formitize access, so it sees only the data that your account can see.

### How do I connect Formitize to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Formitize by UsefulAPI** and the URL `https://formitize.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Formitize API token**. Then turn on **Formitize by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http formitize https://formitize.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/formitize/#connect).

### How do I connect Formitize to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Formitize by UsefulAPI** and the URL `https://formitize.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Formitize API token**. Then install **Formitize by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Formitize MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Formitize API token**. See [Before you connect](https://usefulapi.io/formitize/#setup) for where to find it.

### Do I put my Formitize key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Formitize API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Formitize credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Formitize API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Formitize.

### Can the AI change my Formitize data?

Yes, if you approve it. 2 of the 15 Formitize tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`formitize_usage_status` is free). They do not change the limits of the Formitize API, which still apply. Each subscription covers this Formitize server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `formitize_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `formitize_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `formitize_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Formitize tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `formitize_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Formitize MCP server page](https://usefulapi.io/formitize/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
