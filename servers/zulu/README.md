# Zulu MCP server

> Read invoices, payments and customers; create drafts and record payments in Zulu. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zulu).

- Server URL: https://zulu.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zulu/

## Connect Zulu to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zulu by UsefulAPI, URL https://zulu.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zulu%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzulu.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zulu https://zulu.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zulu@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zulu by UsefulAPI' https://zulu.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zulu --url https://zulu.usefulapi.io/mcp`, then `codex mcp login zulu`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zulu by UsefulAPI, URL https://zulu.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zulu by UsefulAPI, URL https://zulu.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zulu.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zulu API key** and **Business ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Zulu under **Settings → API keys**, with the smallest role that does the job. Zulu shows the key only once. API keys need the **Scale** plan. Your key is used only to call the Zulu API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are overdue, and how much is outstanding in total?
- Create a draft invoice for Globex Ireland with two shelving units, using the next invoice number.
- Record a bank transfer of 147.60 against invoice INV-0041.
- Show me the customers that have no primary e-mail address.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zulu server only.

## Tools (17)

### Read only (9)

- `zulu_get_business`: Get the business. Get the business the API key belongs to: name, details and VAT number.
- `zulu_get_plan`: Get the plan and usage. Get the business's plan, its limits and current usage, such as e-mails sent today.
- `zulu_list_invoices`: List invoices. List invoices and credit notes, newest first. Filter by status, type, customer, overdue or part-paid.
- `zulu_get_invoice`: Get an invoice. Get one invoice or credit note by id, with its items, totals, amount due and status.
- `zulu_get_invoice_summary`: Get the invoice summary. Get totals per currency: outstanding, overdue, and paid and issued this month and last month.
- `zulu_next_invoice_number`: Suggest the next invoice number. Suggest the next free invoice or credit note number in the business's format.
- `zulu_list_invoice_payments`: List payments received. List payments received against invoices, newest first. Pass invoice\_id to list one invoice's payments.
- `zulu_list_invoice_sends`: List invoice e-mails. List when invoices were e-mailed, to whom, and the delivery status. Read only: this tool sends nothing.
- `zulu_list_customers`: List customers. List customers (contacts) with their e-mails, phones and addresses. Search by name, or pass id for one customer.

### Changes data (4)

- `zulu_create_customer`: Create a customer. Create a customer with its e-mails, phones and addresses in one request.
- `zulu_update_customer`: Update a customer. Change a customer's name, company or VAT number. Fields you leave out stay as they are.
- `zulu_create_invoice_draft`: Create a draft invoice. Create a draft invoice. A draft can be edited later in Zulu. It is not issued and not e-mailed. Zulu works out totals and VAT.
- `zulu_record_invoice_payment`: Record a payment. Record money received against an open invoice, in full or in part. It cannot be more than the amount due.

### Your UsefulAPI plan (4)

- `zulu_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zulu_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zulu tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zulu_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zulu (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zulu_cancel_subscription`: Cancel the paid plan. Cancel every paid Zulu subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zulu\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zulu in Claude or ChatGPT?

Find overdue invoices. Check who received an invoice e-mail. Create a draft invoice. Record a bank transfer. See [what you can do](https://usefulapi.io/zulu/#uses) for the details.

### Is this an official Zulu product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zulu. The server calls the Zulu API with your own Zulu access, so it sees only the data that your account can see.

### How do I connect Zulu to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zulu by UsefulAPI** and the URL `https://zulu.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zulu API key** and **Business ID**. Then turn on **Zulu by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zulu https://zulu.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zulu/#connect).

### How do I connect Zulu to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zulu by UsefulAPI** and the URL `https://zulu.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zulu API key** and **Business ID**. Then install **Zulu by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zulu MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zulu API key** and **Business ID**. See [Before you connect](https://usefulapi.io/zulu/#setup) for where to find them.

### Do I put my Zulu key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zulu API key** and **Business ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zulu credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zulu API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zulu.

### Can the AI change my Zulu data?

Yes, if you approve it. 4 of the 13 Zulu tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zulu_usage_status` is free). They do not change the limits of the Zulu API, which still apply. Each subscription covers this Zulu server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zulu_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zulu_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zulu_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zulu tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zulu_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zulu MCP server page](https://usefulapi.io/zulu/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
