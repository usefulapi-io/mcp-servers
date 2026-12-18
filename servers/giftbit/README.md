# Giftbit MCP server

> Browse reward brands, order and cancel rewards, resend emails and check balances in Giftbit. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Giftbit).

- Server URL: https://giftbit.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/giftbit/

## Connect Giftbit to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Giftbit by UsefulAPI, URL https://giftbit.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Giftbit%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgiftbit.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http giftbit https://giftbit.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install giftbit@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Giftbit by UsefulAPI' https://giftbit.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add giftbit --url https://giftbit.usefulapi.io/mcp`, then `codex mcp login giftbit`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Giftbit by UsefulAPI, URL https://giftbit.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Giftbit by UsefulAPI, URL https://giftbit.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://giftbit.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Giftbit API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the token in Giftbit → **Account → API keys**. Testbed has no real rewards and sends test emails. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which reward brands can I order in the US, and what are their price limits?
- Show me the rewards we sent last week and which ones are still unclaimed.
- Send a 25 USD Amazon reward by email to jane@example.com (I will confirm the details first).
- Create five shortlink rewards for a 10 USD coffee brand so I can hand them out at the event.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Giftbit server only.

## Tools (18)

### Read only (8)

- `giftbit_list_brands`: List reward brands. List reward brands with brand\_code, name, image and allowed price. Use the brand\_code in an order. Filter by region, currency, price range, search text or embeddable.
- `giftbit_get_brand`: Get a reward brand. Get extended information for one brand: allowed prices, terms and disclaimer.
- `giftbit_list_regions`: List regions. List the regions. A region id filters brands and requests a Full Catalog reward (every brand in the region).
- `giftbit_list_rewards`: List rewards. List rewards ordered earlier through the API, with recipient, price, brand, delivery and redemption status. Dates are Pacific time.
- `giftbit_get_reward`: Get a reward. Get one reward by its uuid: recipient, price, brand, delivery and redemption status.
- `giftbit_get_order`: Get an order. Get the status of an order (email or shortlink), with its contacts, price, brand codes and delivery counts.
- `giftbit_get_link_urls`: Get link URLs. Get the claim URLs of a shortlink or direct link order. The URLs are ready a short time after the order.
- `giftbit_get_funds`: Get account funds. Get the account balance by currency. Adding funds is not offered here: do it in the Giftbit web interface.

### Changes data (6)

- `giftbit_create_email_reward`: Order an email reward. ORDERS A REWARD AND CHARGES THE ACCOUNT. Giftbit emails the reward to one recipient. Give brand\_codes, region or gift\_template, plus price\_in\_cents. Without gift\_template, message and subject are required. In Testbed the email goes to the account owner, not the recipient.
- `giftbit_create_shortlink_order`: Order shortlink rewards. ORDERS REWARDS AND CHARGES THE ACCOUNT. Creates shortlink rewards (landing-page links) that you distribute yourself. No recipient is needed. Set link\_count. Read them with giftbit\_get\_link\_urls. POST /campaign with delivery\_type SHORTLINK.
- `giftbit_create_direct_link_order`: Order direct link rewards. ORDERS REWARDS AND CHARGES THE ACCOUNT. Creates direct links that go straight to the claim steps, with minimal Giftbit branding. Give brand\_codes (one region) or region for a Full Catalog. URLs come back in the response.
- `giftbit_create_embedded_reward`: Order an embedded reward. ORDERS ONE REWARD AND CHARGES THE ACCOUNT. Returns a gift\_link where the reward code is revealed at once, for in-app delivery. Embedded rewards are claimed at once and cannot be cancelled.
- `giftbit_resend_reward`: Resend a reward. SENDS THE REWARD EMAIL AGAIN to the recipient. Email rewards only; embedded rewards cannot be resent.
- `giftbit_cancel_reward`: Cancel a reward. CANCELS A REWARD. Not possible once the recipient has claimed it; embedded rewards cannot be cancelled.

### Your UsefulAPI plan (4)

- `giftbit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `giftbit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Giftbit tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `giftbit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Giftbit (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `giftbit_cancel_subscription`: Cancel the paid plan. Cancel every paid Giftbit subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run giftbit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Giftbit in Claude or ChatGPT?

Browse reward brands for a region. Check rewards and their redemption status. Check the account balance. Email one reward to a recipient. Create shortlink rewards for an event. Cancel a reward that nobody has claimed. See [what you can do](https://usefulapi.io/giftbit/#uses) for the details.

### Is this an official Giftbit product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Giftbit. The server calls the Giftbit API with your own Giftbit access, so it sees only the data that your account can see.

### How do I connect Giftbit to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Giftbit by UsefulAPI** and the URL `https://giftbit.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment** and **Giftbit API token**. Then turn on **Giftbit by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http giftbit https://giftbit.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/giftbit/#connect).

### How do I connect Giftbit to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Giftbit by UsefulAPI** and the URL `https://giftbit.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment** and **Giftbit API token**. Then install **Giftbit by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Giftbit MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment** and **Giftbit API token**. See [Before you connect](https://usefulapi.io/giftbit/#setup) for where to find them.

### Do I put my Giftbit key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Giftbit API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Giftbit credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Giftbit API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Giftbit.

### Can the AI change my Giftbit data?

Yes, if you approve it. 6 of the 14 Giftbit tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`giftbit_usage_status` is free). They do not change the limits of the Giftbit API, which still apply. Each subscription covers this Giftbit server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `giftbit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `giftbit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `giftbit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Giftbit tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `giftbit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Giftbit MCP server page](https://usefulapi.io/giftbit/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
