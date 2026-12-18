# Uscreen MCP server

> Read customers, invoices and video views; update customers and revoke accesses in Uscreen. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Uscreen).

- Server URL: https://uscreen.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/uscreen/

## Connect Uscreen to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Uscreen by UsefulAPI, URL https://uscreen.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Uscreen%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fuscreen.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http uscreen https://uscreen.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install uscreen@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Uscreen by UsefulAPI' https://uscreen.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add uscreen --url https://uscreen.usefulapi.io/mcp`, then `codex mcp login uscreen`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Uscreen by UsefulAPI, URL https://uscreen.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Uscreen by UsefulAPI, URL https://uscreen.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://uscreen.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Uscreen private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Uscreen → **Settings → Publisher API**. The store must be on the UscreenPlus plan. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customers joined this month, and which plan are they on?
- Show the video views and total watch time for this customer.
- List the invoices for last quarter with their tax details.
- Add the tag vip to this customer and remove the tag trial.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Uscreen server only.

## Tools (24)

### Read only (18)

- `uscreen_list_customers`: List customers. List the store's customers (subscribers) with their tags, opt-in flags and subscribed email topics. Filter by creation or update date.
- `uscreen_get_customer`: Get a customer. Get one customer by id or email: name, email, tags, custom fields, opt-in flags and subscribed topics.
- `uscreen_list_customer_accesses`: List a customer's accesses. List the products a customer has access to (memberships, bundles, single items), with cancel and perform-action dates.
- `uscreen_get_customer_access`: Get a customer's access. Get one access of a customer by access id.
- `uscreen_get_customer_subscription`: Get a customer's subscription. Get a customer's active subscription (plan, status, renewal date).
- `uscreen_list_email_topics`: List email topics. List the store's active email topics in the order customers see them (news, promotions, content announcements and custom topics).
- `uscreen_list_groups`: List groups. List group subscriptions (team or group plans) with seat limits.
- `uscreen_list_group_members`: List group members. List the members of one group subscription.
- `uscreen_list_invoices`: List invoices. List invoices with tax details. The total is capped: Total-Count shows "10000+" beyond 10,000 records, and only next and prev links are returned.
- `uscreen_get_invoice`: Get an invoice. Get one invoice by id, with its tax details.
- `uscreen_list_offers`: List offers. List the store's subscription plans and offers (prices, rental terms, visibility).
- `uscreen_get_offer`: Get an offer. Get one subscription plan or offer by id.
- `uscreen_list_contents`: List content. List videos, collections and live events, filtered by type and date.
- `uscreen_get_content`: Get content. Get one video, collection or live event by id: title, description, type, price, publish state and tags.
- `uscreen_list_playlist_items`: List playlist items. List the playlist items (formerly chapters) and file resources of one content item.
- `uscreen_get_video_views`: Get video views. List individual video view records, filtered by customer, content and time. The range starts within the last 12 months.
- `uscreen_get_video_views_summary`: Get video views summary. Aggregated video views per customer and video. Total-Count shows "10000+" beyond 10,000 records, and only next and prev links are returned. The range starts within the last 12 months.
- `uscreen_get_total_watch_time`: Get total watch time. Total video watch time for one customer, one video or both, over a time range. The range starts within the last 12 months.

### Changes data (2)

- `uscreen_update_customer`: Update a customer. Change a customer's name, tags, custom fields, topic unsubscribes or marketing opt-in flags. Email, password and the payment link are not changed here. Give at least one field. Uscreen Publisher API: PUT /customers/{id}. Writes customer data.
- `uscreen_revoke_customer_access`: Revoke a customer's access. Revoke one access of a customer. The customer loses that product at once. Uscreen Publisher API: DELETE /customers/{customer\_id}/accesses/{id}. Cannot be undone here.

### Your UsefulAPI plan (4)

- `uscreen_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `uscreen_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Uscreen tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `uscreen_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Uscreen (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `uscreen_cancel_subscription`: Cancel the paid plan. Cancel every paid Uscreen subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run uscreen\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Uscreen in Claude or ChatGPT?

Look up a customer and the products they can access. Check a subscription and the invoices. Measure video views and watch time. Update a customer's tags or custom fields. Revoke one product access from a customer. See [what you can do](https://usefulapi.io/uscreen/#uses) for the details.

### Is this an official Uscreen product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Uscreen. The server calls the Uscreen API with your own Uscreen access, so it sees only the data that your account can see.

### How do I connect Uscreen to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Uscreen by UsefulAPI** and the URL `https://uscreen.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Uscreen private API key**. Then turn on **Uscreen by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http uscreen https://uscreen.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/uscreen/#connect).

### How do I connect Uscreen to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Uscreen by UsefulAPI** and the URL `https://uscreen.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Uscreen private API key**. Then install **Uscreen by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Uscreen MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Uscreen private API key**. See [Before you connect](https://usefulapi.io/uscreen/#setup) for where to find it.

### Do I put my Uscreen key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Uscreen private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Uscreen credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Uscreen API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Uscreen.

### Can the AI change my Uscreen data?

Yes, if you approve it. 2 of the 20 Uscreen tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`uscreen_usage_status` is free). They do not change the limits of the Uscreen API, which still apply. Each subscription covers this Uscreen server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `uscreen_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `uscreen_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `uscreen_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Uscreen tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `uscreen_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Uscreen MCP server page](https://usefulapi.io/uscreen/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
