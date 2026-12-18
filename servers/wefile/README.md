# WeFile MCP server

> Create and save CT600 filings, generate documents, submit to HMRC and check status in WeFile. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WeFile).

- Server URL: https://wefile.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wefile/

## Connect WeFile to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WeFile by UsefulAPI, URL https://wefile.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WeFile%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwefile.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wefile https://wefile.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wefile@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WeFile by UsefulAPI' https://wefile.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wefile --url https://wefile.usefulapi.io/mcp`, then `codex mcp login wefile`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WeFile by UsefulAPI, URL https://wefile.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WeFile by UsefulAPI, URL https://wefile.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wefile.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WeFile API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in WeFile → **API Access** (developer dashboard). API access needs the WeFile Developer Package. Your key is used only to call the WeFile API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List my companies on WeFile and when each accounting period ends.
- Create a draft CT600 filing for company 2 for the year to 31 December 2025.
- Save the profit and loss figures for filing 123, then show me the computed tax.
- Check whether filing 123 was accepted by HMRC and Companies House.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WeFile server only.

## Tools (16)

### Read only (7)

- `wefile_list_companies`: List companies. List the companies in your WeFile workspace, with their WeFile company id, name, Companies House number and filing count. Start here to find the companyId for other tools.
- `wefile_get_company_periods`: Get accounting periods. Get the accounting reference date and the accounting periods of one company, with the filed flags and due dates from HMRC and Companies House. Uses Companies House data.
- `wefile_list_filings`: List filings. List the filings in your WeFile workspace: CT600 returns and Companies House accounts, with their status.
- `wefile_get_filing_status`: Get filing status. Get the overall status of a filing and its submission history. WeFile polls HMRC and Companies House first, so the result shows the latest accept or reject. Use it after wefile\_submit\_filing.
- `wefile_list_submissions`: List submissions. List the submissions made for a filing to HMRC and Companies House, with their status, HMRC IRmark and body hash. Does not poll the agencies; use wefile\_get\_filing\_status for that.
- `wefile_list_documents`: List documents. List the documents WeFile can generate for a filing (accounts, tax computation, CT600), with whether each is available now. WeFile stores no documents; generate them with wefile\_generate\_document.
- `wefile_generate_document`: Generate document. Generate one filing document from the saved filing data. PDFs come back as base64 text and iXBRL as HTML. Results over 200,000 characters are cut and marked truncated. Filings over 12 months need subPeriod 1 or 2.

### Changes data (5)

- `wefile_add_company`: Add company. Add a UK company to your WeFile workspace by its 8-character Companies House number. WeFile fills in the name and address from Companies House.
- `wefile_create_filing`: Create filing. Create a draft CT600 and Companies House filing for one company and accounting period. Nothing is sent to HMRC or Companies House yet. For an amendment of a WeFile filing, set isAmendment and amendmentOfFilingId. For an amendment of a return filed elsewhere, set isAmendment only: the draft starts empty.
- `wefile_save_filing`: Save filing. Save the figures and settings of a draft filing. Set profitLossData and balanceSheetData from the figures the user gives; WeFile computes the totals and the tax. Status in\_progress starts the payment step. Send the gateway password and the Companies House code only to wefile\_submit\_filing. Required: filingTypes, before submit.
- `wefile_delete_filing_credentials`: Delete stored credentials. Remove the stored HMRC gateway id, gateway password and Companies House code from a filing. Other fields stay. Refused while a submission is in flight.
- `wefile_submit_filing`: Submit filing. Send a filing to HMRC, Companies House or both. A live key (wf\_live\_) files a real return, so confirm the figures first; try a test key (wf\_test\_) before a live one. Pass the gateway credentials here for this call only: WeFile uses them once and does not store them. Check the result with wefile\_get\_filing\_status.

### Your UsefulAPI plan (4)

- `wefile_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wefile_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WeFile tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wefile_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WeFile (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wefile_cancel_subscription`: Cancel the paid plan. Cancel every paid WeFile subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wefile\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WeFile in Claude or ChatGPT?

Check accounting periods and due dates. Add a company and open a draft filing. Save the figures of a draft filing. Generate the filing documents. Submit a filing and check the result. See [what you can do](https://usefulapi.io/wefile/#uses) for the details.

### Is this an official WeFile product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WeFile. The server calls the WeFile API with your own WeFile access, so it sees only the data that your account can see.

### How do I connect WeFile to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WeFile by UsefulAPI** and the URL `https://wefile.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **WeFile API key**. Then turn on **WeFile by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wefile https://wefile.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wefile/#connect).

### How do I connect WeFile to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WeFile by UsefulAPI** and the URL `https://wefile.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **WeFile API key**. Then install **WeFile by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WeFile MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **WeFile API key**. See [Before you connect](https://usefulapi.io/wefile/#setup) for where to find it.

### Do I put my WeFile key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WeFile API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WeFile credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WeFile API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WeFile.

### Can the AI change my WeFile data?

Yes, if you approve it. 5 of the 12 WeFile tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wefile_usage_status` is free). They do not change the limits of the WeFile API, which still apply. Each subscription covers this WeFile server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wefile_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wefile_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wefile_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WeFile tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wefile_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WeFile MCP server page](https://usefulapi.io/wefile/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
