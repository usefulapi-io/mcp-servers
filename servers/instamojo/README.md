# Instamojo MCP server

> Read Instamojo payment requests, payments and refunds; create payment links and refund payments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Instamojo).

- Server URL: https://instamojo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/instamojo/

## Connect Instamojo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Instamojo by UsefulAPI, URL https://instamojo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Instamojo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finstamojo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http instamojo https://instamojo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install instamojo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Instamojo by UsefulAPI' https://instamojo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add instamojo --url https://instamojo.usefulapi.io/mcp`, then `codex mcp login instamojo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Instamojo by UsefulAPI, URL https://instamojo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Instamojo by UsefulAPI, URL https://instamojo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://instamojo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Private API Key** and **Private Auth Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both on [instamojo.com/integrations](https://www.instamojo.com/integrations/). The keys act on your whole account, so treat them like a password. They are used only to call the Instamojo API on your behalf and are never shown to anyone.

## Example requests

- Which of my payment requests are still pending?
- Show the payments made against my latest payment request.
- Create a payment link for 1500 INR for 'Workshop seat' and give me the URL.
- List my refunds from this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Instamojo server only.

## Tools (13)

### Read only (5)

- `instamojo_list_payment_requests`: List payment requests. List the payment requests (payment links) of the account with id, purpose, amount (INR), buyer, status (Pending, Sent, Failed, Completed), short and long URL and timestamps. Paged: use next\_page.
- `instamojo_get_payment_request`: Get payment request. One payment request by id, with its status and the payments made against it (the payment ids go to instamojo\_get\_payment).
- `instamojo_get_payment`: Get payment. One payment by its id (MOJO...): status (Credit = paid, Failed), amount, fees, buyer, instrument (card, UPI, netbanking, wallet), failure reason, payout and the payment request it belongs to.
- `instamojo_list_refunds`: List refunds. List refunds with id (case id), payment id, status, reason type, refund and total amount (INR) and date. Paged: use next\_page.
- `instamojo_get_refund`: Get refund. One refund by its id (the case id from instamojo\_list\_refunds, e.g. C5c0751272).

### Changes data (4)

- `instamojo_create_payment_request`: Create payment request. WRITE: create a payment request (a payment link) and return its id and URLs (longurl, shorturl) to share with the buyer. Amount is in INR. The buyer is NOT emailed or texted unless send\_email / send\_sms is true (they then need email / phone). Nothing is charged; the buyer pays on the link.
- `instamojo_disable_payment_request`: Disable payment request. WRITE: disable a payment request so its link no longer accepts payments (instamojo\_enable\_payment\_request undoes it). Existing payments are not touched.
- `instamojo_enable_payment_request`: Enable payment request. WRITE: enable a previously disabled payment request so its link accepts payments again.
- `instamojo_create_refund`: Create refund. WRITE (moves money): refund a payment, in full or in part. Instamojo allows only ONE refund per payment, so a partial refund cannot be topped up later. Without confirm: true nothing is sent and the call returns a preview of the refund; ask the user to confirm, then call again with confirm: true. Reason types: RFD = duplicate/delayed payment, TNR = product/service no longer available, QFL = customer not satisfied, QNR = product lost/damaged, EWN = digital download issue, TAN = event was canceled/changed, PTH = problem not described above.

### Your UsefulAPI plan (4)

- `instamojo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `instamojo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Instamojo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `instamojo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Instamojo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `instamojo_cancel_subscription`: Cancel the paid plan. Cancel every paid Instamojo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run instamojo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Instamojo in Claude or ChatGPT?

Find payment requests that are still pending. See the payments made on a payment request. List and check refunds. Create a payment link for an amount. Turn a payment link off or on, or refund a payment. See [what you can do](https://usefulapi.io/instamojo/#uses) for the details.

### Is this an official Instamojo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Instamojo. The server calls the Instamojo API with your own Instamojo access, so it sees only the data that your account can see.

### How do I connect Instamojo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Instamojo by UsefulAPI** and the URL `https://instamojo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Private API Key** and **Private Auth Token**. Then turn on **Instamojo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http instamojo https://instamojo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/instamojo/#connect).

### How do I connect Instamojo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Instamojo by UsefulAPI** and the URL `https://instamojo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Private API Key** and **Private Auth Token**. Then install **Instamojo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Instamojo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Private API Key** and **Private Auth Token**. See [Before you connect](https://usefulapi.io/instamojo/#setup) for where to find them.

### Do I put my Instamojo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Private API Key** and **Private Auth Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Instamojo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Instamojo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Instamojo.

### Can the AI change my Instamojo data?

Yes, if you approve it. 4 of the 9 Instamojo tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`instamojo_usage_status` is free). They do not change the limits of the Instamojo API, which still apply. Each subscription covers this Instamojo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `instamojo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `instamojo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `instamojo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Instamojo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `instamojo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Instamojo MCP server page](https://usefulapi.io/instamojo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
