# iFirma MCP server

> Read invoices and contractors; issue invoices, record payments, e-mail or send to KSeF in iFirma. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by iFirma).

- Server URL: https://ifirma.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ifirma/

## Connect iFirma to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name iFirma by UsefulAPI, URL https://ifirma.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=iFirma%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fifirma.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ifirma https://ifirma.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ifirma@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'iFirma by UsefulAPI' https://ifirma.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ifirma --url https://ifirma.usefulapi.io/mcp`, then `codex mcp login ifirma`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name iFirma by UsefulAPI, URL https://ifirma.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name iFirma by UsefulAPI, URL https://ifirma.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ifirma.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **iFirma login** and **API key "faktura"**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Activate the API and generate the keys in ifirma.pl → **Narzędzia → API** (the account needs super-account rights). The **faktura** key is required. The **abonent** key is optional: it only adds the accounting month and API limit tools. Keys are hexadecimal text such as `EAB0D8ACF3308F3B`. They are used only to sign requests to the iFirma API on your behalf and are never shown to anyone.

## Example requests

- Which invoices from this month are still unpaid?
- Create a domestic invoice for ACME sp. z o.o. for 10 hours of consulting at 200 PLN net.
- Record a payment of 1,230 PLN for invoice FV 12/2026.
- How many API calls do I have left this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this iFirma server only.

## Tools (17)

### Read only (6)

- `ifirma_get_api_limit`: Get API limit. How many iFirma API requests the account has used (LimitWykorzystany) and was granted (LimitPrzyznany). Needs the optional abonent key.
- `ifirma_get_accounting_month`: Get accounting month. The accounting month currently set in iFirma. Documents must be dated inside it. Needs the optional abonent key.
- `ifirma_list_invoices`: List invoices. List issued sales documents (or pro forma invoices) for a date range, with contractor, number, gross amount, paid amount, due date, whether sent and the KSeF status. dataOd is required; without dataDo iFirma returns 30 days from dataOd. iFirma returns no totals: next\_page is set when a full page came back.
- `ifirma_get_invoice`: Get invoice. One issued invoice or pro forma as JSON, by id or number. Choose the document kind: fakturakraj (domestic), fakturawysylka (shipment), fakturawaluta (foreign currency), fakturawdt (intra-EU), fakturaeksporttowarow (export), fakturaproformakraj (pro forma).
- `ifirma_search_contacts`: Search contractors. Search contractors by identifier, name or tax number (NIP), or a fragment of them. Up to 20 results with address, e-mail, bank account and e-invoice consent. No match returns an empty list.
- `ifirma_get_contact`: Get contractor. One contractor by its identifier (for example IFIRMA-PL).

### Changes data (7)

- `ifirma_create_contact`: Create contractor. WRITE: add a contractor to the iFirma customer database. Not needed before issuing an invoice: the invoice tools create the contractor from the data they get. Each call creates a new record.
- `ifirma_update_contact`: Update contractor. WRITE: replace the data of a contractor. iFirma keeps ONLY the fields sent: every field left out is deleted, so run ifirma\_get\_contact first and send the full record with your changes (including every additional entity in PodmiotyDodatkowe with its Identyfikator). The change also shows on documents already issued to this contractor; if the contractor really changed, create a new one instead. The identifier cannot be changed.
- `ifirma_create_domestic_invoice`: Issue domestic invoice. WRITE (FISCAL, NOT REVERSIBLE THROUGH THE API): issue a domestic VAT sales invoice. It takes the next number of the series, enters the sale in the books and the VAT register, and may count toward JPK and KSeF. Each call issues one more invoice: never call it again after a timeout or an unclear error; check ifirma\_list\_invoices first. Ask the user to confirm the contractor, items, prices, VAT and dates before the call. Dates must fall inside the accounting month (ifirma\_get\_accounting\_month). Not supported here: advance, corrective, foreign-currency, export and EU invoices, additional entities and JPK procedure flags.
- `ifirma_create_proforma`: Issue pro forma invoice. WRITE (numbered document, not reversible through the API): issue a domestic pro forma invoice (sale, construction or advance). A pro forma is not a VAT invoice, but it takes a number of its series. Each call issues one more document: never repeat it after a timeout; check ifirma\_list\_invoices with proformas=true first. Ask the user to confirm the content before the call.
- `ifirma_record_payment`: Record invoice payment. WRITE: register a payment received for an issued invoice. Each call adds one more payment (it does not replace the earlier ones), so never repeat it after a timeout; check the invoice first. The amount may not exceed what is still to pay. Invoices in a foreign currency and cash-method invoices also need Data (and Kurs or KwotaPln). The final invoice type (prz\_faktura\_kon) is not supported.
- `ifirma_send_invoice_email`: E-mail invoice to contractor. WRITE (SENDS AN E-MAIL TO A THIRD PARTY, NOT REVERSIBLE): iFirma e-mails the issued invoice (PDF) to the contractor, from the account's configured sender address. The recipient is the contractor's e-mail on file unless SkrzynkaEmailOdbiorcy is given. Each call sends one more e-mail; never repeat it after a timeout. Ask the user to confirm the recipient before the call.
- `ifirma_send_invoice_to_ksef`: Send invoice to KSeF. WRITE (FISCAL, NOT REVERSIBLE): submit an issued sales invoice to the Polish National e-Invoice System (KSeF). The invoice gets a KSeF number and is delivered to the buyer through KSeF. Never repeat the call after a timeout: read the KSeF status with ifirma\_list\_invoices (KsefStatus) first. Ask the user to confirm before the call.

### Your UsefulAPI plan (4)

- `ifirma_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ifirma_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the iFirma tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ifirma_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for iFirma (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ifirma_cancel_subscription`: Cancel the paid plan. Cancel every paid iFirma subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ifirma\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with iFirma in Claude or ChatGPT?

Find unpaid invoices for a period. Look up a contractor. Check the accounting month and API limit. Issue a domestic VAT invoice. Record a payment on an invoice. E-mail an invoice to a contractor. See [what you can do](https://usefulapi.io/ifirma/#uses) for the details.

### Is this an official iFirma product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by iFirma. The server calls the iFirma API with your own iFirma access, so it sees only the data that your account can see.

### How do I connect iFirma to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **iFirma by UsefulAPI** and the URL `https://ifirma.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **iFirma login** and **API key "faktura"**. Then turn on **iFirma by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ifirma https://ifirma.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ifirma/#connect).

### How do I connect iFirma to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **iFirma by UsefulAPI** and the URL `https://ifirma.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **iFirma login** and **API key "faktura"**. Then install **iFirma by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted iFirma MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **iFirma login** and **API key "faktura"**. See [Before you connect](https://usefulapi.io/ifirma/#setup) for where to find them.

### Do I put my iFirma key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **iFirma login** and **API key "faktura"**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my iFirma credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the iFirma API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in iFirma.

### Can the AI change my iFirma data?

Yes, if you approve it. 7 of the 13 iFirma tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ifirma_usage_status` is free). They do not change the limits of the iFirma API, which still apply. Each subscription covers this iFirma server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ifirma_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ifirma_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ifirma_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a iFirma tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ifirma_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [iFirma MCP server page](https://usefulapi.io/ifirma/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
