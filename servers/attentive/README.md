# Attentive MCP server

> Check subscriber opt-ins, read and change segments, and unsubscribe contacts in Attentive. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Attentive).

- Server URL: https://attentive.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/attentive/

## Connect Attentive to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Attentive by UsefulAPI, URL https://attentive.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Attentive%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fattentive.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http attentive https://attentive.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install attentive@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Attentive by UsefulAPI' https://attentive.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add attentive --url https://attentive.usefulapi.io/mcp`, then `codex mcp login attentive`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Attentive by UsefulAPI, URL https://attentive.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Attentive by UsefulAPI, URL https://attentive.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://attentive.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Attentive custom app API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a custom app in Attentive (Integrations → custom apps), then copy its **API key**. Attentive shows the key once; if you lost it, regenerate it from the app. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Is +13115552368 still opted in to text messages?
- List our segments that changed in the last 7 days.
- Create a segment called Loyalty Gold Members and describe it as gold loyalty customers.
- Unsubscribe jane@example.com from text marketing.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Attentive server only.

## Tools (16)

### Read only (8)

- `attentive_me`: Check API key. Return the company and app behind the current API key. Use it first to confirm the connection works.
- `attentive_get_subscriptions`: Get subscription eligibility. List the subscription types and channels (TEXT or EMAIL) a subscriber is opted in to, so you can check if they can receive a campaign. Look up by phone or email.
- `attentive_get_custom_attributes`: Get custom attributes. Return all custom attribute values stored for one subscriber. Look up by phone or email, not both.
- `attentive_list_segments`: List segments. List segments with optional filters: name (partial match), externalId, updatedSince (ISO 8601). Use cursor from the previous response for the next page.
- `attentive_get_segment`: Get a segment. Get one segment by its external id, including its name, description and status.
- `attentive_get_clear_segment_status`: Get clear-segment status. Return the status of the latest clear-segment request for a segment (processing state, timestamps, failure reason).
- `attentive_get_bulk_job_status`: Get bulk job status. Check a bulk ingestion job by its id. The state is IN\_PROGRESS, NEEDS\_REVIEW, COMPLETED or CANCELLED, with totals.
- `attentive_list_webhooks`: List webhooks. List the webhooks configured for this app: their target URLs and the event types they receive (for example sms.subscribed, sms.sent).

### Changes data (4)

- `attentive_unsubscribe`: Unsubscribe a subscriber. Unsubscribe one subscriber from the given subscription types and channels. If subscriptions is empty, the subscriber is unsubscribed from all. This changes consent: the subscriber stops receiving those messages.
- `attentive_create_segment`: Create a segment. Create a new, empty segment. Members are added later. A segment can drive campaigns and journeys, so check the name first.
- `attentive_update_segment`: Update a segment. Change the name or description of a segment, found by external id. Give at least one of name or description.
- `attentive_archive_segment`: Archive a segment. Archive (soft delete) a segment by external id. It leaves list results and can be restored in the Attentive platform. Campaigns or journeys that use it may change.

### Your UsefulAPI plan (4)

- `attentive_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `attentive_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Attentive tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `attentive_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Attentive (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `attentive_cancel_subscription`: Cancel the paid plan. Cancel every paid Attentive subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run attentive\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Attentive in Claude or ChatGPT?

Check whether a subscriber can receive a campaign. Review segments and their clear status. Track a bulk subscriber import. Create or rename a segment. Unsubscribe a subscriber from text marketing. Archive a segment that is no longer used. See [what you can do](https://usefulapi.io/attentive/#uses) for the details.

### Is this an official Attentive product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Attentive. The server calls the Attentive API with your own Attentive access, so it sees only the data that your account can see.

### How do I connect Attentive to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Attentive by UsefulAPI** and the URL `https://attentive.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Attentive custom app API key**. Then turn on **Attentive by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http attentive https://attentive.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/attentive/#connect).

### How do I connect Attentive to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Attentive by UsefulAPI** and the URL `https://attentive.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Attentive custom app API key**. Then install **Attentive by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Attentive MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Attentive custom app API key**. See [Before you connect](https://usefulapi.io/attentive/#setup) for where to find it.

### Do I put my Attentive key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Attentive custom app API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Attentive credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Attentive API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Attentive.

### Can the AI change my Attentive data?

Yes, if you approve it. 4 of the 12 Attentive tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`attentive_usage_status` is free). They do not change the limits of the Attentive API, which still apply. Each subscription covers this Attentive server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `attentive_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `attentive_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `attentive_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Attentive tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `attentive_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Attentive MCP server page](https://usefulapi.io/attentive/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
