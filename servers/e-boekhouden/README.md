# e-Boekhouden MCP server

> Read e-Boekhouden relations, invoices, ledgers, bookings and products; create relations, invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by e-Boekhouden).

- Server URL: https://e-boekhouden.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/e-boekhouden/

## Connect e-Boekhouden to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name e-Boekhouden by UsefulAPI, URL https://e-boekhouden.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=e-Boekhouden%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fe-boekhouden.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http e-boekhouden https://e-boekhouden.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install e-boekhouden@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'e-Boekhouden by UsefulAPI' https://e-boekhouden.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add e-boekhouden --url https://e-boekhouden.usefulapi.io/mcp`, then `codex mcp login e-boekhouden`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name e-Boekhouden by UsefulAPI, URL https://e-boekhouden.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name e-Boekhouden by UsefulAPI, URL https://e-boekhouden.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://e-boekhouden.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **e-Boekhouden API token** and **Your e-Boekhouden site**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in e-Boekhouden under **Beheer → Inrichting → Koppelingen → e-Boekhouden API** (it is shown only once; you can set an expiry date). Your token is exchanged for a short-lived session on every request and is used only to call the e-Boekhouden API on your behalf; it is never shown to anyone. Deactivating the token's user or letting the token expire disconnects this server.

## Example requests

- Which customer invoices are still unpaid, and how much is outstanding in total?
- Show the invoices we sent to Acme Ltd this year.
- What is the balance of each ledger account right now?
- Add a new customer called Acme Ltd with the email billing@acme-example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API token, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API token, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API token, 1,000,000 tool calls / month

Each paid plan covers this e-Boekhouden server only.

## Tools (29)

### Read only (21)

- `eboekhouden_list_relations`: List or search relations. List relations (customers and suppliers of the administration), optionally filtered (filters combine with AND). Text filters match exactly unless match is contains or starts\_with. Paged: pass next\_offset as offset.
- `eboekhouden_get_relation`: Get a relation. One relation with all its fields (addresses, e-mail addresses, VAT and KvK number, IBAN, payment term, ledger).
- `eboekhouden_list_invoices`: List or search invoices. Search the invoices created in the invoicing module, by invoice number, relation or date (exact, or from/to). Paged: pass next\_offset as offset.
- `eboekhouden_get_invoice`: Get an invoice. One invoice with its items, amounts and relation.
- `eboekhouden_list_outstanding_invoices`: List outstanding invoices. Open (unpaid) invoices: debtors (D, sales invoices customers still owe) or creditors (C, purchase invoices still to be paid). Paged: pass next\_offset as offset.
- `eboekhouden_list_mutations`: List or search mutations (bookings). Search the bookkeeping mutations: type 1 invoice received, 2 invoice sent, 3 invoice payment received, 4 invoice payment sent, 5 money received, 6 money sent, 7 general journal entry. Filter by type, mutation number, description, invoice number or date. Paged: pass next\_offset as offset.
- `eboekhouden_get_mutation`: Get a mutation (booking). One mutation with its rows (ledger, VAT code, amount, relation, invoice number).
- `eboekhouden_list_ledgers`: List ledgers (chart of accounts). The ledger accounts (grootboekrekeningen): id, code, description and category (BAL balance, VW profit and loss, FIN, DEB, CRED, AF6, AF19, AFOVERIG, VOOR, BTWRC, AF). Use the id as ledger\_id in other tools. Paged: pass next\_offset as offset.
- `eboekhouden_get_ledger`: Get a ledger. One ledger account.
- `eboekhouden_get_ledger_balance`: Get a ledger's balance. The balance of one ledger, optionally per cost center and for a period (from/to).
- `eboekhouden_list_ledger_balances`: List all ledger balances. The balances of all ledgers (a trial balance), optionally per cost center and for a period (from/to).
- `eboekhouden_list_products`: List products. List products and services (articles) with price, VAT code, ledger and unit, optionally by code or group code. Paged: pass next\_offset as offset.
- `eboekhouden_get_product`: Get a product. One product with price, VAT code, ledger, unit and stock setting.
- `eboekhouden_list_product_groups`: List product groups. All product groups.
- `eboekhouden_list_cost_centers`: List cost centers. List cost centers (kostenplaatsen), optionally by parent id or description. Paged: pass next\_offset as offset.
- `eboekhouden_get_cost_center`: Get a cost center. One cost center.
- `eboekhouden_list_units`: List units. List product units (piece, hour, ...) with their ids. Paged: pass next\_offset as offset.
- `eboekhouden_list_invoice_templates`: List invoice templates. List invoice templates (the template\_id for eboekhouden\_create\_invoice), optionally by name, type (E editor, A advanced) or active. Paged: pass next\_offset as offset.
- `eboekhouden_list_email_templates`: List e-mail templates. List e-mail templates. Paged: pass next\_offset as offset.
- `eboekhouden_list_members`: List members (clubs and associations). List members; only available to clubs and associations (others get error MEM\_056). Paged: pass next\_offset as offset.
- `eboekhouden_get_member`: Get a member (clubs and associations). One member; only available to clubs and associations.

