# Marmin MCP server

> Read invoices, credit notes, XML, Peppol status logs and business profiles in Marmin. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Marmin).

- Server URL: https://marmin.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/marmin/

## Connect Marmin to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Marmin by UsefulAPI, URL https://marmin.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Marmin%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmarmin.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http marmin https://marmin.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install marmin@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Marmin by UsefulAPI' https://marmin.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add marmin --url https://marmin.usefulapi.io/mcp`, then `codex mcp login marmin`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Marmin by UsefulAPI, URL https://marmin.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Marmin by UsefulAPI, URL https://marmin.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://marmin.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment**, **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Marmin open the Developer Dashboard, then Settings, then API Configuration. If you do not see that tab, ask support@marmin.ai to enable API Integration for your organization. The secret is shown after an email code. This server signs a token request with the secret and sends it only to Marmin. Marmin sandbox and production have separate credentials.

## Example requests

- List my sales invoices from this week and show the Peppol status of each.
- Why was invoice INV-001 rejected? Show the Peppol status log.
- Show the purchase invoices from supplier VAT number 100123456700003.
- Which business profiles do I have and are they onboarded?
- List the valid UAE emirate codes and tax categories.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Marmin server only.

## Tools (14)

### Read only (10)

- `marmin_list_business_profiles`: List business profiles. List the Marmin business profiles (legal entities) of this organization, with TRN, TIN, Peppol endpoint and onboarding status. Use profile\_id from the result to know which entity a document belongs to. Read-only. Limit: 30 requests/minute.
- `marmin_get_business_profile`: Get a business profile. Get one business profile by its profile\_id (for example MBP-00001): legal name, TRN, trade license, Peppol endpoint, address and onboarding status. Read-only.
- `marmin_list_documents`: List documents. List tax invoices, credit notes or proforma invoices of one kind, newest first as Marmin returns them. Each item has the number, dates, type code (380 invoice, 381 credit note, 389 self-billed, 261 self-billed credit note), parties, amounts and currency. Filter by number, party name, VAT number, status or issue date. Read-only. Limit: 60 requests/minute.
- `marmin_list_document_uuids`: List document ids created on a day. List the ids (UUIDs) of all documents of one kind that were created on one day. Use it to find new documents day by day, then read each with marmin\_get\_document. Read-only.
- `marmin_get_document`: Get a document. Get one invoice, credit note or proforma invoice by id: parties, lines, tax breakdown, totals (also in AED) and meta\_info.peppol\_status (overall\_status PENDING, APPROVED, REJECTED or VALIDATION\_FAILED, with validation\_results). Read-only.
- `marmin_get_document_xml`: Get the UBL XML of a document. Get the UAE e-invoicing XML (UBL 2.1, PINT AE) of an invoice or credit note. Long XML is cut by the server's result size limit. Read-only.
- `marmin_get_peppol_status`: Get the Peppol status of a document. Get the current Peppol transmission snapshot of an invoice or credit note: the billing leg (toC3, to the buyer's access point) and the tax-reporting leg (toC5, to the FTA), each with status and transmission errors, plus validation results. The XML copies are left out. Needs Phase 2 in the Marmin subscription (else HTTP 404). Read-only.
- `marmin_get_peppol_status_log`: Get the Peppol status log of a document. Get the time-ordered Peppol events of a sales invoice, sales credit note or purchase credit note (DOCUMENT\_CREATED, DOCUMENT\_SUBMITTED, VALIDATION\_SUCCESS and so on) with a message each. Use it to see why a document was rejected. The XML copies are left out. Read-only.
- `marmin_get_register_entry`: Get a register entry. Get one document register entry (the sales or purchase register of a business profile) by its id, including the linked document\_id for e-invoices. Read-only.
- `marmin_get_codelist`: Get a code list. Get a Marmin code list: valid values for invoice fields, for example tax-categories, unit-of-measure-codes, uae-subdivisions (emirate codes), currencies, credit-note-reason-codes, payment-means-modes, tax-exemption-reason-codes. Read-only.

### Your UsefulAPI plan (4)

- `marmin_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `marmin_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Marmin tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `marmin_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Marmin (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `marmin_cancel_subscription`: Cancel the paid plan. Cancel every paid Marmin subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run marmin\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Marmin in Claude or ChatGPT?

Check the Peppol status of this week's invoices. Find out why an invoice was rejected. Review the purchase invoices of one supplier. Read the UBL XML of an e-invoice. Check the business profiles and their onboarding. See [what you can do](https://usefulapi.io/marmin/#uses) for the details.

### Is this an official Marmin product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Marmin. The server calls the Marmin API with your own Marmin access, so it sees only the data that your account can see.

### How do I connect Marmin to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Marmin by UsefulAPI** and the URL `https://marmin.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment**, **Client ID** and **Client Secret**. Then turn on **Marmin by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http marmin https://marmin.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/marmin/#connect).

### How do I connect Marmin to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Marmin by UsefulAPI** and the URL `https://marmin.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment**, **Client ID** and **Client Secret**. Then install **Marmin by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Marmin MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment**, **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/marmin/#setup) for where to find them.

### Do I put my Marmin key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment**, **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Marmin credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Marmin API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Marmin.

### Can the AI change my Marmin data?

All 10 Marmin tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`marmin_usage_status` is free). They do not change the limits of the Marmin API, which still apply. Each subscription covers this Marmin server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `marmin_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `marmin_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `marmin_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Marmin tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `marmin_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Marmin MCP server page](https://usefulapi.io/marmin/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
