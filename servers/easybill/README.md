# easybill MCP server

> Read customers, documents and time entries, and create customers and tasks in easybill. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by easybill).

- Server URL: https://easybill.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/easybill/

## Connect easybill to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name easybill by UsefulAPI, URL https://easybill.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=easybill%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feasybill.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http easybill https://easybill.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install easybill@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'easybill by UsefulAPI' https://easybill.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add easybill --url https://easybill.usefulapi.io/mcp`, then `codex mcp login easybill`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name easybill by UsefulAPI, URL https://easybill.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name easybill by UsefulAPI, URL https://easybill.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://easybill.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **easybill API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in easybill → **Profile and settings** → **API Key**. If none exists, click Generate new key. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are still unpaid and past their due date?
- Find the customer Müller GmbH and show me their last three documents.
- How many hours did we book on project 12 this month?
- Create a task to call back customer 4711 next Monday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this easybill server only.

## Tools (23)

### Read only (16)

- `easybill_list_customers`: List customers. List customers, filterable by number, name, email, country, zip code, group and creation date. Good first call to find a customer id.
- `easybill_search_customers`: Search customers. Full-text search over customers (name, company, email, number).
- `easybill_get_customer`: Get a customer. Get one customer by id, with address, bank, payment terms and group.
- `easybill_list_customer_contacts`: List customer contacts. List the contact persons of one customer.
- `easybill_list_customer_groups`: List customer groups. List customer groups (used to filter customers and to set payment terms).
- `easybill_list_documents`: List documents. List documents (invoices, offers, orders, credit notes, reminders), filterable by type, customer, project, number, dates, status and draft/archive flags.
- `easybill_search_documents`: Search documents. Full-text search over documents (number, title, customer).
- `easybill_get_document`: Get a document. Get one document by id, with its positions, totals, customer snapshot, status and payment state.
- `easybill_list_document_payments`: List document payments. List recorded payments, filterable by document, payment date and reference.
- `easybill_list_positions`: List positions. List catalogue positions (products and services), filterable by type and number.
- `easybill_search_positions`: Search positions. Full-text search over catalogue positions (name, number, description).
- `easybill_list_projects`: List projects. List projects, filterable by customer and status.
- `easybill_list_tasks`: List tasks. List tasks (to-dos linked to customers, projects or documents).
- `easybill_list_time_trackings`: List time trackings. List booked time entries, filterable by employee login, project and date range.
- `easybill_list_incoming_documents`: List incoming documents. List uploaded incoming documents (supplier invoices and receipts), filterable by creation date.
- `easybill_list_logins`: List logins. List the admin and employee logins of the account (used as login\_id in time trackings and tasks).

### Changes data (3)

- `easybill_create_customer`: Create a customer. Create a customer. Give a company\_name or a last\_name. The number is generated when omitted. Creates a new record each call (not idempotent).
- `easybill_create_task`: Create a task. Create a task with a name and a status, optionally linked to a customer, project, document or position. Creates a new record each call.
- `easybill_create_time_tracking`: Create a time tracking entry. Book a time entry with a description, optionally with a project, a login and an hourly rate in cents (150 = 1.50 EUR). Creates a new record each call.

### Your UsefulAPI plan (4)

- `easybill_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `easybill_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the easybill tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `easybill_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for easybill (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `easybill_cancel_subscription`: Cancel the paid plan. Cancel every paid easybill subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run easybill\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with easybill in Claude or ChatGPT?

Find the documents of one customer. Read a customer with contacts and groups. Look up products, services and projects. Review booked hours and open tasks. Create a customer, a task or a time entry. See [what you can do](https://usefulapi.io/easybill/#uses) for the details.

### Is this an official easybill product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by easybill. The server calls the easybill API with your own easybill access, so it sees only the data that your account can see.

### How do I connect easybill to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **easybill by UsefulAPI** and the URL `https://easybill.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **easybill API key**. Then turn on **easybill by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http easybill https://easybill.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/easybill/#connect).

### How do I connect easybill to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **easybill by UsefulAPI** and the URL `https://easybill.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **easybill API key**. Then install **easybill by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted easybill MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **easybill API key**. See [Before you connect](https://usefulapi.io/easybill/#setup) for where to find it.

### Do I put my easybill key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **easybill API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my easybill credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the easybill API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in easybill.

### Can the AI change my easybill data?

Yes, if you approve it. 3 of the 19 easybill tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`easybill_usage_status` is free). They do not change the limits of the easybill API, which still apply. Each subscription covers this easybill server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `easybill_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `easybill_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `easybill_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a easybill tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `easybill_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [easybill MCP server page](https://usefulapi.io/easybill/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
