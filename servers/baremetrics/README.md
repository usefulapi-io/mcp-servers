# Baremetrics MCP server

> Read MRR, churn, customers, plans and events; add chart annotations in Baremetrics. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Baremetrics).

- Server URL: https://baremetrics.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/baremetrics/

## Connect Baremetrics to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Baremetrics by UsefulAPI, URL https://baremetrics.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Baremetrics%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbaremetrics.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http baremetrics https://baremetrics.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install baremetrics@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Baremetrics by UsefulAPI' https://baremetrics.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add baremetrics --url https://baremetrics.usefulapi.io/mcp`, then `codex mcp login baremetrics`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Baremetrics by UsefulAPI, URL https://baremetrics.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Baremetrics by UsefulAPI, URL https://baremetrics.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://baremetrics.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Baremetrics API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Baremetrics → **Settings → API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What is our MRR and ARR this month compared with 30 days ago?
- Which customers drove the MRR drop last week?
- Show churn per plan for the last 90 days.
- Add an annotation on the MRR chart for yesterday's price change.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Baremetrics server only.

## Tools (24)

### Read only (19)

- `baremetrics_get_account`: Get account. Get the Baremetrics account: company name, default currency and creation date.
- `baremetrics_list_sources`: List sources. List the connected data sources (for example Stripe, Recurly, or Baremetrics-managed data). Each source id scopes the customer, plan, subscription, charge and event tools.
- `baremetrics_get_metrics_summary`: Get metrics summary. Get all key SaaS metrics (MRR, ARR, ARPU, LTV, churn, new customers and more) per day for a date range.
- `baremetrics_get_metric`: Get metric time series. Get the daily time series of one metric for a date range, with an optional comparison to N days earlier.
- `baremetrics_get_metric_customers`: Get customers for a metric. List the customers that contribute to one metric for a date range (for example who drove MRR changes).
- `baremetrics_get_metric_plans`: Get plan breakout for a metric. Break one metric down by plan for a date range (for example MRR per plan).
- `baremetrics_get_cohorts`: Get cohort retention. Get cohort analysis (customer retention by signup month).
- `baremetrics_list_customers`: List customers. List or search the customers of one source.
- `baremetrics_get_customer`: Get customer. Get one customer by id.
- `baremetrics_list_customer_events`: List customer events. List the event history of one customer (signups, upgrades, cancellations).
- `baremetrics_list_subscriptions`: List subscriptions. List subscriptions of one source, optionally for one customer.
- `baremetrics_get_subscription`: Get subscription. Get one subscription by id.
- `baremetrics_list_plans`: List plans. List or search the plans of one source.
- `baremetrics_get_plan`: Get plan. Get one plan by id.
- `baremetrics_list_charges`: List charges. List charges of one source, optionally filtered by date range, subscription or customer.
- `baremetrics_get_charge`: Get charge. Get one charge by id.
- `baremetrics_list_events`: List events. List subscription events of one source (new, upgrade, downgrade, cancel and more), optionally by date range.
- `baremetrics_list_annotations`: List annotations. List the chart annotations (notes on metric dates).
- `baremetrics_list_users`: List users. List the users of the Baremetrics account (use an id from here as user\_id for an annotation).

### Changes data (1)

- `baremetrics_create_annotation`: Create annotation. Add a note to a metric on one date, shown on the Baremetrics charts (for example 'Price change'). Adds one record; it does not change metrics or customers.

### Your UsefulAPI plan (4)

- `baremetrics_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `baremetrics_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Baremetrics tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `baremetrics_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Baremetrics (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `baremetrics_cancel_subscription`: Cancel the paid plan. Cancel every paid Baremetrics subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run baremetrics\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Baremetrics in Claude or ChatGPT?

Compare MRR and ARR with an earlier date. Find the customers behind a metric change. Break MRR down by plan. Review cancellations and cohort retention. Add a note for a price change. See [what you can do](https://usefulapi.io/baremetrics/#uses) for the details.

### Is this an official Baremetrics product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Baremetrics. The server calls the Baremetrics API with your own Baremetrics access, so it sees only the data that your account can see.

### How do I connect Baremetrics to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Baremetrics by UsefulAPI** and the URL `https://baremetrics.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Baremetrics API key**. Then turn on **Baremetrics by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http baremetrics https://baremetrics.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/baremetrics/#connect).

### How do I connect Baremetrics to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Baremetrics by UsefulAPI** and the URL `https://baremetrics.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Baremetrics API key**. Then install **Baremetrics by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Baremetrics MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Baremetrics API key**. See [Before you connect](https://usefulapi.io/baremetrics/#setup) for where to find it.

### Do I put my Baremetrics key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Baremetrics API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Baremetrics credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Baremetrics API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Baremetrics.

### Can the AI change my Baremetrics data?

Yes, if you approve it. 1 of the 20 Baremetrics tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`baremetrics_usage_status` is free). They do not change the limits of the Baremetrics API, which still apply. Each subscription covers this Baremetrics server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `baremetrics_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `baremetrics_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `baremetrics_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Baremetrics tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `baremetrics_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Baremetrics MCP server page](https://usefulapi.io/baremetrics/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
