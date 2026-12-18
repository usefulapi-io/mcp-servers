# Getfly CRM MCP server

> Customers, opportunities, orders, tickets and tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Getfly CRM).

- Server URL: https://getfly-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/getfly-crm/

## Connect Getfly CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Getfly CRM by UsefulAPI, URL https://getfly-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Getfly%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgetfly-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http getfly-crm https://getfly-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install getfly-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Getfly CRM by UsefulAPI' https://getfly-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add getfly-crm --url https://getfly-crm.usefulapi.io/mcp`, then `codex mcp login getfly-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Getfly CRM by UsefulAPI, URL https://getfly-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Getfly CRM by UsefulAPI, URL https://getfly-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://getfly-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Getfly CRM address** and **Getfly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your address is the part before **.getflycrm.com**. An admin finds the API key in Getfly CRM → **Settings → Integration → Other software integration → Getfly API Key**. Use a dedicated integration key where your account permits it. Requested customer, contact, opportunity, order, ticket and task data passes to your chosen AI client and its LLM provider. When requested, tools can create or update customer records, create opportunities or change their stages and comments, create tickets and create or complete tasks. Getfly may notify assigned users or followers. Disable or regenerate the API key in Getfly to stop vendor access; regenerating the company key also disconnects its other integrations. Billing follows the verified Getfly company address; rotating its key keeps that identity.

## Example requests

- Which customers were added to Getfly CRM this week?
- Show the open opportunities in my main sales campaign and their stages.
- List my sales orders from last month that are still unpaid.
- Create a task for Linh to call customer KH/2025/000123 tomorrow.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Getfly company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Getfly company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Getfly company, 1,000,000 tool calls / month

Each paid plan covers this Getfly CRM server only.

## Tools (33)

### Read only (21)

- `getfly_list_users`: List users. List the Getfly CRM users (employees): user id, name, department, email, phone. Use the user\_name (login name) for the recipient/manager arguments of the create tools. Filters: user\_id, contact\_name, email, contact\_mobile, valid (1 = active users).
- `getfly_get_user`: Get user. One user by id or by login name (exactly one of user\_id and user\_username).
- `getfly_list_accounts`: List customers. List customers (accounts, i.e. companies or individuals) with code, name, phone, email, address, type, source, relationship, manager, total revenue and contacts. Filters: id, account\_code, account\_name, phone\_office, email, account\_type, account\_source, relation\_id, industry, billing\_address\_street, created\_at, updated\_at (gte/lte/between), account\_manager (user id), sale\_order\_status. Newest first.
- `getfly_get_account`: Get customer. One customer by its customer code (account\_code, e.g. KH/2025/000001): full profile with contacts, custom fields, type, source, industry, manager and revenue.
- `getfly_list_campaigns`: List campaigns. List sales campaigns (opportunity pipelines): campaign code and name, responsible user, lock state, related users and the pipeline stages (status ids and names).
- `getfly_get_campaign_stages`: Get campaign stages. The pipeline stages of one campaign (status id, name and how many opportunities are in each). Pass exactly one of campaign\_id and campaign\_code.
- `getfly_list_opportunities`: List opportunities. List sales opportunities (deals in a campaign pipeline) with code, name, stage, probability, handler, customer and campaign. Filter by campaign with the campaign\_code argument.
- `getfly_get_opportunity`: Get opportunity. One opportunity by its code (e.g. CH2284): stage, probability, handler, customer and campaign.
- `getfly_list_opportunity_comments`: List opportunity comments. The discussion (comments) on an opportunity: author, text and time.
- `getfly_list_products`: List products. List products and services with code, name, category, unit, retail/wholesale/online price, sale price, VAT and dates.
- `getfly_get_product`: Get product. One product by its code (e.g. SP.00192): prices, unit, category, VAT, variants and custom fields.
- `getfly_list_sale_orders`: List sales orders. List sales orders with code, customer, amounts, discount, VAT, status, payment status, assigned user and line items. Filters: id, order\_date, created\_at, updated\_at (eq, gte, lte, between). Newest first.
- `getfly_get_sale_order`: Get sales order. One sales order by its order code: status, payment status, amounts, customer, line items, shipping info and custom fields. Add payment\_periods to fields to include the payment schedule.
- `getfly_list_tickets`: List support tickets. List support tickets with code, title, content, category, customer and custom fields.
- `getfly_get_ticket`: Get support ticket. One support ticket by its ticket code.
- `getfly_list_ticket_comments`: List ticket comments. The discussion (comments) on a support ticket: author, text and time.
- `getfly_list_ticket_categories`: List ticket categories. The support ticket categories (id and name). Use a name as cate\_name when creating a ticket.
- `getfly_list_ticket_statuses`: List ticket statuses. The support ticket statuses (id and name). Use a name as status\_name when creating a ticket.
- `getfly_list_tasks`: List tasks. List tasks with code, name, start/end time, status, progress, assignee, project and related customers.
- `getfly_get_task`: Get task. One task by its task code: status, progress, assignee, project, dates and custom fields.
- `getfly_list_funds`: List funds. List the cash/bank funds (accounts for receipts and payments) with id, name, parent, level and financial account.

