# Koban MCP server

> Read accounts, leads and deals; save accounts and contacts, add actions in Koban. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Koban).

- Server URL: https://koban.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/koban/

## Connect Koban to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Koban by UsefulAPI, URL https://koban.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Koban%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkoban.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http koban https://koban.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install koban@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Koban by UsefulAPI' https://koban.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add koban --url https://koban.usefulapi.io/mcp`, then `codex mcp login koban`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Koban by UsefulAPI, URL https://koban.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Koban by UsefulAPI, URL https://koban.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://koban.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Koban API key (X-ncApi)** and **Koban user login key (X-ncUser)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both keys in Koban → **Parameters → API**. The API key identifies your Koban account; the user login key acts as one of your users, so the tools see what that user can see. Keys are used only to call the Koban API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Find the Koban account for 'Dupont SARL' and list its open deals.
- Which leads are in status MQL right now?
- List the actions assigned to me for this week.
- Create a follow-up call action for the deal linked to account ACME-001.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Koban server only.

## Tools (25)

### Read only (18)

- `koban_list_users`: List users. List the users of the Koban account (login, name, active state). Use it to find the user id for assignments.
- `koban_search_accounts`: Search accounts. Search Koban accounts (companies and persons) by label. Returns matching accounts with status, type and assignment.
- `koban_get_account`: Get an account. Get one Koban account by its id, including address, status, type, tags and custom fields.
- `koban_get_account_by_external_code`: Get an account by external code. Get one Koban account by your own external code (Extcode). Use it when your system stores the Koban link by external code.
- `koban_list_updated_accounts`: List updated accounts. List accounts changed after a Unix time, one page at a time. Use it for incremental sync.
- `koban_find_contact_by_email`: Find a contact by email. Find Koban contacts by their e-mail address. Returns the matching contacts and their accounts.
- `koban_get_contact`: Get a contact. Get one Koban contact by its id, including name, e-mail, phone, function and tags.
- `koban_list_updated_contacts`: List updated contacts. List contacts changed after a Unix time, one page at a time. Use it for incremental sync.
- `koban_get_lead`: Get a lead. Get one Koban lead by its id, including the person, company, status and tags.
- `koban_list_leads_by_status`: List leads by status. List Koban leads that have one status code (for example MQL), one page at a time.
- `koban_get_deal`: Get a deal. Get one Koban deal by its id, including its process, amount, owner and status.
- `koban_list_deals_for_account`: List deals for an account. List all Koban deals linked to one account id.
- `koban_list_updated_deals`: List updated deals. List deals changed after a Unix time, one page at a time. Use it for incremental sync.
- `koban_get_invoice`: Get an invoice. Get one Koban invoice by its id, including number, amounts, status and lines.
- `koban_list_updated_invoices`: List updated invoices. List invoices changed after a Unix time, one page at a time. Use it for incremental sync.
- `koban_list_updated_orders`: List updated orders. List orders changed after a Unix time, one page at a time.
- `koban_get_action`: Get an action. Get one Koban action (task, call or meeting) by its id.
- `koban_list_pending_actions`: List pending actions. List the open actions of one user, optionally in a date range.

### Changes data (3)

- `koban_upsert_account`: Create or update an account. Create an account, or update the account that has this external code. Existing fields not sent are kept. Koban API: POST /ncThird/PostOne with uniqueproperty=Extcode.
- `koban_upsert_contact`: Create or update a contact. Create a contact, or update the contact that has this external code. Optionally link it to an account by the account's external code.
- `koban_create_action`: Create an action. Create a new action (task, call or meeting) for a user, linked to an account or a deal. Each call creates a new action; a retry creates a duplicate.

### Your UsefulAPI plan (4)

- `koban_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `koban_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Koban tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `koban_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Koban (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `koban_cancel_subscription`: Cancel the paid plan. Cancel every paid Koban subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run koban\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Koban in Claude or ChatGPT?

Find an account and its deals. Review the leads in one status. Find a contact by e-mail address. Sync records changed since a date. Review the open actions of a user. Save an account and log a follow-up call. See [what you can do](https://usefulapi.io/koban/#uses) for the details.

### Is this an official Koban product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Koban. The server calls the Koban API with your own Koban access, so it sees only the data that your account can see.

### How do I connect Koban to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Koban by UsefulAPI** and the URL `https://koban.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Koban API key (X-ncApi)** and **Koban user login key (X-ncUser)**. Then turn on **Koban by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http koban https://koban.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/koban/#connect).

### How do I connect Koban to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Koban by UsefulAPI** and the URL `https://koban.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Koban API key (X-ncApi)** and **Koban user login key (X-ncUser)**. Then install **Koban by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Koban MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Koban API key (X-ncApi)** and **Koban user login key (X-ncUser)**. See [Before you connect](https://usefulapi.io/koban/#setup) for where to find them.

### Do I put my Koban key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Koban API key (X-ncApi)** and **Koban user login key (X-ncUser)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Koban credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Koban API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Koban.

### Can the AI change my Koban data?

Yes, if you approve it. 3 of the 21 Koban tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`koban_usage_status` is free). They do not change the limits of the Koban API, which still apply. Each subscription covers this Koban server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `koban_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `koban_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `koban_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Koban tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `koban_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Koban MCP server page](https://usefulapi.io/koban/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
