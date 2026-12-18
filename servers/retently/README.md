# Retently MCP server

> Read feedback, scores and campaigns; manage customers, suppressions and surveys in Retently. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Retently).

- Server URL: https://retently.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/retently/

## Connect Retently to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Retently by UsefulAPI, URL https://retently.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Retently%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fretently.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http retently https://retently.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install retently@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Retently by UsefulAPI' https://retently.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add retently --url https://retently.usefulapi.io/mcp`, then `codex mcp login retently`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Retently by UsefulAPI, URL https://retently.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Retently by UsefulAPI, URL https://retently.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://retently.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Retently API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in your Retently account settings (API keys). A key with **Read** permission serves the read tools. The write tools (customers, surveys, suppressions) need a key with **Write** permission. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What is our NPS score this month, and how many responses is it based on?
- Show me the latest feedback from customers in the US that scored below 6.
- Add jane@acme.com to the suppression list so she gets no more surveys.
- Which campaigns are active right now, and what is each one's template?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Retently server only.

## Tools (26)

### Read only (17)

- `retently_ping`: Account status. Show the authenticated Retently account: identity, current plan, survey credit balance for the period, and usage counters (contacts, feedback, outbox, queue, suppressions). Good first call to check the key works.
- `retently_list_customers`: List customers. List customers (contacts) with paging, sorting, date range and property filters. Use email to find one customer. Pass attributes such as country equal US.
- `retently_get_customer`: Get a customer. Get one customer by its Retently customer ID, with its properties and tags.
- `retently_list_companies`: List companies. List companies with industry, tags, NPS, CSAT or CES metrics and customer counts. Use sort=-companyName for descending names.
- `retently_get_company`: Get a company. Get one company by its Retently company ID or by its domain (for example acme.com).
- `retently_list_feedback`: List feedback. List customer survey responses (feedback) with filters by customer email or ID, campaign, date range and customer properties. Each item has the score and comment.
- `retently_get_feedback`: Get a feedback response. Get one survey response by its feedback ID, with its score, comment, topics and tags.
- `retently_list_outbox`: List sent surveys. List sent surveys (outbox) with delivery status and recipient. Filter by email, campaign, channel (email or in-app), sender type, and date range.
- `retently_get_score`: Get the latest score. Get the latest score, rating distribution and response count for one metric (nps, csat, ces, star, thumbs, xsat or pmf). Each customer's latest response in the period counts, except xsat.
- `retently_get_reports`: Get campaign reports. Get reports for all survey campaigns or one campaign: trend data, delivery stats and rating question stats. startDate and endDate are YYYY-MM-DD in the account timezone.
- `retently_list_trend_groups`: List trend groups. List trend groups with their metric type, default status and creation date. Use a group ID with retently\_get\_trends.
- `retently_get_trends`: Get trends of a group. Get the trends of one trend group: current vs baseline scores with deltas, trend lines and respondent distributions. date is a range keyword such as past-week.
- `retently_list_templates`: List survey templates. List survey templates with their names, channels and metrics.
- `retently_get_template`: Get a survey template. Get one survey template by ID, including all its survey questions.
- `retently_list_campaigns`: List campaigns. List survey campaigns with name, metric type, channel, template and status (active or deactivated).
- `retently_list_suppressed_emails`: List suppressed emails. List the email addresses on the suppression list. Suppressed emails never receive surveys.
- `retently_list_suppressed_domains`: List suppressed domains. List the domain patterns on the suppression list. Emails matching a pattern never receive surveys.

### Changes data (5)

- `retently_upsert_customers`: Create or update customers. Create or update up to 1,000 customers in one call, with names, company, tags and properties. Needs an API key with Write permission. Repeating the same call gives the same result.
- `retently_unsubscribe_customers`: Unsubscribe customers. Stop future surveys for up to 100 customers, by email address. Needs an API key with Write permission. Repeating the same call gives the same result.
- `retently_send_survey`: Send a transactional survey. Queue a survey through a campaign for up to 100 customers. This emails real people. Confirm the recipients first. Only send to customers who gave permission (no purchased or scraped lists). Needs a Write key.
- `retently_add_suppressed_email`: Suppress an email. Add one email address to the suppression list, so it never receives surveys. Needs a Write key. Repeating the call gives the same result.
- `retently_add_suppressed_domain`: Suppress a domain. Add a domain pattern to the suppression list, so emails matching it never receive surveys. Wildcards allowed, e.g. \*.example.com. Needs a Write key.

### Your UsefulAPI plan (4)

- `retently_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `retently_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Retently tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `retently_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Retently (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `retently_cancel_subscription`: Cancel the paid plan. Cancel every paid Retently subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run retently\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Retently in Claude or ChatGPT?

Check a score and its trend. Read the latest feedback from customers. Review campaigns and their templates. Add a customer and suppress an address. Send a survey to customers who gave permission. See [what you can do](https://usefulapi.io/retently/#uses) for the details.

### Is this an official Retently product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Retently. The server calls the Retently API with your own Retently access, so it sees only the data that your account can see.

### How do I connect Retently to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Retently by UsefulAPI** and the URL `https://retently.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Retently API key**. Then turn on **Retently by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http retently https://retently.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/retently/#connect).

### How do I connect Retently to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Retently by UsefulAPI** and the URL `https://retently.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Retently API key**. Then install **Retently by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Retently MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Retently API key**. See [Before you connect](https://usefulapi.io/retently/#setup) for where to find it.

### Do I put my Retently key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Retently API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Retently credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Retently API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Retently.

### Can the AI change my Retently data?

Yes, if you approve it. 5 of the 22 Retently tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`retently_usage_status` is free). They do not change the limits of the Retently API, which still apply. Each subscription covers this Retently server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `retently_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `retently_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `retently_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Retently tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `retently_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Retently MCP server page](https://usefulapi.io/retently/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
