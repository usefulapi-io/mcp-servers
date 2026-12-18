# Számlázz.hu MCP server

> Read Számlázz.hu invoices, PDFs, receipts, taxpayers; issue, reverse and pay invoices and receipts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Számlázz.hu).

- Server URL: https://szamlazz-hu.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/szamlazz-hu/

## Connect Számlázz.hu to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Számlázz.hu by UsefulAPI, URL https://szamlazz-hu.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sz%C3%A1ml%C3%A1zz.hu%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fszamlazz-hu.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http szamlazz-hu https://szamlazz-hu.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install szamlazz-hu@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Számlázz.hu by UsefulAPI' https://szamlazz-hu.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add szamlazz-hu --url https://szamlazz-hu.usefulapi.io/mcp`, then `codex mcp login szamlazz-hu`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Számlázz.hu by UsefulAPI, URL https://szamlazz-hu.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Számlázz.hu by UsefulAPI, URL https://szamlazz-hu.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://szamlazz-hu.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Számla Agent key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Számlázz.hu as the account owner or an administrator: **Vezérlőpult** (dashboard) → scroll down to **Számla Agent kulcsok** → click the key icon. The key has full rights on that account, never expires, and can be deleted there at any time. Számla Agent is a paid add-on of Számlázz.hu (billed monthly by the number of documents issued through the API); to try the tools without real documents, switch the account to test mode first. Your key is used only to call the Számlázz.hu API on your behalf; it is never shown to anyone.

## Example requests

- Show me the details of invoice number E-2026-15, including the VAT breakdown.
- Download the PDF of invoice number E-2026-15.
- Check whether the Hungarian company with tax number 12345678 is a registered taxpayer.
- Look up receipt number NYGTA-2026-8 and tell me if it was reversed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Agent key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Agent key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Agent key, 1,000,000 tool calls / month

Each paid plan covers this Számlázz.hu server only.

## Tools (15)

### Read only (4)

- `szamlazz_get_invoice`: Get an invoice. Read the data of one issued invoice (seller, buyer, lines, totals, VAT breakdown, payments) by invoice number, order number or your external id (give exactly one; for an order number with several invoices the last one is returned). Only invoices issued in this Számlázz.hu account. Also use it to check whether an invoice exists before issuing again. Számla Agent action-szamla\_agent\_xml.
- `szamlazz_get_invoice_pdf`: Get the PDF of an invoice. Download the PDF of one issued document (invoice, pro forma, ...) by invoice number, order number or your external id (give exactly one). Returns the totals and the text of the PDF. Számla Agent action-szamla\_agent\_pdf.
- `szamlazz_check_taxpayer`: Check a Hungarian taxpayer. Look up a Hungarian taxpayer in the NAV register by the first 8 digits of the tax number (the törzsszám): whether the number is valid, the taxpayer's name, VAT status and addresses. Számla Agent action-szamla\_agent\_taxpayer (data from the NAV Online Invoice platform).
- `szamlazz_get_receipt`: Get a receipt. Read one issued receipt (nyugta) by receipt number: lines, payments, totals, whether it was reversed. Optionally the PDF. Számla Agent action-szamla\_agent\_nyugta\_get.

### Changes data (7)

