# Courier MCP server

> Read messages, templates, brands and lists; send messages and manage list subscribers in Courier. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Courier).

- Server URL: https://courier.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/courier/

## Connect Courier to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Courier by UsefulAPI, URL https://courier.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Courier%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcourier.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http courier https://courier.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install courier@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Courier by UsefulAPI' https://courier.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add courier --url https://courier.usefulapi.io/mcp`, then `codex mcp login courier`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Courier by UsefulAPI, URL https://courier.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Courier by UsefulAPI, URL https://courier.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://courier.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Courier region** and **Courier API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Courier → **Platform → API Keys**. Choose the environment (Test or Production) and the region where the workspace lives. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which messages failed to deliver in the last day, and why?
- Show the delivery history for message 2c1f3e…, channel by channel.
- Send the order-shipped template to user\_1042 with the tracking link in its data.
- Subscribe user\_1042 to the newsletter list and show the list's subscriber count.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Courier server only.

## Tools (28)

### Read only (18)

- `courier_list_messages`: List messages. List recently sent messages, newest first, with status, recipient, channel and provider. Filter by status, event, list, recipient, tag or enqueued\_after. Paged by cursor.
- `courier_get_message`: Get a message. Get one message by id (the requestId returned by courier\_send\_message), with its delivery status and provider.
- `courier_get_message_history`: Get message history. Get the delivery history events for one message (status changes per channel).
- `courier_list_notification_templates`: List notification templates. List the workspace notification templates with their name, tags, brand, routing and draft or published state.
- `courier_get_notification_template`: Get a notification template. Get one notification template by id or alias. Returns the published version by default; version=draft returns the unpublished one.
- `courier_list_brands`: List brands. List the brands (logo, colors, layout) that templates can use.
- `courier_get_brand`: Get a brand. Get one brand by id, with its colors, logo and layout settings.
- `courier_list_lists`: List lists. List the static recipient lists in the workspace. Optionally filter by list id pattern.
- `courier_get_list`: Get a list. Get one list by id, with its name and metadata.
- `courier_list_list_subscribers`: List subscribers of a list. List the user subscriptions of one list, with their preferences. Paged by cursor.
- `courier_get_profile`: Get a user profile. Get one user profile: the contact details Courier delivers to (email, phone, push tokens) and custom data.
- `courier_get_user_preferences`: Get user preferences. Get one user's notification preferences per topic and per channel.
- `courier_list_providers`: List providers. List the channel providers configured in the workspace (email, SMS, push, chat).
- `courier_list_journeys`: List journeys. List the multi-step journeys (workflows) in the workspace.
- `courier_list_broadcasts`: List broadcasts. List one-off broadcasts (sends to a list or audience), with their state.
- `courier_list_automations`: List automations. List the automation templates that you can invoke with courier\_invoke\_automation.
- `courier_list_tenants`: List tenants. List tenants (organizations, teams or accounts that users belong to).
- `courier_list_audit_events`: List audit events. List workspace audit events (who changed what in the console or through the API). Paged by cursor.

### Changes data (6)

- `courier_send_message`: Send a message. Send a notification from a template to one recipient, a list or a tenant. Courier routes it to the channels in the template. Sends real messages. Pass an idempotency\_key to make retries safe. Returns a requestId.
- `courier_cancel_message`: Cancel a message. Cancel a message that is queued or scheduled and not yet delivered.
- `courier_subscribe_user_to_list`: Subscribe a user to a list. Subscribe one user to a list, with optional per-topic preferences. Idempotent: subscribing again updates the subscription.
- `courier_unsubscribe_user_from_list`: Unsubscribe a user from a list. Remove one user's subscription from a list, so the list no longer sends to that user.
- `courier_invoke_automation`: Invoke an automation. Run an automation template for one recipient, with data. The automation sends its messages.
- `courier_track_event`: Track an event. Send a track event for one user, tied to a message id, so journeys and automations can react to it. Records a real event in the workspace.

### Your UsefulAPI plan (4)

- `courier_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `courier_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Courier tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `courier_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Courier (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `courier_cancel_subscription`: Cancel the paid plan. Cancel every paid Courier subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run courier\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Courier in Claude or ChatGPT?

Find messages that failed to deliver. Review notification templates and brands. Check a user's contact details and preferences. Manage the subscribers of a list. Send a notification from a template. See [what you can do](https://usefulapi.io/courier/#uses) for the details.

### Is this an official Courier product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Courier. The server calls the Courier API with your own Courier access, so it sees only the data that your account can see.

### How do I connect Courier to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Courier by UsefulAPI** and the URL `https://courier.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Courier region** and **Courier API key**. Then turn on **Courier by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http courier https://courier.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/courier/#connect).

### How do I connect Courier to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Courier by UsefulAPI** and the URL `https://courier.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Courier region** and **Courier API key**. Then install **Courier by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Courier MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Courier region** and **Courier API key**. See [Before you connect](https://usefulapi.io/courier/#setup) for where to find them.

### Do I put my Courier key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Courier region** and **Courier API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Courier credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Courier API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Courier.

### Can the AI change my Courier data?

Yes, if you approve it. 6 of the 24 Courier tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`courier_usage_status` is free). They do not change the limits of the Courier API, which still apply. Each subscription covers this Courier server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `courier_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `courier_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `courier_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Courier tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `courier_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Courier MCP server page](https://usefulapi.io/courier/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
