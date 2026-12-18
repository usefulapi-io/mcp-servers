# Outseta MCP server

> Read CRM accounts, billing, email lists and support cases in Outseta. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Outseta).

- Server URL: https://outseta.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/outseta/

## Connect Outseta to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Outseta by UsefulAPI, URL https://outseta.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Outseta%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foutseta.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http outseta https://outseta.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install outseta@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Outseta by UsefulAPI' https://outseta.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add outseta --url https://outseta.usefulapi.io/mcp`, then `codex mcp login outseta`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Outseta by UsefulAPI, URL https://outseta.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Outseta by UsefulAPI, URL https://outseta.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://outseta.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Outseta account name**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in Outseta → **Settings → Integrations → API Keys**. The secret is shown only once, when the key is created. Keys stay on this server and are used only to call the Outseta API on your behalf.

## Example requests

- Which accounts signed up in the last 30 days, and what plan are they on?
- List our open support cases and their status.
- Show the unpaid invoices and who they belong to.
- Which email list has the most subscribers?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Outseta server only.

## Tools (29)

### Read only (25)

- `outseta_list_accounts`: List accounts. List CRM accounts (customers and companies) with their stage and current subscription. Filter by free text (q) or segment.
- `outseta_get_account`: Get an account. Get one CRM account by Uid, with its subscription and billing details.
- `outseta_list_people`: List people. List CRM people (contacts and users) with their email and account link. Filter by free text (q).
- `outseta_get_person`: Get a person. Get one CRM person by Uid.
- `outseta_list_deals`: List deals. List CRM deals (sales opportunities) with their owner and stage. Filter by free text (q) or owner.
- `outseta_get_deal`: Get a deal. Get one CRM deal by Uid.
- `outseta_list_subscriptions`: List subscriptions. List billing subscriptions (Stripe-backed billing v3) with status, items and renewal dates.
- `outseta_list_invoices`: List invoices. List invoices (billing v3) with status, totals and the account they belong to.
- `outseta_get_invoice`: Get an invoice. Get one invoice by Uid, with its status and totals.
- `outseta_list_products`: List products. List billing products (billing v3) that subscriptions and plans are built from.
- `outseta_get_product`: Get a product. Get one billing product by Uid.
- `outseta_list_coupons`: List coupons. List discount coupons (billing v3).
- `outseta_get_coupon`: Get a coupon. Get one discount coupon by Uid.
- `outseta_list_email_lists`: List email lists. List email lists (audiences) of the account.
- `outseta_get_email_list`: Get an email list. Get one email list by Uid.
- `outseta_list_email_list_subscribers`: List email list subscribers. List the subscribers of one email list.
- `outseta_list_broadcasts`: List broadcasts. List one-off email broadcast campaigns with their status.
- `outseta_get_broadcast`: Get a broadcast. Get one broadcast campaign by Uid, with its content settings and status.
- `outseta_list_support_cases`: List support cases. List support cases (help desk tickets) with status and the person who opened them.
- `outseta_get_support_case`: Get a support case. Get one support case by Uid, with its status and messages.
- `outseta_list_knowledge_articles`: List knowledge base articles. List help-center knowledge base articles. Filter by free text (q) or tag.
- `outseta_get_knowledge_article`: Get a knowledge base article. Get one knowledge base article by Uid, with its body.
- `outseta_list_tags`: List tags. List tags of the account, optionally for one entity type. Use a tag Uid in the filters of other list tools.
- `outseta_list_attribute_definitions`: List custom attribute definitions. List the custom property definitions for one entity type (for example Account, Person or Deal).
- `outseta_list_activities`: List activities. List account activity (events such as sign-ups, payments and emails), optionally for one entity.

### Your UsefulAPI plan (4)

- `outseta_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `outseta_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Outseta tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `outseta_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Outseta (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `outseta_cancel_subscription`: Cancel the paid plan. Cancel every paid Outseta subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run outseta\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Outseta in Claude or ChatGPT?

Review accounts and their subscriptions. Review invoices and their totals. Look up support cases and help articles. Check email list sizes and broadcasts. Review deals, products and coupons. See [what you can do](https://usefulapi.io/outseta/#uses) for the details.

### Is this an official Outseta product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Outseta. The server calls the Outseta API with your own Outseta access, so it sees only the data that your account can see.

### How do I connect Outseta to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Outseta by UsefulAPI** and the URL `https://outseta.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Outseta account name**, **API key** and **API secret**. Then turn on **Outseta by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http outseta https://outseta.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/outseta/#connect).

### How do I connect Outseta to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Outseta by UsefulAPI** and the URL `https://outseta.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Outseta account name**, **API key** and **API secret**. Then install **Outseta by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Outseta MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Outseta account name**, **API key** and **API secret**. See [Before you connect](https://usefulapi.io/outseta/#setup) for where to find them.

### Do I put my Outseta key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Outseta account name**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Outseta credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Outseta API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Outseta.

### Can the AI change my Outseta data?

All 25 Outseta tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`outseta_usage_status` is free). They do not change the limits of the Outseta API, which still apply. Each subscription covers this Outseta server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `outseta_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `outseta_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `outseta_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Outseta tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `outseta_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Outseta MCP server page](https://usefulapi.io/outseta/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
