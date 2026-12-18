# Salsa Engage MCP server

> Search supporters, donations, emails and segments; create or update supporters in Salsa Engage. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Salsa Engage).

- Server URL: https://salsa-engage.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/salsa-engage/

## Connect Salsa Engage to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Salsa Engage by UsefulAPI, URL https://salsa-engage.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Salsa%20Engage%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsalsa-engage.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http salsa-engage https://salsa-engage.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install salsa-engage@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Salsa Engage by UsefulAPI' https://salsa-engage.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add salsa-engage --url https://salsa-engage.usefulapi.io/mcp`, then `codex mcp login salsa-engage`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Salsa Engage by UsefulAPI, URL https://salsa-engage.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Salsa Engage by UsefulAPI, URL https://salsa-engage.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://salsa-engage.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Salsa Engage organization API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Salsa Engage → **Organization Settings → API → Integration**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which supporters changed their details in the last 7 days?
- Show me the donations made this month and which template they used.
- Show the results of our last email blast.
- Add these three new supporters to Salsa Engage with their contact details.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Salsa Engage server only.

## Tools (15)

### Read only (10)

- `salsa_get_call_metrics`: Get API call metrics. Show the calls left in the current one-minute window for this token, the batch limit, and the call counters. Good first call to check the token works.
- `salsa_search_supporters`: Search supporters. Find supporters by Salsa Engage supporter ID, by text (first name, last name, email or cell phone), or by the time their census data changed. Returns each supporter with address, contacts and per-record errors and warnings.
- `salsa_get_supporter_groups`: Get supporter groups. List the groups that each of the given supporters belongs to.
- `salsa_search_transactions`: Search transactions. Find donation transactions by transaction ID or supporter ID, or by a transaction date range. Pass identifiers with identifierType, or transactionFrom (with transactionTo).
- `salsa_search_activities`: Search activities. Find supporter activity (signups, donations, petitions, letters, event registrations and similar) by activity ID, by form, by supporter, or by modified time. Pass modifiedFrom or activityIds.
- `salsa_search_email_blasts`: Search email blasts. Find sent email blasts by blast ID, content ID, or publish date. Use the returned cursor to read more.
- `salsa_get_email_blast_results`: Get email blast results. Read the per-supporter results of one email blast (who received, opened or clicked it, as Engage reports them).
- `salsa_search_segments`: Search segments. Get the definition of segments (supporter groups used for email targeting and export) by segment ID.
- `salsa_search_segment_members`: Search segment members. List the supporters in one segment, optionally only some supporter IDs or those who joined since a time.
- `salsa_list_custom_fields`: List custom fields. List the supporter and activity custom fields in this Engage organization, with their names and types. Use it before you write custom data.

### Changes data (1)

- `salsa_upsert_supporters`: Create or update supporters. Create or update up to 20 supporters in one call. Give supporterId to update a known supporter. For a supporter without it, Engage decides the match, so check each result, errors and warnings in the reply.

### Your UsefulAPI plan (4)

- `salsa_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `salsa_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Salsa Engage tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `salsa_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Salsa Engage (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `salsa_cancel_subscription`: Cancel the paid plan. Cancel every paid Salsa Engage subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run salsa\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Salsa Engage in Claude or ChatGPT?

Find supporters whose details changed. Review donations and the activity behind them. Check how an email blast performed. Read a segment and who belongs to it. Add new supporters with their contact details. See [what you can do](https://usefulapi.io/salsa-engage/#uses) for the details.

### Is this an official Salsa Engage product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Salsa Engage. The server calls the Salsa Engage API with your own Salsa Engage access, so it sees only the data that your account can see.

### How do I connect Salsa Engage to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Salsa Engage by UsefulAPI** and the URL `https://salsa-engage.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Salsa Engage organization API token**. Then turn on **Salsa Engage by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http salsa-engage https://salsa-engage.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/salsa-engage/#connect).

### How do I connect Salsa Engage to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Salsa Engage by UsefulAPI** and the URL `https://salsa-engage.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Salsa Engage organization API token**. Then install **Salsa Engage by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Salsa Engage MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Salsa Engage organization API token**. See [Before you connect](https://usefulapi.io/salsa-engage/#setup) for where to find it.

### Do I put my Salsa Engage key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Salsa Engage organization API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Salsa Engage credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Salsa Engage API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Salsa Engage.

### Can the AI change my Salsa Engage data?

Yes, if you approve it. 1 of the 11 Salsa Engage tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`salsa_usage_status` is free). They do not change the limits of the Salsa Engage API, which still apply. Each subscription covers this Salsa Engage server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `salsa_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `salsa_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `salsa_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Salsa Engage tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `salsa_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Salsa Engage MCP server page](https://usefulapi.io/salsa-engage/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
