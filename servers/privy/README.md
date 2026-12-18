# Privy MCP server

> Read-only: wallets, balances, transactions, users and policies in Privy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Privy).

- Server URL: https://privy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/privy/

## Connect Privy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Privy by UsefulAPI, URL https://privy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Privy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprivy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http privy https://privy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install privy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Privy by UsefulAPI' https://privy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add privy --url https://privy.usefulapi.io/mcp`, then `codex mcp login privy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Privy by UsefulAPI, URL https://privy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Privy by UsefulAPI, URL https://privy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://privy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Privy app ID** and **Privy app secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the **Privy Dashboard → App settings → Basics → API keys**. Use a **read-only app secret**: it reads wallets, users and policies, but it cannot create wallets, sign transactions or change settings. Read-only secrets cannot read intents. Your app secret is sent to Privy on each call, as Privy requires for HTTP Basic authentication. Delete the secret in Privy to stop access.

## Example requests

- Which wallets in our app hold USDC, and how much?
- Show the last 20 transactions of wallet 0x... on Base.
- Find the user who registered with ana@example.com.
- Which policies apply to our treasury wallets?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Privy server only.

## Tools (15)

### Read only (11)

- `privy_list_wallets`: List wallets. List the wallets in the Privy app, with chain type, address, owner and policy ids. Filters narrow the list.
- `privy_get_wallet`: Get a wallet. Get one wallet by its wallet id, with chain type, address, owner and policy ids.
- `privy_get_wallet_balance`: Get a wallet balance. Get the balance of one wallet, optionally for one chain, asset or token.
- `privy_get_wallet_transactions`: List wallet transactions. List the incoming and outgoing transactions of one wallet on one chain, newest first, with pagination.
- `privy_list_users`: List users. List the users of the Privy app, with their linked accounts and created dates, with pagination.
- `privy_get_user`: Get a user. Get one user by Privy user id (did:privy:...), with linked accounts and wallets.
- `privy_search_users`: Search users. Search users of the Privy app by a search term (an email, phone number, wallet address or name). Privy API: POST /v1/users/search (a lookup; it changes nothing).
- `privy_get_user_by_email`: Find a user by email. Find the user with this email address among linked accounts. Privy API: POST /v1/users/email/address (a lookup; it changes nothing).
- `privy_get_user_by_wallet_address`: Find a user by wallet address. Find the user who owns this wallet address (a linked wallet account). Privy API: POST /v1/users/wallet/address (a lookup; it changes nothing).
- `privy_list_policies`: List policies. List the policies of the Privy app (spending and signing rules for wallets), without their rules, with pagination.
- `privy_get_policy`: Get a policy. Get one policy by policy id, with its rules.

### Your UsefulAPI plan (4)

- `privy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `privy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Privy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `privy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Privy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `privy_cancel_subscription`: Cancel the paid plan. Cancel every paid Privy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run privy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Privy in Claude or ChatGPT?

Check which wallets hold a token and how much. Review recent transactions of one wallet. Find the user behind an email or wallet address. Review the policies of the app. Browse and search the users of the app. See [what you can do](https://usefulapi.io/privy/#uses) for the details.

### Is this an official Privy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Privy. The server calls the Privy API with your own Privy access, so it sees only the data that your account can see.

### How do I connect Privy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Privy by UsefulAPI** and the URL `https://privy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Privy app ID** and **Privy app secret**. Then turn on **Privy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http privy https://privy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/privy/#connect).

### How do I connect Privy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Privy by UsefulAPI** and the URL `https://privy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Privy app ID** and **Privy app secret**. Then install **Privy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Privy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Privy app ID** and **Privy app secret**. See [Before you connect](https://usefulapi.io/privy/#setup) for where to find them.

### Do I put my Privy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Privy app ID** and **Privy app secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Privy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Privy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Privy.

### Can the AI change my Privy data?

All 11 Privy tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`privy_usage_status` is free). They do not change the limits of the Privy API, which still apply. Each subscription covers this Privy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `privy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `privy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `privy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Privy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `privy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Privy MCP server page](https://usefulapi.io/privy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
