# Dub MCP server

> Short links with click, lead and sale analytics, customers, tags and the partner programme. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dub).

- Server URL: https://dub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dub/

## Connect Dub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dub by UsefulAPI, URL https://dub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dub https://dub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dub by UsefulAPI' https://dub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dub --url https://dub.usefulapi.io/mcp`, then `codex mcp login dub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dub by UsefulAPI, URL https://dub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dub by UsefulAPI, URL https://dub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Dub → **Settings → API Keys**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which short links got the most clicks last week?
- How many sales came from my links this month?
- List my short links tagged 'newsletter'.
- Create a short link for https://example.com/spring-sale.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Dub server only.

## Tools (26)

### Read only (15)

- `dub_list_links`: List short links. List short links, filtered by domain, tag, folder or a text search.
- `dub_get_link`: Get one short link. Fetch a single link by its id, its external id, or its domain plus key.
- `dub_count_links`: Count short links. Count links matching a filter, optionally grouped by domain, tag or folder. Cheaper than listing when you only need totals.
- `dub_get_analytics`: Get analytics. Get aggregated click, lead and sale analytics, grouped by a dimension such as country, device, referer or top links. The main reporting read.
- `dub_list_events`: List raw events. List individual click, lead and sale events rather than aggregates — the row-level detail behind the analytics.
- `dub_list_customers`: List customers. List the customers Dub has attributed to links, by email, external id or link.
- `dub_get_customer`: Get one customer. Fetch a single customer with their attribution.
- `dub_list_tags`: List tags. List the tags available for organising links.
- `dub_list_folders`: List folders. List link folders and their access levels.
- `dub_list_domains`: List domains. List the short domains configured on the workspace.
- `dub_list_partners`: List partners. List the partners (affiliates) in the programme, by status, country or email.
- `dub_get_partner_analytics`: Get partner analytics. Get analytics for the partner programme — clicks, leads, sales and revenue per partner.
- `dub_list_partner_applications`: List partner applications. List pending applications to join the partner programme.
- `dub_list_commissions`: List commissions. List partner commissions, by partner, status, customer or time window.
- `dub_list_payouts`: List payouts. List partner payouts and their status.

### Changes data (7)

- `dub_create_link`: Create a short link. Create a short link. Omit `key` to let Dub generate one.
- `dub_update_link`: Update a short link. Change a link's destination, key, tags or archived state.
- `dub_delete_link`: Delete a short link. Delete a short link. The URL stops resolving immediately and its analytics go with it.
- `dub_create_tag`: Create a tag. Create a tag for organising links.
- `dub_create_folder`: Create a folder. Create a folder for grouping links.
- `dub_approve_partner_application`: Approve a partner application. Approve an application to join the partner programme. The partner gains links and starts earning commission.
- `dub_reject_partner_application`: Reject a partner application. Reject an application to join the partner programme.

### Your UsefulAPI plan (4)

- `dub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dub_cancel_subscription`: Cancel the paid plan. Cancel every paid Dub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dub in Claude or ChatGPT?

Find your top links by clicks. Break down clicks, leads and sales. Find links by tag, folder or domain. Create or change a short link. Review and answer affiliate applications. Check affiliate commissions and payouts. See [what you can do](https://usefulapi.io/dub/#uses) for the details.

### Is this an official Dub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dub. The server calls the Dub API with your own Dub access, so it sees only the data that your account can see.

### How do I connect Dub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dub by UsefulAPI** and the URL `https://dub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Dub API key**. Then turn on **Dub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dub https://dub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dub/#connect).

### How do I connect Dub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dub by UsefulAPI** and the URL `https://dub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Dub API key**. Then install **Dub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Dub API key**. See [Before you connect](https://usefulapi.io/dub/#setup) for where to find it.

### Do I put my Dub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Dub.

### Can the AI change my Dub data?

Yes, if you approve it. 7 of the 22 Dub tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dub_usage_status` is free). They do not change the limits of the Dub API, which still apply. Each subscription covers this Dub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dub MCP server page](https://usefulapi.io/dub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
