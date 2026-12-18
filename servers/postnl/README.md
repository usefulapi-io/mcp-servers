# PostNL MCP server

> Track shipments and read shipment status changes in PostNL. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PostNL).

- Server URL: https://postnl.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/postnl/

## Connect PostNL to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PostNL by UsefulAPI, URL https://postnl.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PostNL%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpostnl.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http postnl https://postnl.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install postnl@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PostNL by UsefulAPI' https://postnl.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add postnl --url https://postnl.usefulapi.io/mcp`, then `codex mcp login postnl`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PostNL by UsefulAPI, URL https://postnl.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PostNL by UsefulAPI, URL https://postnl.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://postnl.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PostNL API key** and **PostNL customer number**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or find your keys in **Mijn PostNL Zakelijk → My Account → API Management**. Enter the customer number associated with that key. For lookups by customer reference, provide the exact customer code in the tool call. The credentials are used only to call PostNL on your behalf.

## Example requests

- Track this PostNL shipment and show its latest events.
- Find the latest shipment status for my customer reference REF-12345.
- How many shipments changed status in the last hour?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PostNL server only.

## Tools (9)

### Read only (5)

- `postnl_get_shipment_status`: Get shipment status. Get current tracking status for a PostNL barcode. Optionally include the status history and select its language. Returns PostNL's status object and warnings.
- `postnl_get_status_by_reference`: Get shipment status by reference. Look up a shipment by your customer reference and customer account. Returns current or complete status and PostNL warnings.
- `postnl_get_updated_shipments`: Get updated shipments. Get shipment status changes for the connected customer number within a period of up to two hours from the past 48 hours. Returns up to 500 rows (100 by default); if complete is false, rows\_left\_out gives the omitted count, so narrow the period and retry.
- `postnl_get_shipment_signature`: Get shipment signature. Retrieve the proof-of-delivery signature for a shipment when PostNL has one. A returned signature is attached as an image.
- `postnl_status_changes_report`: Summarize shipment status changes. Summarize all updated shipments in a period of up to two hours, grouped by current status or phase. Rows are ordered by the largest shipment count first. This report uses one PostNL updated-shipments response; it does not fetch older updates or paginate. Input times are UTC, without a timezone suffix. rows\_left\_out counts groups beyond the selected limit; Free may show a five-row preview. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `postnl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `postnl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PostNL tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `postnl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PostNL (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `postnl_cancel_subscription`: Cancel the paid plan. Cancel every paid PostNL subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run postnl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PostNL in Claude or ChatGPT?

Track a shipment by barcode. Find a shipment by customer reference. Review recent shipment changes. Check proof of delivery. Summarize shipment changes by status. See [what you can do](https://usefulapi.io/postnl/#uses) for the details.

### Is this an official PostNL product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PostNL. The server calls the PostNL API with your own PostNL access, so it sees only the data that your account can see.

### How do I connect PostNL to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PostNL by UsefulAPI** and the URL `https://postnl.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PostNL API key** and **PostNL customer number**. Then turn on **PostNL by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http postnl https://postnl.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/postnl/#connect).

### How do I connect PostNL to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PostNL by UsefulAPI** and the URL `https://postnl.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PostNL API key** and **PostNL customer number**. Then install **PostNL by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PostNL MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PostNL API key** and **PostNL customer number**. See [Before you connect](https://usefulapi.io/postnl/#setup) for where to find them.

### Do I put my PostNL key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PostNL API key** and **PostNL customer number**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PostNL credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PostNL API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PostNL.

### Can the AI change my PostNL data?

All 5 PostNL tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`postnl_usage_status` is free). They do not change the limits of the PostNL API, which still apply. Each subscription covers this PostNL server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `postnl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `postnl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `postnl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PostNL tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `postnl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PostNL MCP server page](https://usefulapi.io/postnl/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
