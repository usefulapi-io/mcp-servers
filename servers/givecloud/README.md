# Givecloud MCP server

> Read supporters, contributions, recurring donations, fundraising products and feed posts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Givecloud).

- Server URL: https://givecloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/givecloud/

## Connect Givecloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Givecloud by UsefulAPI, URL https://givecloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Givecloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgivecloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http givecloud https://givecloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install givecloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Givecloud by UsefulAPI' https://givecloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add givecloud --url https://givecloud.usefulapi.io/mcp`, then `codex mcp login givecloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Givecloud by UsefulAPI, URL https://givecloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Givecloud by UsefulAPI, URL https://givecloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://givecloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Givecloud account** and **Givecloud personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a dedicated token in **My Profile → Personal Access Tokens**. Enter only the account label from **account.givecloud.co**; custom domains are not supported. API access must be enabled for your account. These tools only read data, but your token may allow broader actions: revoke it in Givecloud to disconnect. Requested donor identities, emails, donation amounts and other selected business data pass through UsefulAPI to your chosen AI client and model provider. Addresses, payment instruments, child/sponsorship records and arbitrary custom fields are omitted. Billing and usage are per account/token pair; rotating the token creates a separate identity. Independent integration, not an official Givecloud product.

## Example requests

- Find supporters matching this name and show their contact and consent status.
- Show this month's contributions and their donation totals.
- List recurring donations and their next billing dates.
- Find our fundraising products and compare progress toward their goals.
- Read recent posts from this Givecloud feed ID.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account/token pair, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account/token pair, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account/token pair, 1,000,000 tool calls / month

Each paid plan covers this Givecloud server only.

## Tools (14)

### Read only (10)

- `givecloud_list_supporters`: Search supporters. Read one page of supporters, with name/email and consent status. Addresses, payment details, custom fields and groups are omitted. Name and email are partial filters.
- `givecloud_list_contributions`: List contributions. Read one page of contribution amounts, status, supporter identity and selected line items. Payment instruments, addresses, custom fields, comments and sponsored-child data are omitted. Date filters are exclusive and UTC.
- `givecloud_list_recurring_profiles`: List recurring donation profiles. Read one page of recurring donation amounts, schedules, status and supporter identity. Payment instruments and addresses are omitted.
- `givecloud_list_products`: Search fundraising products. Read one page of products, prices, goals and selected variants. code is exact; name is partial.
- `givecloud_list_posts`: List feed posts. Read one page of posts in a known feed. Obtain the feed ID in Givecloud; this connector does not enumerate feeds. name is partial.
- `givecloud_get_supporter`: Get a supporter. Read one supporter by its Givecloud ID. Returns the same selected fields as the corresponding list tool. No business data is changed.
- `givecloud_get_contribution`: Get a contribution. Read one contribution by its Givecloud ID. Returns the same selected fields as the corresponding list tool. No business data is changed.
- `givecloud_get_recurring_profile`: Get a recurring profile. Read one recurring profile by its Givecloud ID. Returns the same selected fields as the corresponding list tool. No business data is changed.
- `givecloud_get_product`: Get a fundraising product. Read one fundraising product by its Givecloud ID. Returns the same selected fields as the corresponding list tool. No business data is changed.
- `givecloud_get_post`: Get a feed post. Read one feed post by its Givecloud ID. Returns the same selected fields as the corresponding list tool. A known feed\_id is required. No business data is changed.

### Your UsefulAPI plan (4)

- `givecloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `givecloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Givecloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `givecloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Givecloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `givecloud_cancel_subscription`: Cancel the paid plan. Cancel every paid Givecloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run givecloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Givecloud in Claude or ChatGPT?

Find a supporter and review consent. Review contributions for a reporting period. Review recurring donation schedules. Compare fundraising product goals. See [what you can do](https://usefulapi.io/givecloud/#uses) for the details.

### Is this an official Givecloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Givecloud. The server calls the Givecloud API with your own Givecloud access, so it sees only the data that your account can see.

### How do I connect Givecloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Givecloud by UsefulAPI** and the URL `https://givecloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Givecloud account** and **Givecloud personal access token**. Then turn on **Givecloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http givecloud https://givecloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/givecloud/#connect).

### How do I connect Givecloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Givecloud by UsefulAPI** and the URL `https://givecloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Givecloud account** and **Givecloud personal access token**. Then install **Givecloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Givecloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Givecloud account** and **Givecloud personal access token**. See [Before you connect](https://usefulapi.io/givecloud/#setup) for where to find them.

### Do I put my Givecloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Givecloud account** and **Givecloud personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Givecloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Givecloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Givecloud.

### Can the AI change my Givecloud data?

All 10 Givecloud tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`givecloud_usage_status` is free). They do not change the limits of the Givecloud API, which still apply. Each subscription covers this Givecloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `givecloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `givecloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `givecloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Givecloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `givecloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Givecloud MCP server page](https://usefulapi.io/givecloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
