# Paidnice MCP server

> Read invoices, contacts, actions and replies; assign contacts and invoices in Paidnice. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Paidnice).

- Server URL: https://paidnice.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/paidnice/

## Connect Paidnice to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Paidnice by UsefulAPI, URL https://paidnice.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Paidnice%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpaidnice.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http paidnice https://paidnice.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install paidnice@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Paidnice by UsefulAPI' https://paidnice.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add paidnice --url https://paidnice.usefulapi.io/mcp`, then `codex mcp login paidnice`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Paidnice by UsefulAPI, URL https://paidnice.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Paidnice by UsefulAPI, URL https://paidnice.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://paidnice.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paidnice API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Paidnice under **Settings → General → Advanced → API Tokens**. A read-scope token covers the read tools; the two assignee tools need a write-scope token. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are overdue by more than 30 days, and who owns each contact?
- Show the late fee and reminder actions that failed this week and why.
- What did customers reply by email or SMS about invoices in the last 7 days?
- Assign all of Acme Ltd's unpaid invoices to Sarah.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Paidnice server only.

## Tools (20)

### Read only (14)

- `paidnice_get_organisation`: Get organisation. Get the Paidnice organisation behind the token: legal and display name, the connected accounting system (Xero or QuickBooks Online) and whether it is connected. Good first call.
- `paidnice_get_organisation_summary`: Get organisation summary. Get the organisation's receivables summary (totals and counts of overdue and unpaid amounts as Paidnice reports them).
- `paidnice_list_users`: List team members. List the team members of the organisation (id, email, name). Use the ids as the userId of the assignee tools.
- `paidnice_list_contacts`: List contacts. List the customers (contacts) the organisation invoices, newest first. Use search for a name, account number or contact person email. Filter by promise to pay, invoice query or payment plan status. Pass nextCursor back as cursor for more.
- `paidnice_get_contact`: Get contact. Get one customer (contact) with its contact persons, group, assigned team member and, when asked, its promises to pay, invoice queries and payment plans.
- `paidnice_check_contact_policies`: Check contact policies. Show which credit control policies Paidnice would run for a customer and why each one runs or is skipped. Read only: it does not send anything.
- `paidnice_list_invoices`: List invoices. List the sales invoices, ordered by due date (earliest first). Defaults to unpaid invoices. Filter by customer (contactId), status (unpaid, overdue, paid, all), due date range (yyyy-mm-dd), search text or promise to pay / query / plan status. Pass nextCursor back as cursor for more.
- `paidnice_get_invoice`: Get invoice. Get one invoice by its Paidnice id (a UUID from paidnice\_list\_invoices, not the invoice number): amounts, due date, status, contact, assigned team member and, when asked, promises, queries and plans.
- `paidnice_check_invoice_policies`: Check invoice policies. Show which credit control policies Paidnice would run for an invoice and why each one runs or is skipped. Read only: it does not send anything.
- `paidnice_list_actions`: List actions. List what Paidnice scheduled, sent, skipped or failed (reminders, late fees, statements, SMS, escalations and so on), newest first, with status, run dates and any error. Filter by contact, invoice, status or type.
- `paidnice_list_notes`: List notes. List collection notes written by team members, newest first, for a contact or an invoice.
- `paidnice_list_inbound_sms`: List inbound SMS. List SMS replies that customers sent back, newest first, with the matched contact and action when Paidnice found one.
- `paidnice_list_inbound_email`: List inbound email. List email replies that customers sent back, newest first, with sender, subject, the reply text Paidnice extracted and the matched contact.
- `paidnice_list_stripe_payments`: List Stripe payments. List payments taken through Stripe on the customer portal, newest first, with status, amounts, fees and the invoices each payment paid. Filter by contact, invoice, status or date range (yyyy-mm-dd).

### Changes data (2)

- `paidnice_update_contact_assignee`: Assign contact. Assign a customer (contact) to a team member, by userId from paidnice\_list\_users or by email, or unassign it with userId null. Only the contact changes; its invoices keep their own assignees. Writes to Paidnice.
- `paidnice_update_invoice_assignee`: Assign invoice. Assign an invoice to a team member, by userId from paidnice\_list\_users or by email, or unassign it with userId null. The assigned team member is notified, as when assigning in the app. Writes to Paidnice.

### Your UsefulAPI plan (4)

- `paidnice_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `paidnice_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Paidnice tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `paidnice_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Paidnice (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `paidnice_cancel_subscription`: Cancel the paid plan. Cancel every paid Paidnice subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run paidnice\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Paidnice in Claude or ChatGPT?

List invoices overdue by more than 30 days. Find which reminders failed and why. Read customer replies about invoices. Check Stripe payments and collection notes. Assign a contact to a team member. Assign an invoice and notify its owner. See [what you can do](https://usefulapi.io/paidnice/#uses) for the details.

### Is this an official Paidnice product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Paidnice. The server calls the Paidnice API with your own Paidnice access, so it sees only the data that your account can see.

### How do I connect Paidnice to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Paidnice by UsefulAPI** and the URL `https://paidnice.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Paidnice API token**. Then turn on **Paidnice by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http paidnice https://paidnice.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/paidnice/#connect).

### How do I connect Paidnice to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Paidnice by UsefulAPI** and the URL `https://paidnice.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Paidnice API token**. Then install **Paidnice by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Paidnice MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Paidnice API token**. See [Before you connect](https://usefulapi.io/paidnice/#setup) for where to find it.

### Do I put my Paidnice key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paidnice API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Paidnice credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Paidnice API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Paidnice.

### Can the AI change my Paidnice data?

Yes, if you approve it. 2 of the 16 Paidnice tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`paidnice_usage_status` is free). They do not change the limits of the Paidnice API, which still apply. Each subscription covers this Paidnice server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `paidnice_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `paidnice_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `paidnice_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Paidnice tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `paidnice_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Paidnice MCP server page](https://usefulapi.io/paidnice/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
