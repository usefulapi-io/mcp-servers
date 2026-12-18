# Practice Better MCP server

> Read Practice Better clients, sessions, availability, services, packages, invoices and forms. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Practice Better).

- Server URL: https://practice-better.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/practice-better/

## Connect Practice Better to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Practice Better by UsefulAPI, URL https://practice-better.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Practice%20Better%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpractice-better.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http practice-better https://practice-better.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install practice-better@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Practice Better by UsefulAPI' https://practice-better.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add practice-better --url https://practice-better.usefulapi.io/mcp`, then `codex mcp login practice-better`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Practice Better by UsefulAPI, URL https://practice-better.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Practice Better by UsefulAPI, URL https://practice-better.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://practice-better.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in Practice Better under the **API Access** settings. The **API Access (Beta)** add-on must be on your plan. Your client ID and secret are used only to sign in to the Practice Better API on your behalf; they are never shown to anyone. Practice Better holds health information: only connect it if you are allowed to use an AI assistant with your client data.

## Example requests

- Which client sessions do I have scheduled this week?
- Find client Jane Smith and show her contact details.
- Which invoices still have an amount due?
- What open booking slots do I have tomorrow for my 1-on-1 service?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per practice, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per practice, 100,000 tool calls / month
- Max: $95/mo · $950/yr per practice, 1,000,000 tool calls / month

Each paid plan covers this Practice Better server only.

## Tools (19)

### Read only (15)

- `practice_better_get_account`: Get my account. The practitioner (API user) behind this connection: id, name, title, timezone, default currency, role flags and the practice (company) id and name. Settings, integrations and the bio are not returned.
- `practice_better_list_practitioners`: List practitioners. List the practitioners and admin users of the practice, with id, name, role flags and activation status. Use the ids to filter sessions and invoices.
- `practice_better_list_clients`: List clients. List client records, newest first: id, status, name, email, phone, timezone and activity dates. Date of birth, address, insurance and notes are not returned. A page holds at most 100 records. To look up one person by name or email use practice\_better\_find\_clients.
- `practice_better_find_clients`: Find clients by name or email. Search client records by name, preferred name or email (case-insensitive text match). Practice Better has no search endpoint, so this reads the 500 most recent records (5 pages of 100) and filters them; `complete` says whether every record was checked. Returns at most `max_results` matches with the same fields as practice\_better\_list\_clients.
- `practice_better_get_client`: Get client. One client record by id: status, name, preferred name, pronouns, email, phones, timezone, activity dates and tag ids. Date of birth, address, insurance, emergency contacts, notes and health history are not returned.
- `practice_better_list_sessions`: List sessions (appointments). List sessions (appointments), newest first: date, duration, service, practitioner, client (id and name), status and payment status. Booking notes and session notes are not returned. Filter by date range, practitioner, client record, service or group/1-1.
- `practice_better_get_session`: Get session. One session (appointment) by id: date, duration, service, practitioner, client (id and name), location and status. Booking notes and session notes are not returned. For a group session pass record\_id to see one client's view.
- `practice_better_get_availability`: Get available time slots. Open booking slots of one practitioner for one service, starting on the given day: start, end and duration of each slot. It follows the practitioner's booking settings. Needs a practitioner id and a service id.
- `practice_better_list_services`: List services. List the services (appointment types) the practice offers: id, name, duration, group or 1-1, session types and SKU.
- `practice_better_list_packages`: List packages. List the package definitions (bundles of sessions or programs) the practice sells: id, name and SKU.
- `practice_better_list_tags`: List tags. List the tags the practice uses to organize clients: id and name. A client record carries tag ids.
- `practice_better_list_invoices`: List invoices. List client invoices, newest first: number, date, totals, amount due and paid, payment status, client (id and name) and practitioner. Payment history and line items are not in the list; use practice\_better\_get\_invoice.
- `practice_better_get_invoice`: Get invoice. One invoice by id with its line items (date, quantity, amount, tax) and totals. Descriptions, payment history and billing contact are not returned.
- `practice_better_list_forms`: List forms. List the form templates of the practice (intake forms, questionnaires, consent forms): id and name only.
- `practice_better_list_form_requests`: List form requests. List forms sent to clients, newest first: which form, which client (id), practitioner, and whether it was started or completed, with dates. The answers are never returned.

### Your UsefulAPI plan (4)

- `practice_better_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `practice_better_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Practice Better tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `practice_better_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Practice Better (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `practice_better_cancel_subscription`: Cancel the paid plan. Cancel every paid Practice Better subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run practice\_better\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Practice Better in Claude or ChatGPT?

Find open booking slots for a service. Review the services and packages you offer. Check which invoices still have an amount due. List the practitioners and admins in the practice. See which forms the practice uses. See [what you can do](https://usefulapi.io/practice-better/#uses) for the details.

### Is this an official Practice Better product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Practice Better. The server calls the Practice Better API with your own Practice Better access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Practice Better to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Practice Better by UsefulAPI** and the URL `https://practice-better.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **Practice Better by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http practice-better https://practice-better.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/practice-better/#connect).

### How do I connect Practice Better to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Practice Better by UsefulAPI** and the URL `https://practice-better.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **Practice Better by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Practice Better MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/practice-better/#setup) for where to find them.

### Do I put my Practice Better key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Practice Better credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Practice Better API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Practice Better.

### Can the AI change my Practice Better data?

All 15 Practice Better tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`practice_better_usage_status` is free). They do not change the limits of the Practice Better API, which still apply. Each subscription covers this Practice Better server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `practice_better_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `practice_better_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `practice_better_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Practice Better tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `practice_better_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Practice Better MCP server page](https://usefulapi.io/practice-better/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
