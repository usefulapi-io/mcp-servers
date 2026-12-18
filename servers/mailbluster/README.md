# MailBluster MCP server

> Manage MailBluster leads, custom fields, products and orders: look up, add and update records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MailBluster).

- Server URL: https://mailbluster.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailbluster/

## Connect MailBluster to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MailBluster by UsefulAPI, URL https://mailbluster.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MailBluster%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailbluster.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailbluster https://mailbluster.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailbluster@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MailBluster by UsefulAPI' https://mailbluster.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailbluster --url https://mailbluster.usefulapi.io/mcp`, then `codex mcp login mailbluster`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MailBluster by UsefulAPI, URL https://mailbluster.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MailBluster by UsefulAPI, URL https://mailbluster.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailbluster.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MailBluster API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In MailBluster open your brand, go to **Settings -\> API keys** and click **Create new**. The key works for that one brand; API keys need a plan that includes API access. Your key is used only to call the MailBluster API on your behalf; it is never shown to anyone.

## Example requests

- Look up the lead customer@example.com and show their contact details.
- List the orders recorded for my shop with their totals.
- Which products have I registered for my shop's sales tracking?
- Add customer@example.com as a new lead with the first name Pat.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MailBluster server only.

## Tools (17)

### Read only (6)

- `mailbluster_list_fields`: List custom lead fields. List the brand's custom lead fields: id, label and merge tag. Use the merge tags as keys of `fields` when creating or updating leads.
- `mailbluster_get_lead`: Get lead. Get one lead by email address (the server computes the MD5 id MailBluster uses): name, custom fields, timezone, subscribed and opt-in status, tags, created/updated dates. MailBluster has no list-leads endpoint. GET /leads/{md5(email)}.
- `mailbluster_list_products`: List products. List product records (id, name, dates) the brand has registered for e-commerce tracking. Paged: the reply's meta has total and nextPageNo (null on the last page).
- `mailbluster_get_product`: Get product. Get one product record by the id you registered it under.
- `mailbluster_list_orders`: List orders. List order records (id, currency, total price, customer lead, campaign, line items). These are records kept in MailBluster for tracking; no payment is involved. Paged: see meta.nextPageNo.
- `mailbluster_get_order`: Get order. Get one order record by the id it was created with.

### Changes data (7)

- `mailbluster_create_field`: Create custom lead field. WRITE: create a custom lead field. The merge tag is the key used in lead `fields` and in email templates. Creating a field changes the brand's data model but sends nothing.
- `mailbluster_create_lead`: Create lead. WRITE: add a lead (contact) to the brand. `subscribed` defaults to FALSE: the lead is stored but is not subscribed to email. Only set subscribed=true when the person has given consent to receive email from this brand (the user is responsible for lawful consent); this server never subscribes anyone on its own. No email is sent by this tool (double opt-in is not offered). If the lead already exists the call fails unless overwrite\_existing=true, which replaces the stored data (then `subscribed` must be given explicitly).
- `mailbluster_update_lead`: Update lead. WRITE: change an existing lead's name, custom fields, email, timezone, IP address, subscription flag or tags (send only what should change). `subscribed` is left alone unless you pass it; false unsubscribes the lead, true re-subscribes. Only set subscribed=true when the person has given consent to receive email from this brand (the user is responsible for lawful consent); this server never subscribes anyone on its own. PUT /leads/{md5(email)}.
- `mailbluster_create_product`: Create product. WRITE: register a product record (your own id plus a name) so orders can reference it. Sends nothing to anyone and charges nothing.
- `mailbluster_update_product`: Update product. WRITE: rename a product record.
- `mailbluster_create_order`: Create order record. WRITE: record an order (a tracking record: it does not take payment, charge a card or send email). The customer's email becomes a lead if none exists, and the lead's tags are merged. `customer.subscribed` is REQUIRED because MailBluster would otherwise default it to true: pass false unless the customer has consented to email. For a customer who already exists, the value may replace their stored subscription state. Only set subscribed=true when the person has given consent to receive email from this brand (the user is responsible for lawful consent); this server never subscribes anyone on its own.
- `mailbluster_update_order`: Update order record. WRITE: change an order record's campaign, currency, total or items (send only what should change; `items`, when given, REPLACES all previous items). The customer cannot be changed here. No payment or email is involved.

### Your UsefulAPI plan (4)

- `mailbluster_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailbluster_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MailBluster tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailbluster_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MailBluster (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailbluster_cancel_subscription`: Cancel the paid plan. Cancel every paid MailBluster subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailbluster\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MailBluster in Claude or ChatGPT?

Look up a lead by email. Add a new lead or update an existing one. Add a custom lead field. Review order records with their totals. Check product records or register and rename one. Record an order or correct an order record. See [what you can do](https://usefulapi.io/mailbluster/#uses) for the details.

### Is this an official MailBluster product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MailBluster. The server calls the MailBluster API with your own MailBluster access, so it sees only the data that your account can see.

### How do I connect MailBluster to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MailBluster by UsefulAPI** and the URL `https://mailbluster.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MailBluster API key**. Then turn on **MailBluster by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailbluster https://mailbluster.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailbluster/#connect).

### How do I connect MailBluster to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MailBluster by UsefulAPI** and the URL `https://mailbluster.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MailBluster API key**. Then install **MailBluster by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MailBluster MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MailBluster API key**. See [Before you connect](https://usefulapi.io/mailbluster/#setup) for where to find it.

### Do I put my MailBluster key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MailBluster API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MailBluster credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MailBluster API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MailBluster.

### Can the AI change my MailBluster data?

Yes, if you approve it. 7 of the 13 MailBluster tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailbluster_usage_status` is free). They do not change the limits of the MailBluster API, which still apply. Each subscription covers this MailBluster server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailbluster_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailbluster_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailbluster_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MailBluster tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailbluster_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MailBluster MCP server page](https://usefulapi.io/mailbluster/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
