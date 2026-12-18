# Quipu MCP server

> Read contacts, invoices and book entries; create contacts and draft invoices in Quipu. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Quipu).

- Server URL: https://quipu.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/quipu/

## Connect Quipu to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Quipu by UsefulAPI, URL https://quipu.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Quipu%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fquipu.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http quipu https://quipu.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install quipu@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Quipu by UsefulAPI' https://quipu.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add quipu --url https://quipu.usefulapi.io/mcp`, then `codex mcp login quipu`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Quipu by UsefulAPI, URL https://quipu.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Quipu by UsefulAPI, URL https://quipu.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://quipu.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Quipu API client ID**, **Quipu API client secret** and **Quipu account slug**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API credentials in Quipu → **Settings → API**. The account slug is the first part of your Quipu URL (getquipu.com/**slug**/...). Your credentials are used only to call the Quipu API on your behalf; they are never shown to anyone.

## Example requests

- Which of my invoices are unpaid or overdue, and how much do I owe in total?
- How much did I invoice in the second quarter of 2026, with VAT and IRPF retention?
- Create a client contact for Acme S.L. with its NIF and email.
- Make a draft invoice for Acme for 10 hours of consulting at 80 euros plus 21% VAT.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Quipu server only.

## Tools (15)

### Read only (8)

- `quipu_list_contacts`: List contacts. List contacts (clients and suppliers) of the Quipu account. Filter by kind, tax id, country, email or free text.
- `quipu_get_contact`: Get contact. Get one contact by id, with its totals of paid and unpaid incomes and expenses.
- `quipu_list_invoices`: List invoices. List invoices (issued and received). Filter by kind, period, operation date, payment status or contact. Totals and PDF links are in the attributes.
- `quipu_get_invoice`: Get invoice. Get one invoice by id. Income invoices include download\_pdf\_url and ephemeral\_open\_download\_pdf\_url (a temporary PDF link).
- `quipu_list_book_entries`: List book entries. List all book entries (invoices, tickets and other accounting entries) in one list. Filter by type, kind, period, dates, payment status or contact.
- `quipu_list_numbering_series`: List numbering series. List invoice numbering series (prefixes). Use a series id when you create a draft invoice.
- `quipu_list_accounting_categories`: List accounting categories. List accounting categories (chart of accounts groups). Filter by kind, prefix or active state.
- `quipu_list_accounting_subcategories`: List accounting subcategories. List accounting subcategories, optionally for one accounting category.

### Changes data (3)

- `quipu_create_contact`: Create contact. Create a contact (client or supplier). WRITE: it adds a record to the Quipu account. A tax id is needed before you invoice the contact.
- `quipu_update_contact`: Update contact. Update fields of one contact. WRITE: it changes the record; only the fields you send change.
- `quipu_create_draft_invoice`: Create draft invoice. Create a DRAFT income invoice for a contact. WRITE: it adds a draft to Quipu. It sends no issue date or number, so Quipu does not issue or register the invoice; finalize it in the Quipu app.

### Your UsefulAPI plan (4)

- `quipu_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `quipu_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Quipu tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `quipu_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Quipu (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `quipu_cancel_subscription`: Cancel the paid plan. Cancel every paid Quipu subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run quipu\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Quipu in Claude or ChatGPT?

Check which invoices are unpaid or overdue. Add up the invoiced amounts of a quarter. Review the account history of one client. Add a new client as a contact. Prepare a draft invoice for a client. See [what you can do](https://usefulapi.io/quipu/#uses) for the details.

### Is this an official Quipu product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Quipu. The server calls the Quipu API with your own Quipu access, so it sees only the data that your account can see.

### How do I connect Quipu to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Quipu by UsefulAPI** and the URL `https://quipu.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Quipu API client ID**, **Quipu API client secret** and **Quipu account slug**. Then turn on **Quipu by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http quipu https://quipu.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/quipu/#connect).

### How do I connect Quipu to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Quipu by UsefulAPI** and the URL `https://quipu.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Quipu API client ID**, **Quipu API client secret** and **Quipu account slug**. Then install **Quipu by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Quipu MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Quipu API client ID**, **Quipu API client secret** and **Quipu account slug**. See [Before you connect](https://usefulapi.io/quipu/#setup) for where to find them.

### Do I put my Quipu key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Quipu API client ID**, **Quipu API client secret** and **Quipu account slug**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Quipu credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Quipu API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Quipu.

### Can the AI change my Quipu data?

Yes, if you approve it. 3 of the 11 Quipu tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`quipu_usage_status` is free). They do not change the limits of the Quipu API, which still apply. Each subscription covers this Quipu server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `quipu_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `quipu_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `quipu_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Quipu tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `quipu_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Quipu MCP server page](https://usefulapi.io/quipu/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
