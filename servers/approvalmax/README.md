# ApprovalMax MCP server

> Read approval requests, users and Xero reference data; submit requests for approval in ApprovalMax. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ApprovalMax).

- Server URL: https://approvalmax.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/approvalmax/

## Connect ApprovalMax to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ApprovalMax by UsefulAPI, URL https://approvalmax.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ApprovalMax%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fapprovalmax.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http approvalmax https://approvalmax.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install approvalmax@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ApprovalMax by UsefulAPI' https://approvalmax.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add approvalmax --url https://approvalmax.usefulapi.io/mcp`, then `codex mcp login approvalmax`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ApprovalMax by UsefulAPI, URL https://approvalmax.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ApprovalMax by UsefulAPI, URL https://approvalmax.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://approvalmax.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your ApprovalMax account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your requests, users and Xero reference data, and submits draft requests for approval when you ask it to. Only an Account Owner, Account Manager or Organisation Administrator can grant access. A Premium, trial or All Features subscription is needed for API access.

## Example requests

- Which bills are waiting for approval in our Xero organisation?
- Show me the purchase orders approved this month and their totals.
- Who has not been offboarded yet in our ApprovalMax users list?
- Submit the draft sales invoice INV-1042 for approval after you check it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ApprovalMax server only.

## Tools (12)

### Read only (7)

- `approvalmax_list_companies`: List organisations. List the ApprovalMax organisations this login can access, with companyId, name, isDeleted and licenseIsActive. Call this first: every other tool needs a companyId.
- `approvalmax_list_requests`: List requests. List requests of one type in an organisation (bills, purchase orders, sales invoices, quotes, expenses, standalone documents and so on), with status, amounts and dates. Filter by requestStatus: on-approval = waits for approval. Use continuationToken for the next page and repeat the same filters. The vendor allows 100 reads per minute per app and organisation. GET /api/v1/companies/{companyId}/\<type path\>.
- `approvalmax_get_request`: Get request. Get one request: status, dates, totals, attachments and events. Line items and balances appear only for the types that have them. GET /api/v1/companies/{companyId}/\<type path\>/{requestId}.
- `approvalmax_list_standalone_workflows`: List standalone workflows. List the standalone approval workflows of an organisation (the workflows a standalone document can use).
- `approvalmax_list_user_profiles`: List user profiles. List the users of an organisation: userId, name, email and whether each user is offboarded. Use the userId with approvalmax\_get\_user\_profile.
- `approvalmax_get_user_profile`: Get user profile. Get one user of an organisation: name, email and offboarding state.
- `approvalmax_list_xero_reference`: List Xero reference data. List the Xero reference data an organisation uses for bills and invoices: contacts, items, tracking-categories, accounts, taxes, branding-themes or currencies. Only contacts and items take filter, continuationToken and limit.

### Changes data (1)

- `approvalmax_submit_request`: Submit request for approval. Submit a draft Xero bill, purchase order, sales invoice, quote or standalone document into its approval workflow. This starts the approval process in ApprovalMax. Read it with approvalmax\_get\_request first. POST /api/v1/companies/{companyId}/\<type path\>/{requestId}/submit.

### Your UsefulAPI plan (4)

- `approvalmax_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `approvalmax_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ApprovalMax tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `approvalmax_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ApprovalMax (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `approvalmax_cancel_subscription`: Cancel the paid plan. Cancel every paid ApprovalMax subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run approvalmax\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ApprovalMax in Claude or ChatGPT?

Review Xero bills and their approval status. Check purchase orders, dates and totals. Review Xero sales invoices and their amounts. Find users who are not offboarded yet. Look up Xero contacts, accounts and taxes. Submit a checked draft for approval. See [what you can do](https://usefulapi.io/approvalmax/#uses) for the details.

### Is this an official ApprovalMax product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ApprovalMax. The server calls the ApprovalMax API with your own ApprovalMax access, so it sees only the data that your account can see.

### How do I connect ApprovalMax to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ApprovalMax by UsefulAPI** and the URL `https://approvalmax.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **ApprovalMax** login page: sign in and approve the access. Then turn on **ApprovalMax by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http approvalmax https://approvalmax.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/approvalmax/#connect).

### How do I connect ApprovalMax to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ApprovalMax by UsefulAPI** and the URL `https://approvalmax.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **ApprovalMax** login page: sign in and approve the access. Then install **ApprovalMax by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ApprovalMax MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An ApprovalMax account. You sign in to ApprovalMax and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your ApprovalMax account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ApprovalMax credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ApprovalMax API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in ApprovalMax at any time.

### Can the AI change my ApprovalMax data?

Yes, if you approve it. 1 of the 8 ApprovalMax tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`approvalmax_usage_status` is free). They do not change the limits of the ApprovalMax API, which still apply. Each subscription covers this ApprovalMax server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `approvalmax_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `approvalmax_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `approvalmax_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ApprovalMax tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `approvalmax_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ApprovalMax MCP server page](https://usefulapi.io/approvalmax/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
