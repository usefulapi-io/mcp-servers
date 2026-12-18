# Givebutter MCP server

> Read campaigns, donations, donors, funds, pledges and payouts in Givebutter. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Givebutter).

- Server URL: https://givebutter.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/givebutter/

## Connect Givebutter to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Givebutter by UsefulAPI, URL https://givebutter.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Givebutter%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgivebutter.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http givebutter https://givebutter.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install givebutter@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Givebutter by UsefulAPI' https://givebutter.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add givebutter --url https://givebutter.usefulapi.io/mcp`, then `codex mcp login givebutter`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Givebutter by UsefulAPI, URL https://givebutter.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Givebutter by UsefulAPI, URL https://givebutter.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://givebutter.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Givebutter API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Givebutter → **Settings → Integrations → API Keys** (Create New API Key). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which campaigns raised the most money this year?
- List the donations made in the last 30 days and their totals.
- Show each fund and how much it has raised.
- Who are our recurring donors and what are their plans?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Givebutter server only.

## Tools (27)

### Read only (23)

- `givebutter_list_campaigns`: List campaigns. List fundraising campaigns in the account, with their titles, status and goals. Good first call to find a campaign id.
- `givebutter_get_campaign`: Get a campaign. Get one campaign with its settings, status and goal.
- `givebutter_list_campaign_members`: List campaign members. List the members (fundraisers) who joined one campaign.
- `givebutter_list_campaign_teams`: List campaign teams. List the teams of one campaign, with their goals and totals.
- `givebutter_list_campaign_tickets`: List campaign tickets. List the ticket items (for example event tickets) that one campaign sells.
- `givebutter_list_contacts`: List contacts. List contacts (donors and supporters) with optional filters on type, email, name, creation and update dates, tags and sort order. Contacts are personal data: ask for only what is needed.
- `givebutter_get_contact`: Get a contact. Get one contact (donor or supporter) with its details and totals.
- `givebutter_list_transactions`: List transactions. List transactions (donations, payments and refunds) with date, method, contact and scope filters. Transactions include donor data.
- `givebutter_get_transaction`: Get a transaction. Get one transaction with its amount, method, line items and contact.
- `givebutter_list_funds`: List funds. List the funds (designations) that donations can go to.
- `givebutter_get_fund`: Get a fund. Get one fund (designation).
- `givebutter_list_pledges`: List pledges. List pledges (promised donations) with their status, amount and amount remaining. Check the status field before you count a pledge as open.
- `givebutter_get_pledge`: Get a pledge. Get one pledge (promised donation).
- `givebutter_list_payouts`: List payouts. List payouts (money sent from Givebutter to a bank account, debit card or Wallet) with their status. Check the status before you count a payout as paid.
- `givebutter_get_payout`: Get a payout. Get one payout with its amount, fees and date.
- `givebutter_list_recurring_plans`: List recurring plans. List recurring donation plans (monthly and other repeating gifts).
- `givebutter_list_households`: List households. List households (groups of contacts such as a family), with filters on the head contact and name query.
- `givebutter_get_household`: Get a household. Get one household with its head contact.
- `givebutter_list_tickets`: List tickets. List tickets sold for events in the account.
- `givebutter_get_ticket`: Get a ticket. Get one ticket sold for an event.
- `givebutter_list_messages`: List messages. List messages (sent or scheduled) with their channel (for example email or SMS), status and recipient count.
- `givebutter_get_message`: Get a message. Get one message with its channel (for example email or SMS), status, sent or scheduled time and recipient count.
- `givebutter_list_webhooks`: List webhooks. List the webhooks that send Givebutter events to other systems. The signing secret and the URL path are hidden.

### Your UsefulAPI plan (4)

- `givebutter_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `givebutter_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Givebutter tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `givebutter_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Givebutter (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `givebutter_cancel_subscription`: Cancel the paid plan. Cancel every paid Givebutter subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run givebutter\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Givebutter in Claude or ChatGPT?

List campaigns and read one campaign. Review teams and members of a campaign. Review transactions for a period. Look up a donor and read the totals. Track funds, pledges and payouts. Review recurring donation plans. See [what you can do](https://usefulapi.io/givebutter/#uses) for the details.

### Is this an official Givebutter product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Givebutter. The server calls the Givebutter API with your own Givebutter access, so it sees only the data that your account can see.

### How do I connect Givebutter to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Givebutter by UsefulAPI** and the URL `https://givebutter.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Givebutter API key**. Then turn on **Givebutter by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http givebutter https://givebutter.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/givebutter/#connect).

### How do I connect Givebutter to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Givebutter by UsefulAPI** and the URL `https://givebutter.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Givebutter API key**. Then install **Givebutter by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Givebutter MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Givebutter API key**. See [Before you connect](https://usefulapi.io/givebutter/#setup) for where to find it.

### Do I put my Givebutter key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Givebutter API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Givebutter credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Givebutter API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Givebutter.

### Can the AI change my Givebutter data?

All 23 Givebutter tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`givebutter_usage_status` is free). They do not change the limits of the Givebutter API, which still apply. Each subscription covers this Givebutter server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `givebutter_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `givebutter_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `givebutter_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Givebutter tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `givebutter_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Givebutter MCP server page](https://usefulapi.io/givebutter/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