### Changes data (8)

- `getfly_create_account`: Create customer. WRITE: Create a new customer (account) in Getfly CRM. The customer code must be unique (leave it out to let Getfly generate one). Type, source, industry, relationship, country, province, district and ward are given by NAME and must match the names configured in Getfly. Optionally adds one primary contact. Creating records may trigger the workflows and notifications set up in the CRM.
- `getfly_update_account`: Update customer. WRITE: Update fields of an existing customer, found by its current customer code. Send only the fields to change. Names (relationship, country, province...) must match those configured in Getfly. Contacts and the type/source/industry lists are not editable here.
- `getfly_create_opportunity`: Create opportunity. WRITE: Create a sales opportunity in a campaign for a customer and assign it to a user. Creates (or links) the customer and contact from the details given. The assigned user and the campaign rules may be notified by Getfly.
- `getfly_move_opportunity_stage`: Move opportunity to a pipeline stage. WRITE: Move an opportunity to another stage of its campaign pipeline, without changing anything else. Identify the opportunity by code (or id) and the campaign by code (or id); the new stage by name (or status id) from getfly\_get\_campaign\_stages. Won/lost/cancelled results are not set here.
- `getfly_add_opportunity_comment`: Add opportunity comment. WRITE: Post a comment in the discussion of an opportunity, as the given user. Other users following the opportunity may be notified.
- `getfly_create_ticket`: Create support ticket. WRITE: Create a support ticket, optionally for a customer. Category and status are given by NAME and must match the names configured in Getfly (getfly\_list\_ticket\_categories, getfly\_list\_ticket\_statuses). The content may contain HTML. Getfly may notify the support team.
- `getfly_create_task`: Create task. WRITE: Create a task, optionally in a project, assigned to a user and linked to a customer. Project and task type are given by NAME and must exist in Getfly; users by login name. The assignee may be notified by Getfly.
- `getfly_complete_task`: Complete task. WRITE: Mark a task as completed, by its task code.

### Your UsefulAPI plan (4)

- `getfly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `getfly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Getfly CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `getfly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Getfly CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `getfly_cancel_subscription`: Cancel the paid plan. Cancel every paid Getfly CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run getfly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Getfly CRM in Claude or ChatGPT?

Review sales opportunities. Find unpaid sales orders. Create a requested follow-up task. Move an opportunity to another stage. See [what you can do](https://usefulapi.io/getfly-crm/#uses) for the details.

### Is this an official Getfly CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Getfly CRM. The server calls the Getfly CRM API with your own Getfly CRM access, so it sees only the data that your account can see.

### How do I connect Getfly CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Getfly CRM by UsefulAPI** and the URL `https://getfly-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Getfly CRM address** and **Getfly API key**. Then turn on **Getfly CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http getfly-crm https://getfly-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/getfly-crm/#connect).

### How do I connect Getfly CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Getfly CRM by UsefulAPI** and the URL `https://getfly-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Getfly CRM address** and **Getfly API key**. Then install **Getfly CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Getfly CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Getfly CRM address** and **Getfly API key**. See [Before you connect](https://usefulapi.io/getfly-crm/#setup) for where to find them.

### Do I put my Getfly CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Getfly CRM address** and **Getfly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Getfly CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Getfly CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Getfly CRM.

### Can the AI change my Getfly CRM data?

Yes, if you approve it. 8 of the 29 Getfly CRM tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`getfly_usage_status` is free). They do not change the limits of the Getfly CRM API, which still apply. Each subscription covers this Getfly CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `getfly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `getfly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `getfly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Getfly CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `getfly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Getfly CRM MCP server page](https://usefulapi.io/getfly-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
