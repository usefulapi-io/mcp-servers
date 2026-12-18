# ePoslovanje MCP server

> Validate and send e-invoices, track their status and check AMS registration in ePoslovanje. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ePoslovanje).

- Server URL: https://eposlovanje.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/eposlovanje/

## Connect ePoslovanje to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ePoslovanje by UsefulAPI, URL https://eposlovanje.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ePoslovanje%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feposlovanje.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http eposlovanje https://eposlovanje.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install eposlovanje@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ePoslovanje by UsefulAPI' https://eposlovanje.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add eposlovanje --url https://eposlovanje.usefulapi.io/mcp`, then `codex mcp login eposlovanje`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ePoslovanje by UsefulAPI, URL https://eposlovanje.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ePoslovanje by UsefulAPI, URL https://eposlovanje.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://eposlovanje.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ePoslovanje API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the API key of your ePoslovanje account. The API reference is at doc.eposlovanje.hr. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which e-invoices did we receive this month, and which are still waiting for approval?
- Validate this UBL invoice before we send it to the customer.
- Show the status history of invoice 1234/1/2026 sent to our buyer.
- Is this customer's OIB published on the Tax Authority AMS service?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ePoslovanje server only.

## Tools (18)

### Read only (12)

- `eposlovanje_ping`: Check service and key. Check that the ePoslovanje service is up and that the API key is accepted. Cheapest call.
- `eposlovanje_get_account_balance`: Get account balance. Get the account type (Prepaid or Postpaid) and the prepaid balance, or the postpaid usage.
- `eposlovanje_get_f2_settings`: Get F2 fiscalization settings. Get the automatic fiscalization settings for incoming and outgoing invoices (F2.0).
- `eposlovanje_list_business_units`: List business units. List the business units (poslovne jedinice) of a company by its OIB, in the format used on e-invoices.
- `eposlovanje_list_incoming_documents`: List incoming documents. List e-invoices received by the account (suppliers' invoices to us), with filters by insert, modify and issue date.
- `eposlovanje_list_outgoing_documents`: List outgoing documents. List e-invoices sent by the account (our invoices to customers), with filters by insert, modify and issue date.
- `eposlovanje_get_document`: Get a document. Get the signed XML of one incoming or outgoing e-invoice by its ePoslovanje id. Archived documents may not be returned.
- `eposlovanje_get_document_status`: Get document status. Get the status history (transport, business and e-reporting) of one document by its ePoslovanje id.
- `eposlovanje_lookup_document_status`: Look up document status by number. Get the status of one invoice by its invoice number, both OIBs and the issue year (no ePoslovanje id needed).
- `eposlovanje_validate_document`: Validate a document. Validate an e-invoice XML against the EN16931 / CIUS-2025 rules without sending it. Returns a list of errors, empty when valid. POST /api/v2/document/validate. Nothing is stored or sent.
- `eposlovanje_list_ereporting_requests`: List e-reporting requests. List the e-reporting (eIzvještavanje, Tax Authority fiscalization) requests for one invoice.
- `eposlovanje_check_ams`: Check AMS registration. Check whether a company (by OIB or GLN) is published on the Tax Authority AMS service, so e-invoices can reach it. POST /api/v2/ams/check. Read-only lookup.

### Changes data (2)

- `eposlovanje_send_document`: Send an e-invoice. Send an UBL 2.1 Invoice or CreditNote XML to the buyer through ePoslovanje. The document is validated, signed, and queued for the buyer's intermediary. A sent invoice cannot be unsent. Each send costs about 0.08 EUR + VAT on the account. Use eposlovanje\_validate\_document first.
- `eposlovanje_change_document_status`: Change document status (buyer). Set the business status of a received invoice: 5 approved, 6 rejected, 7 fully paid. Changing to rejected does not send an e-reporting request. Only the buyer can change these statuses.

### Your UsefulAPI plan (4)

- `eposlovanje_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `eposlovanje_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ePoslovanje tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `eposlovanje_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ePoslovanje (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `eposlovanje_cancel_subscription`: Cancel the paid plan. Cancel every paid ePoslovanje subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run eposlovanje\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ePoslovanje in Claude or ChatGPT?

Validate and send an e-invoice. Track an invoice after it was sent. Review e-invoices received this month. Approve or reject a received invoice. Check whether a customer is on AMS. See [what you can do](https://usefulapi.io/eposlovanje/#uses) for the details.

### Is this an official ePoslovanje product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ePoslovanje. The server calls the ePoslovanje API with your own ePoslovanje access, so it sees only the data that your account can see.

### How do I connect ePoslovanje to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ePoslovanje by UsefulAPI** and the URL `https://eposlovanje.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ePoslovanje API key**. Then turn on **ePoslovanje by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http eposlovanje https://eposlovanje.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/eposlovanje/#connect).

### How do I connect ePoslovanje to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ePoslovanje by UsefulAPI** and the URL `https://eposlovanje.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ePoslovanje API key**. Then install **ePoslovanje by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ePoslovanje MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ePoslovanje API key**. See [Before you connect](https://usefulapi.io/eposlovanje/#setup) for where to find it.

### Do I put my ePoslovanje key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ePoslovanje API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ePoslovanje credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ePoslovanje API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ePoslovanje.

### Can the AI change my ePoslovanje data?

Yes, if you approve it. 2 of the 14 ePoslovanje tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`eposlovanje_usage_status` is free). They do not change the limits of the ePoslovanje API, which still apply. Each subscription covers this ePoslovanje server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `eposlovanje_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `eposlovanje_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `eposlovanje_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ePoslovanje tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `eposlovanje_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ePoslovanje MCP server page](https://usefulapi.io/eposlovanje/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
