# Comgate MCP server

> Read payments and bank transfers; create, cancel and refund payments in Comgate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Comgate).

- Server URL: https://comgate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/comgate/

## Connect Comgate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Comgate by UsefulAPI, URL https://comgate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Comgate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcomgate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http comgate https://comgate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install comgate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Comgate by UsefulAPI' https://comgate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add comgate --url https://comgate.usefulapi.io/mcp`, then `codex mcp login comgate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Comgate by UsefulAPI, URL https://comgate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Comgate by UsefulAPI, URL https://comgate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://comgate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Merchant ID** and **Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Comgate Client Portal → **e-shop settings → e-shop connection**. Your credentials are used only to call the Comgate API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which payments are still pending, and which were paid today?
- Show the status and payer details for payment AB12-CD34-EF56.
- Create a 1,250 CZK payment request for order 445566 and send me the payment link.
- Refund 300 CZK of payment AB12-CD34-EF56.
- Which bank transfers did Comgate pay out on 2026-11-20, and what do they contain?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Comgate server only.

## Tools (11)

### Read only (4)

- `comgate_list_payment_methods`: List payment methods. List the payment methods this merchant can offer (id, group, name). Use an id as the `method` value when creating a payment.
- `comgate_get_payment`: Get payment status. Get one payment by transId: status (PENDING, PAID, CANCELLED or AUTHORIZED), amount, currency, refId, method, fee and the payer's contact fields.
- `comgate_list_transfers`: List bank transfers for a date. List the bank transfers (payouts to the merchant account) recorded for one date. Use a transferId from the result with comgate\_get\_transfer.
- `comgate_get_transfer`: Get a bank transfer. Get one bank transfer by transferId: its date, amount and the payments it contains.

### Changes data (3)

- `comgate_create_payment`: Create a payment request. Create a payment that a payer completes on the Comgate page. Returns transId and the redirect URL to send the payer to. Money moves only when the payer pays. Without `test: true` the payment is a live production payment.
- `comgate_cancel_payment`: Cancel a pending payment. Cancel a payment that is still PENDING (the payer has not paid). A paid payment cannot be cancelled: use comgate\_refund\_payment.
- `comgate_refund_payment`: Refund a paid payment. Refund all or part of a PAID payment. Money goes back to the payer, and the refund cannot be undone. Amount is in the smallest unit (cents or pennies).

### Your UsefulAPI plan (4)

- `comgate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `comgate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Comgate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `comgate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Comgate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `comgate_cancel_subscription`: Cancel the paid plan. Cancel every paid Comgate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run comgate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Comgate in Claude or ChatGPT?

Check the status of a payment. Create a payment link for an order. Cancel a payment the payer did not complete. Refund part of a paid payment. Check which bank transfers were paid out on a date. See [what you can do](https://usefulapi.io/comgate/#uses) for the details.

### Is this an official Comgate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Comgate. The server calls the Comgate API with your own Comgate access, so it sees only the data that your account can see.

### How do I connect Comgate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Comgate by UsefulAPI** and the URL `https://comgate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Merchant ID** and **Secret**. Then turn on **Comgate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http comgate https://comgate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/comgate/#connect).

### How do I connect Comgate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Comgate by UsefulAPI** and the URL `https://comgate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Merchant ID** and **Secret**. Then install **Comgate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Comgate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Merchant ID** and **Secret**. See [Before you connect](https://usefulapi.io/comgate/#setup) for where to find them.

### Do I put my Comgate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Merchant ID** and **Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Comgate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Comgate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Comgate.

### Can the AI change my Comgate data?

Yes, if you approve it. 3 of the 7 Comgate tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`comgate_usage_status` is free). They do not change the limits of the Comgate API, which still apply. Each subscription covers this Comgate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `comgate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `comgate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `comgate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Comgate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `comgate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Comgate MCP server page](https://usefulapi.io/comgate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
