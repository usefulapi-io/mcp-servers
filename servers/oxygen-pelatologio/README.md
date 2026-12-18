# Oxygen Pelatologio MCP server

> Read invoices and contacts; create contacts, products and invoices in Oxygen Pelatologio. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Oxygen Pelatologio).

- Server URL: https://oxygen-pelatologio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/oxygen-pelatologio/

## Connect Oxygen Pelatologio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Oxygen Pelatologio by UsefulAPI, URL https://oxygen-pelatologio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Oxygen%20Pelatologio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foxygen-pelatologio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http oxygen-pelatologio https://oxygen-pelatologio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install oxygen-pelatologio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Oxygen Pelatologio by UsefulAPI' https://oxygen-pelatologio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add oxygen-pelatologio --url https://oxygen-pelatologio.usefulapi.io/mcp`, then `codex mcp login oxygen-pelatologio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Oxygen Pelatologio by UsefulAPI, URL https://oxygen-pelatologio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Oxygen Pelatologio by UsefulAPI, URL https://oxygen-pelatologio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://oxygen-pelatologio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Oxygen Pelatologio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Oxygen app → **Settings → API**, then copy your key. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices did we issue to this customer this year?
- Find the contact with VAT number 123456789 and show their address.
- List our products and services with their net prices and VAT rates.
- Create a product 'Support hour' with code SUP-1, net price 60 and our standard VAT rate.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Oxygen Pelatologio server only.

## Tools (19)

### Read only (12)

- `oxygen_list_contacts`: List contacts. List customers and suppliers, with optional filters by VAT number, email or code.
- `oxygen_get_contact`: Get a contact. Get one contact by id, with name, VAT number, tax office and address.
- `oxygen_list_invoices`: List invoices. List issued invoices, with optional filters by contact, date range or invoice number.
- `oxygen_get_invoice`: Get an invoice. Get one invoice by id, with its line items, totals and MyData status.
- `oxygen_list_products`: List products. List products and services, with optional filters by name or code.
- `oxygen_get_product`: Get a product. Get one product or service by id, with its net sale price and VAT rate.
- `oxygen_list_credit_notes`: List credit notes. List issued credit notes, with optional filters by contact or date range.
- `oxygen_list_notices`: List quotes and notices. List quotes and proforma notices (Oxygen 'notices'), with optional filters by contact or date range.
- `oxygen_list_taxes`: List VAT rates. List the VAT rates (tax ids) the company uses. Pass one as tax\_id on an invoice line, or as sale\_tax\_id when you create a product.
- `oxygen_list_payment_methods`: List payment methods. List the payment methods the company uses. An invoice needs one as payment\_method\_id.
- `oxygen_list_numbering_sequences`: List numbering sequences. List the numbering sequences (document series). An invoice needs an active one with the same document\_type as numbering\_sequence\_id. Documents on a sequence with is\_draft true are not sent to myDATA.
- `oxygen_list_warehouses`: List warehouses. List the company's warehouses. Pass an id in warehouses when you create a product, or as warehouse\_id on an invoice line.

### Changes data (3)

- `oxygen_create_contact`: Create a contact. Create a customer or supplier. Creates a new record in the company's Oxygen account. A private person needs name and surname. A company needs company\_name, profession, vat\_number, street, city and zip\_code, and a Greek company also tax\_office.
- `oxygen_create_product`: Create a product. Create a product or service in the company's catalogue, with a net sale price, a VAT rate (see oxygen\_list\_taxes) and at least one warehouse (see oxygen\_list\_warehouses).
- `oxygen_create_invoice`: Create an invoice. WARNING: creates a real invoice or retail receipt in Oxygen Pelatologio and sends it to myDATA (AADE), unless the numbering sequence is a draft one. It uses a number from the numbering sequence and cannot be undone by this tool. A wrong document type is a wrong tax document: confirm the document type, customer, items and amounts with the user first.

### Your UsefulAPI plan (4)

- `oxygen_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `oxygen_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Oxygen Pelatologio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `oxygen_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Oxygen Pelatologio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `oxygen_cancel_subscription`: Cancel the paid plan. Cancel every paid Oxygen Pelatologio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run oxygen\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Oxygen Pelatologio in Claude or ChatGPT?

Find a contact by VAT number. Review issued invoices. Look up products and VAT rates. Create a contact or a product. Issue an invoice after you confirm it. See [what you can do](https://usefulapi.io/oxygen-pelatologio/#uses) for the details.

### Is this an official Oxygen Pelatologio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Oxygen Pelatologio. The server calls the Oxygen Pelatologio API with your own Oxygen Pelatologio access, so it sees only the data that your account can see.

### How do I connect Oxygen Pelatologio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Oxygen Pelatologio by UsefulAPI** and the URL `https://oxygen-pelatologio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Oxygen Pelatologio API key**. Then turn on **Oxygen Pelatologio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http oxygen-pelatologio https://oxygen-pelatologio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/oxygen-pelatologio/#connect).

### How do I connect Oxygen Pelatologio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Oxygen Pelatologio by UsefulAPI** and the URL `https://oxygen-pelatologio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Oxygen Pelatologio API key**. Then install **Oxygen Pelatologio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Oxygen Pelatologio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Oxygen Pelatologio API key**. See [Before you connect](https://usefulapi.io/oxygen-pelatologio/#setup) for where to find it.

### Do I put my Oxygen Pelatologio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Oxygen Pelatologio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Oxygen Pelatologio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Oxygen Pelatologio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Oxygen Pelatologio.

### Can the AI change my Oxygen Pelatologio data?

Yes, if you approve it. 3 of the 15 Oxygen Pelatologio tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`oxygen_usage_status` is free). They do not change the limits of the Oxygen Pelatologio API, which still apply. Each subscription covers this Oxygen Pelatologio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `oxygen_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `oxygen_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `oxygen_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Oxygen Pelatologio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `oxygen_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Oxygen Pelatologio MCP server page](https://usefulapi.io/oxygen-pelatologio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
