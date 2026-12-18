# FreeAgent MCP server

> Read FreeAgent contacts, invoices, bills, banking and reports; add contacts, draft invoices, time. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FreeAgent).

- Server URL: https://freeagent.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freeagent/

## Connect FreeAgent to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FreeAgent by UsefulAPI, URL https://freeagent.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FreeAgent%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreeagent.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freeagent https://freeagent.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freeagent@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FreeAgent by UsefulAPI' https://freeagent.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freeagent --url https://freeagent.usefulapi.io/mcp`, then `codex mcp login freeagent`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FreeAgent by UsefulAPI, URL https://freeagent.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FreeAgent by UsefulAPI, URL https://freeagent.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freeagent.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your FreeAgent account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your contacts, invoices, bills, expenses, bank accounts and transactions, projects, timeslips and reports. It can create and update contacts, create draft invoices (never sent) and log timeslips when you ask it to. It can also write off an overdue invoice or explain a bank transaction, always in two steps: a preview first, then a separate confirmed write. It never deletes anything. It can do only what your FreeAgent user is allowed to do. You can revoke access any time in FreeAgent (Settings → Approved apps).

## Example requests

- Which sales invoices are overdue and who owes me?
- What are my upcoming tax deadlines and the amounts due?
- Show my profit and loss for this financial year so far.
- Which bank transactions still need to be explained?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FreeAgent server only.

## Tools (36)

### Read only (23)

- `freeagent_get_company`: Get the company. Fetch the FreeAgent company these credentials belong to — name, type (e.g. UkLimitedCompany), currency, start date and VAT registration status. A cheap way to confirm the setup works.
- `freeagent_get_current_user`: Get the current user. Fetch the FreeAgent user the token acts as, including their URL (needed for freeagent\_create\_timeslip) and permission level.
- `freeagent_get_tax_timeline`: Get the tax timeline. List upcoming tax deadlines and amounts due — VAT returns, corporation tax, self assessment and so on.
- `freeagent_list_contacts`: List contacts. List contacts (clients and suppliers), with their account balance.
- `freeagent_get_contact`: Get one contact. Fetch a single contact by id or URL.
- `freeagent_list_invoices`: List invoices. List sales invoices, optionally for one contact or project, filtered by status. A page too large for one reply returns the rows that fit and pagination.continue (page, per\_page, skip, check) for the rest; attachment download links are left out (freeagent\_get\_attachment).
- `freeagent_get_invoice`: Get one invoice. Fetch a single invoice by id or URL, with its line items, totals, due and paid values.
- `freeagent_get_credit_note`: Get one credit note. Fetch a single sales credit note by id or URL, with its contact, dates, reference, status and values (negative).
- `freeagent_list_bills`: List bills. List supplier bills (purchases), optionally by date range, contact or project, filtered by status. A page too large for one reply returns the rows that fit and pagination.continue (page, per\_page, skip, check) for the rest; attachment download links are left out (freeagent\_get\_attachment).
- `freeagent_list_expenses`: List expenses. List expense claims (out-of-pocket spending and mileage), optionally by date range or project.
- `freeagent_list_bank_accounts`: List bank accounts. List bank, credit-card and PayPal accounts with their current balances. Use an account's URL with freeagent\_list\_bank\_transactions.
- `freeagent_list_bank_transactions`: List bank transactions. List the transactions on one bank account, e.g. view=unexplained for what still needs reconciling. A page too large for one reply returns the rows that fit and pagination.continue (page, per\_page, skip, check) for the rest; attachment download links are left out (freeagent\_get\_attachment).
- `freeagent_list_bank_transaction_explanations`: List bank transaction explanations. List the explanations (category, amounts, VAT, linked bill/invoice/transfer) on one bank account, by date. Each one names its bank\_transaction. Use it when a transaction in freeagent\_list\_bank\_transactions has more explanations than one reply holds. A page too large for one reply returns the rows that fit and pagination.continue (page, per\_page, skip, check) for the rest; attachment download links are left out (freeagent\_get\_attachment).
- `freeagent_get_attachment`: Get one attachment. Fetch one file attachment (a bill's or a bank transaction explanation's receipt) by id or URL: file name, type, size, description and fresh download links (content\_src, thumbnails) with their expiry (expires\_at). Lists leave the links out because they expire.
- `freeagent_list_projects`: List projects. List projects, optionally for one contact.
- `freeagent_list_tasks`: List tasks. List project tasks with their billing rates, optionally for one project. A task's URL is needed for freeagent\_create\_timeslip.
- `freeagent_list_timeslips`: List timeslips. List logged time, optionally by date range, user, task or project; view=unbilled for time not yet invoiced.
- `freeagent_receivables_report`: Receivables aging report. Who owes money and for how long (aged debtors), computed here in ONE call from every open or overdue invoice: per contact, the amount still due (due\_value) split into not yet due, 1-30, 31-60, 61-90 and over 90 days past due\_on, the overdue total and the oldest overdue days; contacts with the most money overdue first; plus totals and the 25 most overdue invoices. One currency per report. Reads at most 3,000 invoices; complete is false when there were more. FreeAgent: GET /v2/invoices?view=open\_or\_overdue. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `freeagent_project_report`: Project time and money report. Per project for \[from, to\], computed here in ONE call from the projects, tasks, timeslips and invoices: hours logged, billable hours and their value at the task rate (the project rate when the task has none; day rates use hours\_per\_day; a timeslip of an unknown task counts its hours only), the part not yet invoiced (unbilled), net invoiced (invoices dated in the period, drafts left out), and the budget used by the period. Each row is in its project's currency; totals add one currency. Projects with the most money first. Reads at most 1,000 projects, 1,000 tasks, 5,000 timeslips and 3,000 invoices; complete is false when there were more. FreeAgent: GET /v2/projects, /v2/tasks, /v2/timeslips, /v2/invoices. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `freeagent_get_profit_and_loss`: Get profit and loss. Profit and loss summary — income, expenses, operating and retained profit — for a date range or an accounting period (defaults to the current year to date).
- `freeagent_get_balance_sheet`: Get the balance sheet. Balance sheet — capital and current assets, liabilities and owners' equity — as at a date (default today).
- `freeagent_get_trial_balance`: Get the trial balance. Trial balance summary — each ledger category's total — for a date range, or up to a date (default today).
- `freeagent_list_estimates`: List estimates. List estimates, quotes and proposals, with optional status and date filters.

