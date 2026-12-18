# Cogmento MCP server

> Read Cogmento CRM contacts, companies, deals, tasks and cases; create records and complete tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cogmento).

- Server URL: https://cogmento.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cogmento/

## Connect Cogmento to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cogmento by UsefulAPI, URL https://cogmento.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cogmento%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcogmento.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cogmento https://cogmento.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cogmento@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cogmento by UsefulAPI' https://cogmento.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cogmento --url https://cogmento.usefulapi.io/mcp`, then `codex mcp login cogmento`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cogmento by UsefulAPI, URL https://cogmento.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cogmento by UsefulAPI, URL https://cogmento.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cogmento.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cogmento API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Cogmento under **Settings → User Manager**: the API token of your user. The token acts with that user's permissions. Your token is used only to call the Cogmento API on your behalf; it is never shown to anyone.

## Example requests

- Which deals are open in my Cogmento pipeline and what are they worth?
- Find the contact Eric Smith and show their related tasks and cases.
- Create a task 'Send proposal' due 2026-11-03.
- Which tasks are overdue?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Cogmento server only.

## Tools (30)

### Read only (18)

- `cogmento_get_current_user`: Get current user. The Cogmento user this API token belongs to: id, name, email, timezone and account id.
- `cogmento_get_account`: Get account. The Cogmento account: name, country, settings, billing plan, trial days left and number of users.
- `cogmento_get_templates`: Get field templates. The field definitions (names, labels, types, options) of the account's templates for each record type: contacts, companies, deals, cases, tasks. Use it to learn the custom field names for filters, creates and field updates.
- `cogmento_list_contacts`: List contacts. List or search contacts (name, email and phone channels, company). Filter on any field, e.g. first\_name contains 'Eric'.
- `cogmento_get_contact`: Get contact. One full contact record, including its related tasks, cases, calls, events and documents.
- `cogmento_list_companies`: List companies. List or search companies (name, website, contacts).
- `cogmento_get_company`: Get company. One full company record with its contacts and related records.
- `cogmento_list_deals`: List deals. List or search deals (title, amount, close date, assigned users, products).
- `cogmento_get_deal`: Get deal. One full deal record with its contacts, products and related records.
- `cogmento_get_deal_pipeline_summary`: Get deal pipeline summary. Totals by pipeline stage: how many deals sit at each stage and what they are worth. Optional filters narrow the deals counted.
- `cogmento_aggregate_deals`: Aggregate deal values. Sums and counts deals grouped by a field (default grouping as Cogmento chooses; e.g. field=stage).
- `cogmento_list_deal_stages`: List deal contact stages. The account-wide stages a contact can be at within a deal (for example Champion or Decision maker).
- `cogmento_list_tasks`: List tasks. List or search tasks (title, due date, completion date, assigned users, linked deal/contact/case). Filter e.g. on due\_date.
- `cogmento_get_task`: Get task. One task record.
- `cogmento_list_cases`: List cases. List or search cases (support or project cases: title, close date, assigned users, deal, company).
- `cogmento_get_case`: Get case. One case record.
- `cogmento_list_products`: List products. List the product catalogue (name, prices) that deals and invoices draw on.
- `cogmento_list_calls`: List calls. The account's call records, most recent first: logged manual calls and calls placed through the browser dialer.

### Changes data (8)

- `cogmento_create_contact`: Create contact. WRITE: create a contact. Needs first and last name; email and phone are optional.
- `cogmento_create_company`: Create company. WRITE: create a company.
- `cogmento_create_deal`: Create deal. WRITE: create a deal.
- `cogmento_set_deal_contact_stage`: Set a contact's stage in a deal. WRITE: record where a contact sits in a deal (a stage from cogmento\_list\_deal\_stages). The contact is attached to the deal if it is not already.
- `cogmento_create_task`: Create task. WRITE: create a task.
- `cogmento_complete_task`: Complete task. WRITE: mark a task complete, stamping who completed it and when. A recurring task also gets its next occurrence.
- `cogmento_create_case`: Create case. WRITE: create a case.
- `cogmento_update_record_field`: Update one field of a record. WRITE: change a single field of a contact, company, deal, task or case, e.g. a deal's status or a contact's first\_name. Custom field names come from cogmento\_get\_templates. System fields (id, acl, private, timestamps) are refused.

### Your UsefulAPI plan (4)

- `cogmento_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cogmento_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cogmento tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cogmento_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cogmento (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cogmento_cancel_subscription`: Cancel the paid plan. Cancel every paid Cogmento subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cogmento\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cogmento in Claude or ChatGPT?

Review the deal pipeline. Keep follow-up tasks on track. Log a new company and deal. Update a deal. Check the account setup. See [what you can do](https://usefulapi.io/cogmento/#uses) for the details.

### Is this an official Cogmento product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cogmento. The server calls the Cogmento API with your own Cogmento access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Cogmento to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cogmento by UsefulAPI** and the URL `https://cogmento.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cogmento API token**. Then turn on **Cogmento by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cogmento https://cogmento.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cogmento/#connect).

### How do I connect Cogmento to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cogmento by UsefulAPI** and the URL `https://cogmento.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cogmento API token**. Then install **Cogmento by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cogmento MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cogmento API token**. See [Before you connect](https://usefulapi.io/cogmento/#setup) for where to find it.

### Do I put my Cogmento key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cogmento API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cogmento credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cogmento API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cogmento.

### Can the AI change my Cogmento data?

Yes, if you approve it. 8 of the 26 Cogmento tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cogmento_usage_status` is free). They do not change the limits of the Cogmento API, which still apply. Each subscription covers this Cogmento server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cogmento_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cogmento_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cogmento_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cogmento tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cogmento_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cogmento MCP server page](https://usefulapi.io/cogmento/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
