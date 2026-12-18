# Mergado MCP server

> Read stores, products, rules, import logs and feed audits; mark products for re-run in Mergado. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mergado).

- Server URL: https://mergado.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mergado/

## Connect Mergado to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mergado by UsefulAPI, URL https://mergado.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mergado%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmergado.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mergado https://mergado.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mergado@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mergado by UsefulAPI' https://mergado.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mergado --url https://mergado.usefulapi.io/mcp`, then `codex mcp login mergado`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mergado by UsefulAPI, URL https://mergado.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mergado by UsefulAPI, URL https://mergado.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mergado.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mergado personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Mergado Editor: your profile → **API and Access** → Create token. Give it the **Read user data** permission and the permissions and online stores this server needs. Your token is used only to call the Mergado API on your behalf; it is never shown to anyone.

## Example requests

- Which validator fails most often in the latest feed audit of project 1234?
- List the products that cost more than 100 EUR including VAT in project 1234.
- When did the last import of our main project run, and how many items did it process?
- Mark product 987 for a rule re-run after I changed its price rule.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mergado server only.

## Tools (21)

### Read only (16)

- `mergado_get_user`: Get my Mergado user. Return the user who owns the token (name, company, country, timezone, registration date).
- `mergado_list_eshops`: List online stores. List the online stores (e-shops) the token can access, with their ids. Use the id in the other tools.
- `mergado_get_eshop`: Get online store. Return one online store (e-shop): name, URL, platform and settings.
- `mergado_get_eshop_stats`: Get online store statistics. Return the latest summarized statistics of one online store (date of collection and counters).
- `mergado_list_projects`: List projects. List the projects (feed setups) of one online store. A project holds products, rules and feed audits.
- `mergado_get_project`: Get project. Return one project: name, status, feed formats and last update.
- `mergado_list_products`: List products. List the products of one project. Filter with MQL (mql, e.g. PRICE\_VAT \< 100), is\_hidden, or filter. values\_to\_extract returns element or variable values per product.
- `mergado_get_product`: Get product. Return one product of a project with its elements and values.
- `mergado_get_product_stats`: Get product statistics. Return the daily statistics of one product for a date or a date range (the stats are collected daily). For a long reply, pass a shorter start\_date and end\_date range.
- `mergado_list_rules`: List rules. List the rule instances of one project (the transformations applied to products).
- `mergado_get_rule`: Get rule. Return one rule instance: its type, settings and the queries it uses.
- `mergado_list_import_logs`: List import logs. List the import logs of a project: when each import ran, its duration, finished\_at and the item counts it created, processed and removed.
- `mergado_list_feed_audits`: List feed audits. List the feed audits of one project: each audit checks the output feed against a marketplace's rules.
- `mergado_get_feed_audit`: Get feed audit. Return one feed audit: status, product count and the feed URL it checked.
- `mergado_list_feed_audit_issues`: List feed audit issues. List the issues of one feed audit: each row names the validator that failed, its level and its verdict. product\_id is set only for product issues.
- `mergado_feed_issues_report`: Feed issues report. Count the issues of one feed audit by validator, level and verdict: error verdicts first, most frequent first. Reads up to 2000 issues (20 pages of 100); complete is true only when the audit is finished and every issue was read. Each issue counts once. rows\_left\_out counts rows cut by the limit argument only. Mergado API: GET /feedaudits/{id}/ and GET /feedaudits/{id}/issues/ (paged). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (1)

- `mergado_mark_product_dirty`: Mark product for rule re-run. Set is\_dirty on one product so Mergado applies its rules again at the next rebuild. This is the only field the API can change, and it changes feed output only after the rebuild.

### Your UsefulAPI plan (4)

- `mergado_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mergado_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mergado tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mergado_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mergado (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mergado_cancel_subscription`: Cancel the paid plan. Cancel every paid Mergado subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mergado\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mergado in Claude or ChatGPT?

Find the validator that fails most often. List products that match a price limit. Check when the last import ran. Review daily statistics of one product. Re-run the rules on one product. See [what you can do](https://usefulapi.io/mergado/#uses) for the details.

### Is this an official Mergado product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mergado. The server calls the Mergado API with your own Mergado access, so it sees only the data that your account can see.

### How do I connect Mergado to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mergado by UsefulAPI** and the URL `https://mergado.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mergado personal access token**. Then turn on **Mergado by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mergado https://mergado.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mergado/#connect).

### How do I connect Mergado to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mergado by UsefulAPI** and the URL `https://mergado.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mergado personal access token**. Then install **Mergado by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mergado MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mergado personal access token**. See [Before you connect](https://usefulapi.io/mergado/#setup) for where to find it.

### Do I put my Mergado key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mergado personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mergado credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mergado API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mergado.

### Can the AI change my Mergado data?

Yes, if you approve it. 1 of the 17 Mergado tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mergado_usage_status` is free). They do not change the limits of the Mergado API, which still apply. Each subscription covers this Mergado server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mergado_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mergado_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mergado_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mergado tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mergado_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mergado MCP server page](https://usefulapi.io/mergado/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
