# Omise MCP server

> Read charges, refunds, disputes and balance; capture charges and create refunds in Omise. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Omise).

- Server URL: https://omise.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/omise/

## Connect Omise to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Omise by UsefulAPI, URL https://omise.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Omise%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fomise.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http omise https://omise.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install omise@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Omise by UsefulAPI' https://omise.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add omise --url https://omise.usefulapi.io/mcp`, then `codex mcp login omise`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Omise by UsefulAPI, URL https://omise.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Omise by UsefulAPI, URL https://omise.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://omise.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Omise secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Omise Dashboard → **Settings → Keys**. Start with a test key (`skey_test_`); a live key (`skey_live_`) creates real refunds and captures. The key is sent to Omise on each call and is never shown to anyone.

## Example requests

- Which payments failed this week, and what were the failure codes?
- What is our current balance and how much of it is transferable?
- Refund 2,500 THB of charge chrg\_… because the order was cancelled.
- Show the open disputes and the date each one is due.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Omise server only.

## Tools (23)

### Read only (14)

- `omise_get_account`: Get the account. Return the Omise account behind the secret key: id, email, business details and transfer settings.
- `omise_get_balance`: Get the balance. Return the current balance: total, transferable and reserve amounts, in the account currency.
- `omise_list_charges`: List charges. List payments (charges). Pass order reverse\_chronological for newest first. Filter by status, customer or time window.
- `omise_get_charge`: Get a charge. Return one charge by id: amount, status, card, refunded amount, failure code and metadata.
- `omise_list_refunds`: List refunds. List refunds across the account. Pass order reverse\_chronological for newest first.
- `omise_list_charge_refunds`: List refunds of a charge. List the refunds made against one charge.
- `omise_get_refund`: Get a refund. Return one refund of a charge by its id: amount, status, reason and metadata.
- `omise_list_customers`: List customers. List customers. Pass order reverse\_chronological for newest first.
- `omise_get_customer`: Get a customer. Return one customer by id: email, description, default card and metadata.
- `omise_list_customer_cards`: List a customer's cards. List the saved cards of one customer. Card numbers are masked by Omise.
- `omise_list_disputes`: List disputes. List chargebacks (disputes). Pass order reverse\_chronological for newest first. Use omise\_get\_dispute for the evidence due date and amount.
- `omise_get_dispute`: Get a dispute. Return one dispute by id: amount, status, reason, due date and the charge it belongs to.
- `omise_list_events`: List events. List account events (for example charge.complete or refund.create). Pass order reverse\_chronological for newest first.
- `omise_get_event`: Get an event. Return one event by id, with the object it describes.

### Changes data (5)

- `omise_create_customer`: Create a customer. Create a customer record (email, description, metadata). Creates no charge and moves no money.
- `omise_update_customer`: Update a customer. Change a customer's email, description or metadata. Other fields stay unchanged. Setting the same values again has no effect.
- `omise_update_charge`: Update a charge. Change a charge's description or metadata only. The amount and the payment are not changed.
- `omise_capture_charge`: Capture a charge. Capture an authorized charge so the money moves to the account. Omit capture\_amount to capture the full authorized amount. Only charges created without immediate capture can be captured.
- `omise_create_refund`: Create a refund. Refund money from a charge to the card holder. A refund is final and cannot be undone. The amount cannot exceed the refundable balance of the charge.

### Your UsefulAPI plan (4)

- `omise_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `omise_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Omise tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `omise_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Omise (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `omise_cancel_subscription`: Cancel the paid plan. Cancel every paid Omise subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run omise\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Omise in Claude or ChatGPT?

Review failed payments and their codes. Check the balance and the account. Follow up on disputes. Refund a charge. Capture an authorized charge. See [what you can do](https://usefulapi.io/omise/#uses) for the details.

### Is this an official Omise product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Omise. The server calls the Omise API with your own Omise access, so it sees only the data that your account can see.

### How do I connect Omise to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Omise by UsefulAPI** and the URL `https://omise.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Omise secret key**. Then turn on **Omise by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http omise https://omise.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/omise/#connect).

### How do I connect Omise to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Omise by UsefulAPI** and the URL `https://omise.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Omise secret key**. Then install **Omise by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Omise MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Omise secret key**. See [Before you connect](https://usefulapi.io/omise/#setup) for where to find it.

### Do I put my Omise key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Omise secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Omise credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Omise API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Omise.

### Can the AI change my Omise data?

Yes, if you approve it. 5 of the 19 Omise tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`omise_usage_status` is free). They do not change the limits of the Omise API, which still apply. Each subscription covers this Omise server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `omise_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `omise_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `omise_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Omise tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `omise_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Omise MCP server page](https://usefulapi.io/omise/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
