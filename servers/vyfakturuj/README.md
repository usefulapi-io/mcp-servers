# Vyfakturuj MCP server

> Read and create Vyfakturuj invoices and contacts: search, number series, payment methods, tags. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vyfakturuj).

- Server URL: https://vyfakturuj.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vyfakturuj/

## Connect Vyfakturuj to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vyfakturuj by UsefulAPI, URL https://vyfakturuj.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vyfakturuj%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvyfakturuj.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vyfakturuj https://vyfakturuj.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vyfakturuj@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vyfakturuj by UsefulAPI' https://vyfakturuj.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vyfakturuj --url https://vyfakturuj.usefulapi.io/mcp`, then `codex mcp login vyfakturuj`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vyfakturuj by UsefulAPI, URL https://vyfakturuj.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vyfakturuj by UsefulAPI, URL https://vyfakturuj.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vyfakturuj.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vyfakturuj login e-mail** and **Vyfakturuj API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Vyfakturuj under **Nastavení → Propojení s dalšími systémy → API a webhook** ([app.vyfakturuj.cz/nastaveni/propojeni/api](https://app.vyfakturuj.cz/nastaveni/propojeni/api/)). Use the API key, **not your account password**. The API is part of the Ideal and Profi plans, and every call counts against your plan's monthly API request limit. Your key is used only to call the Vyfakturuj API on your behalf; it is never shown to anyone.

## Example requests

- Show my ten newest invoices with customer and total.
- Find the contact details for customer Acme Ltd in my address book.
- Which payment methods and number series do I have set up?
- Add a new contact for Acme Ltd with email billing@acme.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vyfakturuj server only.

## Tools (14)

### Read only (8)

- `vyfakturuj_list_invoices`: List invoices. Search documents (faktury, zalohove faktury, proformy, objednavky ...); pass sort=date\_created~desc for the newest first. Each row has id, number, type, dates, customer, VS, currency, total, flags and flags\_decoded (paid, sent\_to\_customer, cancelled, ...) and the public/PDF URLs; use vyfakturuj\_get\_invoice for the whole document with items. Filter by free text q, customer id, document type, number, variable symbol (VS), currency or creation date range. Paged with rows\_limit/rows\_offset.
- `vyfakturuj_get_invoice`: Get an invoice. One document with all fields: supplier and customer blocks, items (text, quantity, unit\_price, vat\_rate, totals), dates, VS, bank details, total, flags and flags\_decoded, payment method, public page, PDF and online-payment URLs.
- `vyfakturuj_list_contacts`: List contacts. Search the address book (adresar): id, name, company, ICO (IC), DIC, address, e-mail (mail\_to), phone, default days\_due. Filter by free text q, ICO, DIC, name, e-mail or phone. Paged with rows\_limit/rows\_offset.
- `vyfakturuj_get_contact`: Get a contact. One address-book contact with every field (billing and delivery address, ICO/DIC, e-mails, default texts and days\_due).
- `vyfakturuj_get_template`: Get a recurring-invoice template. One template / recurring invoice (sablona, pravidelna faktura) by id: its items, customer, schedule and settings. The API has no list endpoint for templates, so the id comes from the user (the number in the template's URL in Vyfakturuj).
- `vyfakturuj_list_payment_methods`: List payment methods. The payment methods of the account (id\_payment\_method, name, type: 1 bank transfer, 2 cash, 4 cash on delivery, 8 card, ...). Use the id in vyfakturuj\_create\_invoice.
- `vyfakturuj_list_number_series`: List number series. The numbering series (ciselne rady) of the account: id\_number\_series, the document type it is for, name and the number pattern. Use the id in vyfakturuj\_create\_invoice.
- `vyfakturuj_list_tags`: List tags. The tags (stitky) of the account: id\_tag, name and colour. Invoices carry an id\_tag.

### Changes data (2)

- `vyfakturuj_create_invoice`: Create an invoice (issues a real numbered document). WRITE. Creates a document in Vyfakturuj. Vyfakturuj has NO draft state: the document is issued at once and takes the next number of its number series (delete or cancel it in Vyfakturuj if wrong). Does NOT send an e-mail to the customer, does NOT mark it paid and moves no money; automatic reminders and paid notices are switched off for it (disable\_automated\_mails). Name the customer with id\_customer (an address-book contact, from vyfakturuj\_list\_contacts) or with the customer\_\* fields. Items need text and unit\_price. Optional id\_number\_series / id\_payment\_method come from vyfakturuj\_list\_number\_series / vyfakturuj\_list\_payment\_methods; the account defaults apply otherwise. Prices are net unless calculate\_vat is 2 (gross).
- `vyfakturuj_create_contact`: Create a contact. WRITE. Adds a contact to the address book (it is not a customer message: nothing is sent). Give at least a name (the address-book label) or company or last name. Returns the new contact with its id.

### Your UsefulAPI plan (4)

- `vyfakturuj_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vyfakturuj_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vyfakturuj tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vyfakturuj_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vyfakturuj (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vyfakturuj_cancel_subscription`: Cancel the paid plan. Cancel every paid Vyfakturuj subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vyfakturuj\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vyfakturuj in Claude or ChatGPT?

Review the newest invoices and their totals. Find a customer in the address book. Check payment methods, number series and tags. Add a customer to the address book. Issue an invoice for a customer. See [what you can do](https://usefulapi.io/vyfakturuj/#uses) for the details.

### Is this an official Vyfakturuj product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vyfakturuj. The server calls the Vyfakturuj API with your own Vyfakturuj access, so it sees only the data that your account can see.

### How do I connect Vyfakturuj to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vyfakturuj by UsefulAPI** and the URL `https://vyfakturuj.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vyfakturuj login e-mail** and **Vyfakturuj API key**. Then turn on **Vyfakturuj by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vyfakturuj https://vyfakturuj.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vyfakturuj/#connect).

### How do I connect Vyfakturuj to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vyfakturuj by UsefulAPI** and the URL `https://vyfakturuj.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vyfakturuj login e-mail** and **Vyfakturuj API key**. Then install **Vyfakturuj by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vyfakturuj MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vyfakturuj login e-mail** and **Vyfakturuj API key**. See [Before you connect](https://usefulapi.io/vyfakturuj/#setup) for where to find them.

### Do I put my Vyfakturuj key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vyfakturuj login e-mail** and **Vyfakturuj API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vyfakturuj credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vyfakturuj API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vyfakturuj.

### Can the AI change my Vyfakturuj data?

Yes, if you approve it. 2 of the 10 Vyfakturuj tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vyfakturuj_usage_status` is free). They do not change the limits of the Vyfakturuj API, which still apply. Each subscription covers this Vyfakturuj server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vyfakturuj_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vyfakturuj_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vyfakturuj_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vyfakturuj tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vyfakturuj_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vyfakturuj MCP server page](https://usefulapi.io/vyfakturuj/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