- `szamlazz_create_invoice`: Issue an invoice (fiscal, cannot be undone). ISSUES a real invoice in Számlázz.hu. A final invoice is reported to NAV (Online Számla) and can only be cancelled by a reversal (szamlazz\_reverse\_invoice), never deleted. kind: invoice (default), proforma (díjbekérő; not fiscal, can be deleted with szamlazz\_delete\_proforma), prepayment (előlegszámla). The tool computes net, VAT and gross of every line from net\_unit\_price and vat\_rate. preview true builds the PDF only and creates NO document (check the reply: a returned invoice\_number means a document WAS created). This call is NEVER retried: if the result is unclear, look the invoice up (szamlazz\_get\_invoice by order\_number or external\_id) before issuing again; always send external\_id or order\_number so that you can. Setting send\_email\_to\_buyer e-mails the PDF to the buyer. Számla Agent action-xmlagentxmlfile.
- `szamlazz_reverse_invoice`: Reverse (storno) an invoice (fiscal, cannot be undone). ISSUES a reversal (storno) invoice that cancels one issued invoice. Fiscal: it is reported to NAV and cannot be undone; the original stays in the books. A reversal needs the invoice number of a real invoice. NEVER retried: if the result is unclear, check with szamlazz\_get\_invoice before trying again. Számla Agent action-szamla\_agent\_st.
- `szamlazz_delete_proforma`: Delete a pro forma invoice. DELETES one pro forma invoice (díjbekérő) by its number or by its order number (give exactly one). Only pro forma invoices can be deleted; a real invoice is never touched (use szamlazz\_reverse\_invoice). Cannot be undone. Számla Agent action-szamla\_agent\_dijbekero\_torlese.
- `szamlazz_register_payment`: Register payments on an invoice. Records 1-5 payments (kifizetés) on one of your own issued invoices or pro forma invoices, which updates its paid amount and outstanding balance. By default the payments are ADDED to the existing ones; replace\_existing true REPLACES all earlier payment entries of the invoice. Not fiscal. Számla Agent action-szamla\_agent\_kifiz.
- `szamlazz_create_receipt`: Issue a receipt (fiscal, cannot be undone). ISSUES a real HUF receipt (nyugta). Receipts are fiscal (NAV reporting) and can only be cancelled by szamlazz\_reverse\_receipt, never deleted. Give each line's whole-forint gross\_total and vat\_rate: the tool derives net, VAT and unit price (net + VAT equals gross exactly, as the vendor demands). The receipt prefix must be a receipt-only prefix (capital letters and digits, e.g. NYGTA), not an invoice prefix. call\_id is required: the vendor refuses a second receipt with the same call\_id (error 338), which protects against a duplicate. NEVER retried automatically: if the result is unclear, ask the user, then repeat the call with the SAME call\_id (error 338 means the receipt already exists; find it in Számlázz.hu). Számla Agent action-szamla\_agent\_nyugta\_create.
- `szamlazz_reverse_receipt`: Reverse (storno) a receipt (fiscal, cannot be undone). ISSUES a reversal (storno) receipt that cancels one issued receipt. Fiscal and irreversible; a receipt can be reversed once, and a reversal receipt cannot be reversed. NEVER retried: if the result is unclear, check with szamlazz\_get\_receipt before trying again. Számla Agent action-szamla\_agent\_nyugta\_storno.
- `szamlazz_send_receipt`: E-mail a receipt. E-MAILS an already issued receipt (PDF) to a customer. Without the e-mail fields, the vendor re-sends the receipt with the settings of the earlier e-mail. The e-mail cannot be recalled. Számla Agent action-szamla\_agent\_nyugta\_send.

### Your UsefulAPI plan (4)

- `szamlazz_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `szamlazz_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Számlázz.hu tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `szamlazz_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Számlázz.hu (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `szamlazz_cancel_subscription`: Cancel the paid plan. Cancel every paid Számlázz.hu subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run szamlazz\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Számlázz.hu in Claude or ChatGPT?

Read an invoice or download its PDF. Check whether a Hungarian company is a registered taxpayer. Issue an invoice. Record payments on an invoice. Reverse an invoice or delete a pro forma invoice. Look up, issue, e-mail or reverse a receipt. See [what you can do](https://usefulapi.io/szamlazz-hu/#uses) for the details.

### Is this an official Számlázz.hu product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Számlázz.hu. The server calls the Számlázz.hu API with your own Számlázz.hu access, so it sees only the data that your account can see.

### How do I connect Számlázz.hu to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Számlázz.hu by UsefulAPI** and the URL `https://szamlazz-hu.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Számla Agent key**. Then turn on **Számlázz.hu by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http szamlazz-hu https://szamlazz-hu.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/szamlazz-hu/#connect).

### How do I connect Számlázz.hu to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Számlázz.hu by UsefulAPI** and the URL `https://szamlazz-hu.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Számla Agent key**. Then install **Számlázz.hu by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Számlázz.hu MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Számla Agent key**. See [Before you connect](https://usefulapi.io/szamlazz-hu/#setup) for where to find it.

### Do I put my Számlázz.hu key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Számla Agent key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Számlázz.hu credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Számlázz.hu API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Számlázz.hu.

### Can the AI change my Számlázz.hu data?

Yes, if you approve it. 7 of the 11 Számlázz.hu tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`szamlazz_usage_status` is free). They do not change the limits of the Számlázz.hu API, which still apply. Each subscription covers this Számlázz.hu server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `szamlazz_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `szamlazz_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `szamlazz_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Számlázz.hu tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `szamlazz_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Számlázz.hu MCP server page](https://usefulapi.io/szamlazz-hu/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
