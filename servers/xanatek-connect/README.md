# Xanatek Connect MCP server

> Read customers, policies and tasks; create or complete tasks and add notes in Xanatek Connect. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Xanatek Connect).

- Server URL: https://xanatek-connect.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/xanatek-connect/

## Connect Xanatek Connect to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Xanatek Connect by UsefulAPI, URL https://xanatek-connect.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Xanatek%20Connect%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fxanatek-connect.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http xanatek-connect https://xanatek-connect.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install xanatek-connect@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Xanatek Connect by UsefulAPI' https://xanatek-connect.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add xanatek-connect --url https://xanatek-connect.usefulapi.io/mcp`, then `codex mcp login xanatek-connect`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Xanatek Connect by UsefulAPI, URL https://xanatek-connect.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Xanatek Connect by UsefulAPI, URL https://xanatek-connect.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://xanatek-connect.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **License key**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Xanatek issues these three values during onboarding. Your agency administrator can see them in Connect. They are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which policies does this customer hold, and when does each one renew?
- Show me the tasks that are due this week and who manages them.
- Create a task for our CSR to call this customer about the renewal.
- Add a note to this customer's record that the claim call is done.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Xanatek Connect server only.

## Tools (18)

### Read only (11)

- `xanatekconnect_list_customers`: List customers. List customers (people and businesses) in the agency, with their name, type, status and contact details. Filter by name or active status.
- `xanatekconnect_get_customer`: Get customer. Get one customer by id, with the primary contact, addresses, CSR, producer and customer line.
- `xanatekconnect_list_customer_policies`: List a customer's policies. List every policy that belongs to one customer.
- `xanatekconnect_list_policies`: List policies. List insurance policies with number, status, carrier, writing company, line of business, dates and premium. Filter by customer, policy number, status or active flag.
- `xanatekconnect_get_policy`: Get policy. Get one policy by id, with its customer, carrier, writing company, status and latest policy term id.
- `xanatekconnect_list_policy_terms`: List policy terms. List the terms (renewal periods) of one policy, with their dates and premium.
- `xanatekconnect_list_contacts`: List contacts. List contacts (people and companies linked to customers) with name, email, phone and status. Filter by name, email or active flag.
- `xanatekconnect_list_tasks`: List tasks. List tasks (to-dos) with description, status, priority, due date, managing user and linked entity. Filter by status, due date, entity or managing user.
- `xanatekconnect_list_notes`: List notes. List notes attached to entities (customers, policies, contacts). Filter by the entity, or include the note body text.
- `xanatekconnect_list_users`: List users. List the agency's users (staff accounts) with display name and active status.
- `xanatekconnect_list_carriers`: List carriers. List insurance carriers and brokers with name, address and active status.

### Changes data (3)

- `xanatekconnect_create_task`: Create task. WRITE: create one task (to-do) in Xanatek Connect, assigned to a user and optionally linked to a customer or policy. Creates a new record each call; it does not check for duplicates.
- `xanatekconnect_complete_task`: Complete task. WRITE: mark one existing task as completed. Repeating the call on a completed task does not change it again.
- `xanatekconnect_create_note`: Create note. WRITE: attach one new note to a customer, policy or other entity. Creates a new note each call; it does not check for duplicates.

### Your UsefulAPI plan (4)

- `xanatekconnect_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `xanatekconnect_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Xanatek Connect tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `xanatekconnect_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Xanatek Connect (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `xanatekconnect_cancel_subscription`: Cancel the paid plan. Cancel every paid Xanatek Connect subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run xanatekconnect\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Xanatek Connect in Claude or ChatGPT?

Look up a customer and its policies. Check policy renewal dates. Review tasks that are due. Read notes and carriers. Create a task for a staff member. Complete a task or add a note. See [what you can do](https://usefulapi.io/xanatek-connect/#uses) for the details.

### Is this an official Xanatek Connect product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Xanatek Connect. The server calls the Xanatek Connect API with your own Xanatek Connect access, so it sees only the data that your account can see.

### How do I connect Xanatek Connect to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Xanatek Connect by UsefulAPI** and the URL `https://xanatek-connect.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **License key**, **Client ID** and **Client secret**. Then turn on **Xanatek Connect by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http xanatek-connect https://xanatek-connect.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/xanatek-connect/#connect).

### How do I connect Xanatek Connect to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Xanatek Connect by UsefulAPI** and the URL `https://xanatek-connect.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **License key**, **Client ID** and **Client secret**. Then install **Xanatek Connect by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Xanatek Connect MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **License key**, **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/xanatek-connect/#setup) for where to find them.

### Do I put my Xanatek Connect key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **License key**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Xanatek Connect credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Xanatek Connect API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Xanatek Connect.

### Can the AI change my Xanatek Connect data?

Yes, if you approve it. 3 of the 14 Xanatek Connect tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`xanatekconnect_usage_status` is free). They do not change the limits of the Xanatek Connect API, which still apply. Each subscription covers this Xanatek Connect server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `xanatekconnect_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `xanatekconnect_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `xanatekconnect_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Xanatek Connect tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `xanatekconnect_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Xanatek Connect MCP server page](https://usefulapi.io/xanatek-connect/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
