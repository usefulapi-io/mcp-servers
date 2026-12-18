# ProAbono MCP server

> Read subscriptions, offers, usage and invoices; create or update customers in ProAbono. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ProAbono).

- Server URL: https://proabono.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/proabono/

## Connect ProAbono to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ProAbono by UsefulAPI, URL https://proabono.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ProAbono%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fproabono.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http proabono https://proabono.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install proabono@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ProAbono by UsefulAPI' https://proabono.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add proabono --url https://proabono.usefulapi.io/mcp`, then `codex mcp login proabono`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ProAbono by UsefulAPI, URL https://proabono.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ProAbono by UsefulAPI, URL https://proabono.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://proabono.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ProAbono business number**, **ProAbono agent key (username)** and **ProAbono API key (password)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the ProAbono BackOffice open **Integration → API**. The business number is the digits in the Endpoint API field (api-**number**.proabono.com). The agent key is the username and the API key is the password. Your keys are sent only to call the API on your behalf and to derive a private account id.

## Example requests

- Which customers are on the Pro offer, and when is each next billing date?
- Show the invoices for customer cust-42 from the last six months.
- How much of the included API calls did each customer use this month?
- Create or update the customer cust-43 with the email they gave us.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ProAbono server only.

## Tools (20)

### Read only (15)

- `proabono_list_customers`: List customers. List customers of the business with their reference, name, email, status and currency. Filter by segment or by a feature.
- `proabono_get_customer`: Get customer. Get one customer by reference: name, email, language, status and affiliation. Pass reference\_offer to include the hosted subscribe link for that offer.
- `proabono_get_customer_billing_address`: Get customer billing address. Get the billing address and tax information of one customer.
- `proabono_get_customer_payment_settings`: Get customer payment settings. Get the payment settings of one customer: payment type, billing mode, next billing date, invoice note and grey-list flag.
- `proabono_list_customer_balance_lines`: List balance lines. List balance lines (credits and debits not yet invoiced) for a customer, subscription or feature.
- `proabono_list_subscriptions`: List subscriptions. List subscriptions with status, offer, period dates, next billing date and recurring amount. Filter by segment, customer or buyer.
- `proabono_get_subscription`: Get subscription. Get the subscription of one customer: status, offer, dates, next billing date, recurring and trial amounts and features.
- `proabono_list_offers`: List offers. List offers (plans) of a segment with name, price, currency, recurrence and visibility. Pass reference\_customer to see the offers that customer may buy.
- `proabono_get_offer`: Get offer. Get one offer by reference: name, description, price, recurrence, trial and included features.
- `proabono_list_features`: List features. List the features (entitlements and metered counters) of a segment with title, type and visibility.
- `proabono_get_feature`: Get feature. Get one feature by reference: title, description, type and visibility.
- `proabono_get_customer_usage`: Get customer usage. Get one usage line for one customer or subscription: the current and included quantity and the period. For an on/off feature, IsEnabled and IsIncluded carry the result.
- `proabono_list_customer_usages`: List customer usages. List usage lines, optionally for one customer, one feature or one subscription. Metered features show consumption against the included quantity; on/off features show IsEnabled and IsIncluded.
- `proabono_list_invoices`: List invoices. List invoices with number, dates, amounts, currency, state and payment status. Filter by customer or subscription.
- `proabono_get_invoice`: Get invoice. Get one invoice by its full number (e.g. the number printed on the invoice).

### Changes data (1)

- `proabono_upsert_customer`: Create or update customer. Create a customer, or update it when reference\_customer already exists (matched by reference). An update overwrites the name, email and language you send. Does not create a subscription.

### Your UsefulAPI plan (4)

- `proabono_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `proabono_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ProAbono tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `proabono_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ProAbono (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `proabono_cancel_subscription`: Cancel the paid plan. Cancel every paid ProAbono subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run proabono\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ProAbono in Claude or ChatGPT?

Check subscriptions and next billing dates. Review invoices for one customer. Check included usage per customer. Find the offers a customer may buy. Create or update a customer record. See [what you can do](https://usefulapi.io/proabono/#uses) for the details.

### Is this an official ProAbono product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ProAbono. The server calls the ProAbono API with your own ProAbono access, so it sees only the data that your account can see.

### How do I connect ProAbono to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ProAbono by UsefulAPI** and the URL `https://proabono.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ProAbono business number**, **ProAbono agent key (username)** and **ProAbono API key (password)**. Then turn on **ProAbono by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http proabono https://proabono.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/proabono/#connect).

### How do I connect ProAbono to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ProAbono by UsefulAPI** and the URL `https://proabono.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ProAbono business number**, **ProAbono agent key (username)** and **ProAbono API key (password)**. Then install **ProAbono by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ProAbono MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ProAbono business number**, **ProAbono agent key (username)** and **ProAbono API key (password)**. See [Before you connect](https://usefulapi.io/proabono/#setup) for where to find them.

### Do I put my ProAbono key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ProAbono business number**, **ProAbono agent key (username)** and **ProAbono API key (password)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ProAbono credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ProAbono API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ProAbono.

### Can the AI change my ProAbono data?

Yes, if you approve it. 1 of the 16 ProAbono tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`proabono_usage_status` is free). They do not change the limits of the ProAbono API, which still apply. Each subscription covers this ProAbono server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `proabono_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `proabono_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `proabono_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ProAbono tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `proabono_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ProAbono MCP server page](https://usefulapi.io/proabono/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
