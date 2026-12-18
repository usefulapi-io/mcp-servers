# Yuki MCP server

> Read Yuki administrations, open invoices, ledger balances, contacts and documents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Yuki).

- Server URL: https://yuki.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/yuki/

## Connect Yuki to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Yuki by UsefulAPI, URL https://yuki.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Yuki%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fyuki.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http yuki https://yuki.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install yuki@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Yuki by UsefulAPI' https://yuki.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add yuki --url https://yuki.usefulapi.io/mcp`, then `codex mcp login yuki`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Yuki by UsefulAPI, URL https://yuki.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Yuki by UsefulAPI, URL https://yuki.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://yuki.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Yuki web service access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Yuki open **Settings → Integrations → Web services** and choose **Add new API key** (needs the Management or Backoffice role; the key can be limited to one administration). Copy the key. It is used only to read your Yuki data on your behalf; revoke it in Yuki at any time.

## Example requests

- Which sales invoices are still open, and which are past their due date?
- Show the balance of every ledger account of my company on 31 December.
- What was my net revenue in the third quarter?
- Find the contact with VAT number NL123456789B01 and their open invoices.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Yuki server only.

## Tools (20)

### Read only (16)

- `yuki_list_domains`: List domains. List the Yuki domains (customer environments) this access key can reach: id, name and URL. Accountant keys reach many domains. Accounting.Domains.
- `yuki_list_administrations`: List administrations. List the administrations (companies with their own books) this access key can reach: id, name, address, Chamber of Commerce and VAT numbers, start date. Use the ids in the other tools. Accounting.Administrations.
- `yuki_list_outstanding_debtor_items`: List open sales invoices (debtors). Open items on the debtors list (unpaid sales invoices): date, description, contact, open and original amount, reference, due date. Optionally within a date range. Accounting.OutstandingDebtorItems / OutstandingDebtorItemsByDate.
- `yuki_list_outstanding_creditor_items`: List open purchase invoices (creditors). Open items on the creditors list (unpaid purchase invoices): date, description, contact, open and original amount, reference, due date. Optionally within a date range. Accounting.OutstandingCreditorItems / OutstandingCreditorItemsByDate.
- `yuki_get_gl_account_balance`: Get general ledger balances. The balance of every general ledger account of an administration on a date (yyyy-mm-dd): account code, description, amount. Accounting.GLAccountBalance.
- `yuki_list_gl_account_transactions`: List general ledger transactions. The transactions booked on one general ledger account in a date range: date, description, amount, contact, project. Get account codes from yuki\_get\_gl\_account\_scheme. Accounting.GLAccountTransactions.
- `yuki_get_net_revenue`: Get net revenue. The net revenue (turnover) of an administration in a date range, by transaction date. Accounting.NetRevenue.
- `yuki_get_gl_account_scheme`: Get chart of accounts. The general ledger accounts (chart of accounts) of an administration: code, description, type. Use the codes in yuki\_list\_gl\_account\_transactions. AccountingInfo.GetGLAccountScheme.
- `yuki_list_projects`: List projects. Projects of an administration (code, description, company, contact, period, budgets), optionally filtered. AccountingInfo.GetProjects.
- `yuki_search_contacts`: Search contacts. Search the contacts (customers and suppliers) of a domain by name, city, postcode, tag, email, website, phone, code, Chamber of Commerce number, VAT number or bank account. Returns at most 100 contacts per page; ask for the next page\_number until the reply is empty. Contact.SearchContacts.
- `yuki_list_document_folders`: List archive folders. The folders of the document archive (id, name). With an accountant key that reaches several domains, pass domain\_id so the archive of that domain is read (default: the key's only domain). Archive.DocumentFolders.
- `yuki_list_document_folder_tabs`: List archive folder tabs. The tabs inside one archive folder (id, name). Archive.DocumentFolderTabs.
- `yuki_list_documents`: List archive documents. Documents in the archive (invoices, receipts, bank statements...) with id, subject, type, contact, dates, amount. Narrow by archive folder or by document type, and by creation date range. Page with number\_of\_records and start\_record. Archive.Documents / DocumentsInFolder / DocumentsByType.
- `yuki_search_documents`: Search archive documents. Search archive documents by text in the creator, contact, subject, tag or type (or all). Optionally limit to a folder or tab and a date range. Archive.SearchDocuments.
- `yuki_get_document`: Get document. Details of one archive document by id (subject, type, contact, dates, amounts, folder). Archive.FindDocument.
- `yuki_get_document_download_url`: Get document download link. A presigned download URL for the file of one archive document (the link works for a short time; open it in a browser). Archive.DocumentDownloadUrl.

### Your UsefulAPI plan (4)

- `yuki_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `yuki_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Yuki tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `yuki_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Yuki (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `yuki_cancel_subscription`: Cancel the paid plan. Cancel every paid Yuki subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run yuki\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Yuki in Claude or ChatGPT?

Chase open sales invoices. Review open purchase invoices. Check ledger balances. Report net revenue. Find archived documents. See [what you can do](https://usefulapi.io/yuki/#uses) for the details.

### Is this an official Yuki product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Yuki. The server calls the Yuki API with your own Yuki access, so it sees only the data that your account can see.

### How do I connect Yuki to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Yuki by UsefulAPI** and the URL `https://yuki.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Yuki web service access key**. Then turn on **Yuki by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http yuki https://yuki.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/yuki/#connect).

### How do I connect Yuki to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Yuki by UsefulAPI** and the URL `https://yuki.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Yuki web service access key**. Then install **Yuki by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Yuki MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Yuki web service access key**. See [Before you connect](https://usefulapi.io/yuki/#setup) for where to find it.

### Do I put my Yuki key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Yuki web service access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Yuki credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Yuki API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Yuki.

### Can the AI change my Yuki data?

All 16 Yuki tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`yuki_usage_status` is free). They do not change the limits of the Yuki API, which still apply. Each subscription covers this Yuki server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `yuki_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `yuki_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `yuki_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Yuki tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `yuki_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Yuki MCP server page](https://usefulapi.io/yuki/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
