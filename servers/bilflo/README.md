# Bilflo MCP server

> Read Bilflo clients, contract jobs, contractors and reports; update jobs, terminate or reopen them. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bilflo).

- Server URL: https://bilflo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bilflo/

## Connect Bilflo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bilflo by UsefulAPI, URL https://bilflo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bilflo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbilflo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bilflo https://bilflo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bilflo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bilflo by UsefulAPI' https://bilflo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bilflo --url https://bilflo.usefulapi.io/mcp`, then `codex mcp login bilflo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bilflo by UsefulAPI, URL https://bilflo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bilflo by UsefulAPI, URL https://bilflo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bilflo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bilflo API key** and **Company ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API key on the **Credentials** page of developer.bilflo.com. The Company ID is the GUID your staffing company was given for the API (ask support@bilflo.com if you do not have it). Your key is used only to call the Bilflo API on your behalf; it is never shown to anyone.

## Example requests

- List my active clients and how many contacts each one has.
- Show contract job 5821 with its pay and bill rates.
- Run custom report 12 for January 2026.
- Terminate contract job 5821 as of 2026-11-30.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bilflo server only.

## Tools (30)

### Read only (20)

- `bilflo_list_clients`: List clients. The staffing company's clients (the customers contractors are placed with): id, business name, client code, phone, active flag. Each row carries the number of addresses and contacts; set include\_details for the full address and contact lists. Bilflo returns every client at once, so this tool filters and pages the list itself.
- `bilflo_get_client`: Get client. One client with its addresses and contacts.
- `bilflo_list_client_contacts`: List client contacts. The contacts (people at the client: name, title, phone, email, active flag) of one client.
- `bilflo_list_client_addresses`: List client addresses. The addresses (work sites and billing addresses) of one client.
- `bilflo_list_client_agreements`: List client agreements. The agreements (billing terms) on file for one client.
- `bilflo_list_client_contract_pos`: List client contract POs. The contract purchase orders of one client (PO numbers and amounts used for billing).
- `bilflo_list_client_invoice_groups`: List client invoice groups. The contract invoice groups of one client (which jobs are invoiced together).
- `bilflo_get_contract_job`: Get contract job. One contract job (a contractor placed with a client): client, contractor, title, start/end dates, status, overtime rule, timecard method, per-diem/expense/sick-time flags, workers' comp code and burden.
- `bilflo_list_job_pay_bill_items`: List job pay/bill items. The pay and bill rates (pay/bill items such as Regular, Overtime) of one contract job.
- `bilflo_list_job_approvers`: List job approvers. Who approves the timecards of one contract job.
- `bilflo_list_job_purchase_orders`: List job purchase orders. The purchase orders attached to one contract job.
- `bilflo_get_job_custom_fields`: Get job custom fields. The custom field values of one contract job.
- `bilflo_get_direct_hire`: Get direct hire. One direct hire (a permanent placement): header, fee/split data, contacts and custom fields as Bilflo returns them.
- `bilflo_get_contractor`: Get contractor. One contractor: profile (name, email, phone, address, W2/1099), jobs, checks paid, work status, benefit settings and custom fields. Social security number, date of birth and bank details are removed from the reply.
- `bilflo_get_team_member`: Get team member. One back-office team member (staffing company user): profile, roles and compensation settings. Government ids and bank details are removed.
- `bilflo_list_overtime_rules`: List overtime rules. The company's overtime rules (id, name, state). Use the ids with bilflo\_update\_contract\_job.
- `bilflo_get_company_setting`: Get company setting. One of the company's lookup lists: workers\_comp\_codes, payment\_terms, remittances, burden\_settings, benefit\_rules, states or pay\_bill\_items.
- `bilflo_list_custom_fields`: List custom fields. The company's custom fields (active and inactive) with type, requiredness per service offering and, for list fields, the selectable items.
- `bilflo_list_custom_field_items`: List custom field items. The selectable items of one custom list field (id from bilflo\_list\_custom\_fields). Items of a field named like personal data (SSN, date of birth, bank account, password) are not shown.
- `bilflo_run_report`: Run custom report. Run one of the company's saved custom reports and return its rows. Report parameters are report specific key/value pairs, for example {"Start": "2026-01-01", "End": "2026-01-31"}. Reads data only.

### Changes data (6)

- `bilflo_create_client`: Create client. WRITE: creates a new client (customer) in Bilflo with the given business name and returns its id. It is visible to the whole staffing company and used for billing, so check bilflo\_list\_clients first to avoid a duplicate.
- `bilflo_update_client`: Update client. WRITE: changes only the client fields you pass (business name, client code, phone, fax, active flag); the rest stay as they are. Setting is\_active=false deactivates the client.
- `bilflo_update_contract_job`: Update contract job. WRITE: changes only the contract job fields you pass (title, overtime rule, workers' comp code, burden, per-diem/expenses/sick-time/meal-period flags); the rest stay as they are. Pay and bill rates change payroll and invoices, so confirm values with the user. Client, contractor, dates and status cannot be changed here.
- `bilflo_terminate_contract_job`: Terminate contract job. WRITE: ends a contract job on the given date (the contractor stops being placed with the client; no more timecards are expected after it). Affects payroll and invoicing. A terminated job can be brought back with bilflo\_reopen\_contract\_job.
- `bilflo_reopen_contract_job`: Reopen contract job. WRITE: reopens a terminated contract job (like the Open Job button): the job becomes active again, the end date is cleared, the contractor is made active and the missing timecards from the reopen date's week are created. Fails if the job is not terminated or the company plan has no room for another active job.
- `bilflo_update_contractor`: Update contractor contact details. WRITE: changes only the contractor contact fields you pass (name, title, email, phone, address, company); the rest stay as they are. Tax, bank, social security number and activation are not changeable here.

### Your UsefulAPI plan (4)

- `bilflo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bilflo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bilflo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bilflo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bilflo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bilflo_cancel_subscription`: Cancel the paid plan. Cancel every paid Bilflo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bilflo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bilflo in Claude or ChatGPT?

List our clients and their contacts. Show a contract job with its pay and bill rates. Check a client's billing setup. Run a saved custom report. Update, terminate or reopen a contract job. Add or update a client. See [what you can do](https://usefulapi.io/bilflo/#uses) for the details.

### Is this an official Bilflo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bilflo. The server calls the Bilflo API with your own Bilflo access, so it sees only the data that your account can see.

### How do I connect Bilflo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bilflo by UsefulAPI** and the URL `https://bilflo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bilflo API key** and **Company ID**. Then turn on **Bilflo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bilflo https://bilflo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bilflo/#connect).

### How do I connect Bilflo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bilflo by UsefulAPI** and the URL `https://bilflo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bilflo API key** and **Company ID**. Then install **Bilflo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bilflo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bilflo API key** and **Company ID**. See [Before you connect](https://usefulapi.io/bilflo/#setup) for where to find them.

### Do I put my Bilflo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bilflo API key** and **Company ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bilflo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bilflo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bilflo.

### Can the AI change my Bilflo data?

Yes, if you approve it. 6 of the 26 Bilflo tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bilflo_usage_status` is free). They do not change the limits of the Bilflo API, which still apply. Each subscription covers this Bilflo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bilflo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bilflo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bilflo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bilflo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bilflo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bilflo MCP server page](https://usefulapi.io/bilflo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