### Changes data (4)

- `eboekhouden_create_relation`: Create a relation. Create a new relation (customer or supplier) in the administration. Only name is required; the code is generated when omitted. Returns the new id and code.
- `eboekhouden_update_relation`: Update a relation. Change fields of an existing relation. The tool first reads the relation, then sends its current values with your changes on top (the API requires name on every update), so fields you do not pass keep their values. This overwrites the current values of the fields you pass. GET + PATCH /v1/relation/{id}.
- `eboekhouden_create_product`: Create a product. Create a product or service. Needs code, description, a sale VAT code and a ledger id, and exactly one of price\_excl or price\_incl. Returns the new id.
- `eboekhouden_create_invoice`: Create an invoice. Create a sales invoice for a relation. PERMANENT: the API cannot change or delete invoices afterwards, and an invoice number is used up. The invoice is created only: it is NOT e-mailed to the customer, NOT booked as a mutation and no direct debit is set. Needs relation\_id, template\_id (eboekhouden\_list\_invoice\_templates), term\_of\_payment in days and at least one item with a ledger\_id. Returns the new id and invoice number.

### Your UsefulAPI plan (4)

- `eboekhouden_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `eboekhouden_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the e-Boekhouden tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `eboekhouden_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for e-Boekhouden (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `eboekhouden_cancel_subscription`: Cancel the paid plan. Cancel every paid e-Boekhouden subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run eboekhouden\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with e-Boekhouden in Claude or ChatGPT?

See which invoices are still unpaid. Find the invoices created for a customer. Check ledger balances for a period. Review bookings of a type. Add or update a customer or supplier. See [what you can do](https://usefulapi.io/e-boekhouden/#uses) for the details.

### Is this an official e-Boekhouden product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by e-Boekhouden. The server calls the e-Boekhouden API with your own e-Boekhouden access, so it sees only the data that your account can see.

### How do I connect e-Boekhouden to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **e-Boekhouden by UsefulAPI** and the URL `https://e-boekhouden.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **e-Boekhouden API token** and **Your e-Boekhouden site**. Then turn on **e-Boekhouden by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http e-boekhouden https://e-boekhouden.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/e-boekhouden/#connect).

### How do I connect e-Boekhouden to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **e-Boekhouden by UsefulAPI** and the URL `https://e-boekhouden.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **e-Boekhouden API token** and **Your e-Boekhouden site**. Then install **e-Boekhouden by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted e-Boekhouden MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **e-Boekhouden API token** and **Your e-Boekhouden site**. See [Before you connect](https://usefulapi.io/e-boekhouden/#setup) for where to find them.

### Do I put my e-Boekhouden key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **e-Boekhouden API token** and **Your e-Boekhouden site**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my e-Boekhouden credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the e-Boekhouden API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in e-Boekhouden.

### Can the AI change my e-Boekhouden data?

Yes, if you approve it. 4 of the 25 e-Boekhouden tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`eboekhouden_usage_status` is free). They do not change the limits of the e-Boekhouden API, which still apply. Each subscription covers this e-Boekhouden server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `eboekhouden_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `eboekhouden_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `eboekhouden_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a e-Boekhouden tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `eboekhouden_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [e-Boekhouden MCP server page](https://usefulapi.io/e-boekhouden/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