### Changes data (9)

- `freeagent_create_contact`: Create a contact. Create a client or supplier contact. Give either organisation\_name, or first\_name and last\_name.
- `freeagent_update_contact`: Update a contact. Update fields on an existing contact; only the fields you pass change. status=Hidden hides it (reversible with Active).
- `freeagent_create_draft_estimate`: Create a draft estimate. Save one estimate, quote or proposal in Draft status for review in FreeAgent.
- `freeagent_create_draft_invoice`: Create a draft invoice. Create a sales invoice in DRAFT status. Nothing is sent to the customer and nothing is posted as income until it is marked sent in FreeAgent; a draft can be edited or discarded there.
- `freeagent_create_timeslip`: Log a timeslip. Log time against a project task for a user. Get the user from freeagent\_get\_current\_user and the task from freeagent\_list\_tasks. Editable or removable in FreeAgent afterwards.
- `freeagent_start_timer`: Start a timeslip timer. Start a live FreeAgent timer. Give project + task (freeagent\_list\_tasks lists tasks, each with its project URL): the server starts the timer on a 0-hour timeslip of that user, project, task and date (default user: the signed-in user). It reuses such a 0-hour timeslip if one exists, else it creates one. Or give timeslip to start the timer of an existing timeslip; its hours so far are kept. If a timer already runs on the same project and task for that user, that timeslip is returned and nothing new is created. Timers on other tasks are listed in timers\_running\_before and are not stopped by this server. Stop with freeagent\_stop\_timer.
- `freeagent_stop_timer`: Stop a timeslip timer. Stop a running FreeAgent timer. FreeAgent adds the timed hours to the timeslip and keeps it. Without timeslip, the server stops the one running timer of the signed-in user (it refuses when none or several run, and lists them).
- `freeagent_write_off_invoice`: Write off an overdue invoice. WRITE: preview, then write off the remaining balance of a sent, overdue sales invoice (FreeAgent's mark\_as\_cancelled: the invoice becomes Written-off or Part written-off). First call without confirm: it returns the plan and a preview\_hash; show it to the user. After approval call again with confirm:true, that preview\_hash and the same operation\_id. One operation\_id writes off at most once; a changed invoice refuses the write. FreeAgent's API has no category or reason for a write-off, and a sent invoice that is not yet due cannot be cancelled through the API.
- `freeagent_explain_bank_transaction`: Explain a bank transaction. WRITE: preview, then explain (reconcile) part or all of a bank transaction as a sales invoice receipt, a bill payment, or a booking to an accounting category (with description and optional VAT rate). Checks the unexplained amount, the sign (money in / out), the invoice or bill balance and the currency before anything is written. First call without confirm: it returns the plan and a preview\_hash; show it to the user. After approval call again with confirm:true, that preview\_hash and the same operation\_id. One operation\_id creates at most one explanation.

### Your UsefulAPI plan (4)

- `freeagent_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freeagent_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FreeAgent tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freeagent_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FreeAgent (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freeagent_cancel_subscription`: Cancel the paid plan. Cancel every paid FreeAgent subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freeagent\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FreeAgent in Claude or ChatGPT?

Find overdue sales invoices and who owes you. Check upcoming tax deadlines and amounts due. Review profit and loss and the balance sheet. Find bank transactions that still need explaining. Check unbilled time and draft an invoice. Log time on a project task. See [what you can do](https://usefulapi.io/freeagent/#uses) for the details.

### Is this an official FreeAgent product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FreeAgent. The server calls the FreeAgent API with your own FreeAgent access, so it sees only the data that your account can see.

### How do I connect FreeAgent to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FreeAgent by UsefulAPI** and the URL `https://freeagent.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **FreeAgent** login page: sign in and approve the access. Then turn on **FreeAgent by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freeagent https://freeagent.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freeagent/#connect).

### How do I connect FreeAgent to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FreeAgent by UsefulAPI** and the URL `https://freeagent.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **FreeAgent** login page: sign in and approve the access. Then install **FreeAgent by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FreeAgent MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A FreeAgent account. You sign in to FreeAgent and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your FreeAgent account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FreeAgent credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FreeAgent API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in FreeAgent at any time.

### Can the AI change my FreeAgent data?

Yes, if you approve it. 9 of the 32 FreeAgent tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freeagent_usage_status` is free). They do not change the limits of the FreeAgent API, which still apply. Each subscription covers this FreeAgent server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freeagent_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freeagent_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freeagent_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FreeAgent tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freeagent_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FreeAgent MCP server page](https://usefulapi.io/freeagent/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
