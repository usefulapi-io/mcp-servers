# ExpenseOnDemand MCP server

> Read exports, payroll totals and users; add, update or deactivate employees in ExpenseOnDemand. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ExpenseOnDemand).

- Server URL: https://expenseondemand.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/expenseondemand/

## Connect ExpenseOnDemand to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ExpenseOnDemand by UsefulAPI, URL https://expenseondemand.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ExpenseOnDemand%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fexpenseondemand.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http expenseondemand https://expenseondemand.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install expenseondemand@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ExpenseOnDemand by UsefulAPI' https://expenseondemand.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add expenseondemand --url https://expenseondemand.usefulapi.io/mcp`, then `codex mcp login expenseondemand`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ExpenseOnDemand by UsefulAPI, URL https://expenseondemand.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ExpenseOnDemand by UsefulAPI, URL https://expenseondemand.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://expenseondemand.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API subscription key (Ocp-Apim-Subscription-Key)**, **ClientID** and **ClientKey (primary or secondary)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the subscription key on the ExpenseOnDemand developer portal (developer.expenseondemand.com) and subscribe to the products you need. Find the ClientID and ClientKey in the ExpenseOnDemand app for the subscription. Your values are used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which expense claims were approved this month, grouped by cost centre?
- Export last week's new accounting items for report 12.
- Add a new employee, Sam Lee, as a Claimant with approver manager@acme.com.
- Show the payroll totals per employee for this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ExpenseOnDemand server only.

## Tools (19)

### Read only (8)

- `expenseondemand_export_accounting`: Export accounting data. Fetch approved expense data for an accounting integration, filtered by report, date range, category, claimant, cost centre, grade and payment type. Reads data only; the POST carries the filter body.
- `expenseondemand_get_payroll_export`: Get payroll export. Get the total approved expense amount per employee for payroll: name, email, expense count and total amount.
- `expenseondemand_list_export_templates`: List export templates. List the export report types configured for the subscription, with their report ids and fields. Use a reportId as exportReportId in expenseondemand\_export\_accounting.
- `expenseondemand_list_expense_categories`: List expense categories. List the expense categories of the subscription with id, name, active flag and base category id.
- `expenseondemand_list_grades`: List grades. List the employee grades of the subscription with id, name and active flag.
- `expenseondemand_list_customers`: List customers. List the customers of the subscription with id, name, codes and active flag.
- `expenseondemand_list_cost_centres`: List cost centres. List the cost centres of the subscription with id, name, codes and active flag.
- `expenseondemand_list_users`: List users. List the users (employees) of the subscription with email, name, status (1 Active, 2 Inactive, 3 NotInvited, 4 Pending, 5 Deleted), role and approver email.

### Changes data (7)

- `expenseondemand_add_customer`: Add a customer. Add a customer to the subscription. The id is generated by ExpenseOnDemand. Creates a new record each call.
- `expenseondemand_update_customer`: Update a customer. Update an existing customer by id. Send every field you want to keep: the vendor may clear fields you leave out, so read the record first with expenseondemand\_list\_customers.
- `expenseondemand_add_cost_centre`: Add a cost centre. Add a cost centre to the subscription. The id is generated by ExpenseOnDemand. Creates a new record each call.
- `expenseondemand_update_cost_centre`: Update a cost centre. Update an existing cost centre by id. Send every field you want to keep: the vendor may clear fields you leave out, so read the record first with expenseondemand\_list\_cost\_centres.
- `expenseondemand_add_employee`: Invite an employee. Add an employee to the subscription. ExpenseOnDemand treats the new employee as invited. Creates a record each call, so check expenseondemand\_list\_users first.
- `expenseondemand_update_employee`: Update an employee. Update an existing employee, identified by email. Send every field you want to keep: the vendor may clear fields you leave out, so read the record first with expenseondemand\_list\_users.
- `expenseondemand_deactivate_employee`: Deactivate an employee. Deactivate an employee by email, so they can no longer submit or approve expenses.

### Your UsefulAPI plan (4)

- `expenseondemand_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `expenseondemand_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ExpenseOnDemand tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `expenseondemand_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ExpenseOnDemand (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `expenseondemand_cancel_subscription`: Cancel the paid plan. Cancel every paid ExpenseOnDemand subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run expenseondemand\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ExpenseOnDemand in Claude or ChatGPT?

Export approved expenses for accounting. Get payroll totals per employee. Read categories, cost centres and grades. Invite a new employee. Update or deactivate an employee. Add or update a customer. See [what you can do](https://usefulapi.io/expenseondemand/#uses) for the details.

### Is this an official ExpenseOnDemand product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ExpenseOnDemand. The server calls the ExpenseOnDemand API with your own ExpenseOnDemand access, so it sees only the data that your account can see.

### How do I connect ExpenseOnDemand to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ExpenseOnDemand by UsefulAPI** and the URL `https://expenseondemand.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API subscription key (Ocp-Apim-Subscription-Key)**, **ClientID** and **ClientKey (primary or secondary)**. Then turn on **ExpenseOnDemand by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http expenseondemand https://expenseondemand.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/expenseondemand/#connect).

### How do I connect ExpenseOnDemand to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ExpenseOnDemand by UsefulAPI** and the URL `https://expenseondemand.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API subscription key (Ocp-Apim-Subscription-Key)**, **ClientID** and **ClientKey (primary or secondary)**. Then install **ExpenseOnDemand by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ExpenseOnDemand MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API subscription key (Ocp-Apim-Subscription-Key)**, **ClientID** and **ClientKey (primary or secondary)**. See [Before you connect](https://usefulapi.io/expenseondemand/#setup) for where to find them.

### Do I put my ExpenseOnDemand key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API subscription key (Ocp-Apim-Subscription-Key)**, **ClientID** and **ClientKey (primary or secondary)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ExpenseOnDemand credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ExpenseOnDemand API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ExpenseOnDemand.

### Can the AI change my ExpenseOnDemand data?

Yes, if you approve it. 7 of the 15 ExpenseOnDemand tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`expenseondemand_usage_status` is free). They do not change the limits of the ExpenseOnDemand API, which still apply. Each subscription covers this ExpenseOnDemand server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `expenseondemand_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `expenseondemand_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `expenseondemand_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ExpenseOnDemand tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `expenseondemand_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ExpenseOnDemand MCP server page](https://usefulapi.io/expenseondemand/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
