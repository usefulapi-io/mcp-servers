# Jobber MCP server

> Read clients, quotes, jobs, visits and invoices; create clients, requests and notes in Jobber. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Jobber).

- Server URL: https://jobber.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jobber/

## Connect Jobber to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Jobber by UsefulAPI, URL https://jobber.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jobber%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjobber.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jobber https://jobber.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jobber@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Jobber by UsefulAPI' https://jobber.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jobber --url https://jobber.usefulapi.io/mcp`, then `codex mcp login jobber`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Jobber by UsefulAPI, URL https://jobber.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Jobber by UsefulAPI, URL https://jobber.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jobber.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Jobber app's client ID and secret, then sign in with your Jobber account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a free developer account at **developer.getjobber.com**, then open **Apps** and click **New**. Enter any app name, your name as developer and a short description. Turn on the read scopes for the data you want this server to read, and the write scopes for clients, requests, quotes and jobs if you want it to create records or add notes. Set the **OAuth Callback URL** to **https://jobber.usefulapi.io/callback** and save. Then enter the app's client ID and secret here. Keep the app in Draft: a Draft app for your own account needs no Jobber review. After you connect, do not use **Test in GraphiQL** for this app: it ends the connection, and you must connect again. The secret is stored encrypted and is used only to sign you in and refresh your Jobber access.

This server reads your clients, properties, requests, quotes, jobs, visits, invoices, team and products and services. It can create clients and requests and add notes when you ask it to; it never deletes anything and never takes payments. It sees only what your app's scopes allow. You can disconnect the app any time in Jobber.

## Example requests

- Which visits are scheduled for tomorrow, and who is assigned to each?
- Show the past-due invoices with the balance each client still owes.
- Which quotes are still waiting for a client response this month?
- Create a request for Jane Doe: spring lawn cleanup, and add a note that the gate code is 4412.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Jobber server only.

## Tools (22)

### Read only (15)

- `jobber_get_account`: Get the Jobber account. The connected Jobber account: id, business name, phone and country. Works with any app scopes. GraphQL: account.
- `jobber_list_users`: List team members. List the team members (users) of the account with name, admin/owner flags, status and last login. Use the ids to filter visits or jobs by assigned person. GraphQL: users.
- `jobber_list_clients`: List clients. List or search clients (people and companies, leads included) with contact details, billing address and balance. Search matches name, email, phone and address text. Paged: pass pageInfo.endCursor as `after`. GraphQL: clients.
- `jobber_get_client`: Get a client. One client with emails, phones, tags, billing address, balance, up to 20 properties, and the 10 newest requests, quotes, jobs, invoices and notes (each list has totalCount). GraphQL: client.
- `jobber_list_properties`: List properties. List service properties (addresses where work happens) with their client. Filter by client or search the address. GraphQL: properties.
- `jobber_list_requests`: List requests. List work requests (incoming leads and service requests) with status, source, contact, client and property. Filter by status, client, property, assigned person or creation date. GraphQL: requests.
- `jobber_get_request`: Get a request. One request with contact details, client, property, salesperson, total, and the quotes and jobs made from it. GraphQL: request.
- `jobber_list_quotes`: List quotes. List quotes with number, title, status, amounts (subtotal, discount, tax, total, deposit), client, property and salesperson. Filter by status, client, salesperson, total or dates. GraphQL: quotes.
- `jobber_get_quote`: Get a quote. One quote with its message, amounts, client, property, the request it came from, the jobs made from it, and up to 100 line items (name, description, quantity, unit price, total, taxable, optional). GraphQL: quote.
- `jobber_list_jobs`: List jobs. List jobs with number, title, status, type (one-off or recurring), dates, totals (total, invoiced, not invoiced yet), client and property. Filter by status, type, dates, visits assigned to a person, or jobs ready to invoice. GraphQL: jobs.
- `jobber_get_job`: Get a job. One job with instructions, totals, the quote and request it came from, salesperson, up to 100 line items, up to 25 visits with assigned people, and up to 10 invoices. GraphQL: job.
- `jobber_list_visits`: List visits (schedule). List scheduled visits (the calendar of work) with start and end, status, completion, instructions, client, property, job and assigned people. Filter by date range, status, person, job or completion. GraphQL: visits.
- `jobber_list_invoices`: List invoices. List invoices with number, subject, status, issue and due dates, amounts (total, payments, tips, balance still owed) and client. Filter by status (e.g. past\_due), client, total or dates. GraphQL: invoices.
- `jobber_get_invoice`: Get an invoice. One invoice with its message, amounts, client, the jobs it bills, and up to 100 line items (name, description, date, quantity, unit price, total, taxable). GraphQL: invoice.
- `jobber_list_products`: List products and services. List the products and services list (price book) with name, description, default unit price, taxable and visible. GraphQL: products.

### Changes data (3)

- `jobber_create_client`: Create a client. WRITE: changes data in your Jobber account. Jobber shows the change at once; it can be edited or deleted in Jobber, not with this server. Create one client (a person or a company) with an optional email, phone, billing address and tags. Give a first or last name, or a company name. GraphQL: clientCreate.
- `jobber_create_request`: Create a request. WRITE: changes data in your Jobber account. Jobber shows the change at once; it can be edited or deleted in Jobber, not with this server. Create one work request for an existing client. If you leave out property\_id, Jobber uses the client's last property: when the client has more than one property (jobber\_get\_client), ask the user which one. GraphQL: requestCreate.
- `jobber_add_note`: Add a note. WRITE: changes data in your Jobber account. Jobber shows the change at once; it can be edited or deleted in Jobber, not with this server. Add one internal note (text only, not sent to the client) to a client, job, quote or request. GraphQL: clientCreateNote, jobCreateNote, quoteCreateNote, requestCreateNote.

### Your UsefulAPI plan (4)

- `jobber_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jobber_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jobber tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jobber_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jobber (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jobber_cancel_subscription`: Cancel the paid plan. Cancel every paid Jobber subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jobber\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Jobber in Claude or ChatGPT?

Check the schedule and who is assigned. Chase past-due invoices. Follow up on quotes waiting for a client answer. Prepare a client before a visit. Log a new lead as a client and request. See [what you can do](https://usefulapi.io/jobber/#uses) for the details.

### Is this an official Jobber product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Jobber. The server calls the Jobber API with your own Jobber access, so it sees only the data that your account can see.

### How do I connect Jobber to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Jobber by UsefulAPI** and the URL `https://jobber.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Jobber** app's client ID and secret, then sign in and approve the access. Then turn on **Jobber by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jobber https://jobber.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jobber/#connect).

### How do I connect Jobber to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Jobber by UsefulAPI** and the URL `https://jobber.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Jobber** app's client ID and secret, then sign in and approve the access. Then install **Jobber by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Jobber MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Jobber API app (see [Before you connect](https://usefulapi.io/jobber/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Jobber account with API access and your own Jobber API app (its client ID and secret). See [Before you connect](https://usefulapi.io/jobber/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Jobber app's client ID and secret, then sign in with your Jobber account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Jobber credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Jobber API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Jobber at any time.

### Can the AI change my Jobber data?

Yes, if you approve it. 3 of the 18 Jobber tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jobber_usage_status` is free). They do not change the limits of the Jobber API, which still apply. Each subscription covers this Jobber server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jobber_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jobber_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jobber_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Jobber tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jobber_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Jobber MCP server page](https://usefulapi.io/jobber/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
