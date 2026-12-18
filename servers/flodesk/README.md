# Flodesk MCP server

> Read subscribers and campaigns, and change subscriber segments and webhooks in Flodesk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Flodesk).

- Server URL: https://flodesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/flodesk/

## Connect Flodesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Flodesk by UsefulAPI, URL https://flodesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Flodesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fflodesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http flodesk https://flodesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install flodesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Flodesk by UsefulAPI' https://flodesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add flodesk --url https://flodesk.usefulapi.io/mcp`, then `codex mcp login flodesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Flodesk by UsefulAPI, URL https://flodesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Flodesk by UsefulAPI, URL https://flodesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://flodesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Flodesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find or create it in Flodesk → **My Account → Integrations → API keys** (needs a paid plan). Your key is used only to call the Flodesk API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many subscribers are in our 'Newsletter' segment?
- Add jane@example.com to the 'VIP' segment.
- Show me the campaigns I drafted this month.
- Which workflows are active right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Flodesk server only.

## Tools (27)

### Read only (11)

- `flodesk_list_subscribers`: List subscribers. List subscribers, optionally filtered by status or segment.
- `flodesk_get_subscriber`: Get subscriber. Get one subscriber by id or email, with segments and custom fields.
- `flodesk_list_segments`: List segments. List segments (audiences) in the account.
- `flodesk_get_segment`: Get segment. Get one segment by id.
- `flodesk_list_segment_colors`: List segment colors. List the colors allowed for a new segment (hex codes).
- `flodesk_list_custom_fields`: List custom fields. List custom fields, one page at a time.
- `flodesk_list_all_custom_fields`: List all custom fields. List every custom field in one response.
- `flodesk_list_campaigns`: List campaigns. List campaigns with optional search, status and sort filters.
- `flodesk_list_workflows`: List workflows. List automation workflows, optionally by status.
- `flodesk_list_webhooks`: List webhooks. List webhooks registered on the account.
- `flodesk_get_webhook`: Get webhook. Get one webhook by id.

### Changes data (12)

- `flodesk_create_segment`: Create segment. Create a segment with a name and an optional hex color.
- `flodesk_create_custom_field`: Create custom field. Create a custom field with a display label.
- `flodesk_upsert_subscriber`: Create or update subscriber. Create a subscriber, or update it when the email already exists. Can add segments and custom fields.
- `flodesk_upsert_subscribers_batch`: Batch create or update subscribers. Create or update up to 50 subscribers in one call; returns successes and failures. Limited to 20 calls per minute.
- `flodesk_add_subscriber_to_segments`: Add subscriber to segments. Add a subscriber to one or more segments.
- `flodesk_remove_subscriber_from_segments`: Remove subscriber from segments. Remove a subscriber from one or more segments.
- `flodesk_unsubscribe_subscriber`: Unsubscribe subscriber. Unsubscribe a subscriber from all lists so they stop receiving marketing email.
- `flodesk_add_subscriber_to_workflow`: Add subscriber to workflow. Add a subscriber to an automation workflow, which can start emails to them. Give id or email.
- `flodesk_remove_subscriber_from_workflow`: Remove subscriber from workflow. Remove a subscriber from an automation workflow.
- `flodesk_create_webhook`: Create webhook. Create a webhook that POSTs chosen events to a URL.
- `flodesk_update_webhook`: Update webhook. Update a webhook's name, URL or events.
- `flodesk_delete_webhook`: Delete webhook. Delete a webhook so it stops sending events.

### Your UsefulAPI plan (4)

- `flodesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `flodesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Flodesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `flodesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Flodesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `flodesk_cancel_subscription`: Cancel the paid plan. Cancel every paid Flodesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run flodesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Flodesk in Claude or ChatGPT?

Count subscribers in a segment. Look up one subscriber with its fields. Review campaigns and workflows. Add subscribers to segments. Remove subscribers from segments or workflows. See [what you can do](https://usefulapi.io/flodesk/#uses) for the details.

### Is this an official Flodesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Flodesk. The server calls the Flodesk API with your own Flodesk access, so it sees only the data that your account can see.

### How do I connect Flodesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Flodesk by UsefulAPI** and the URL `https://flodesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Flodesk API key**. Then turn on **Flodesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http flodesk https://flodesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/flodesk/#connect).

### How do I connect Flodesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Flodesk by UsefulAPI** and the URL `https://flodesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Flodesk API key**. Then install **Flodesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Flodesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Flodesk API key**. See [Before you connect](https://usefulapi.io/flodesk/#setup) for where to find it.

### Do I put my Flodesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Flodesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Flodesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Flodesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Flodesk.

### Can the AI change my Flodesk data?

Yes, if you approve it. 12 of the 23 Flodesk tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`flodesk_usage_status` is free). They do not change the limits of the Flodesk API, which still apply. Each subscription covers this Flodesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `flodesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `flodesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `flodesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Flodesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `flodesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Flodesk MCP server page](https://usefulapi.io/flodesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
