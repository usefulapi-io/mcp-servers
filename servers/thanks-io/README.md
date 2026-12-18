# Thanks.io MCP server

> Read mailing lists and orders, estimate costs; send postcards and cancel orders in Thanks.io. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Thanks.io).

- Server URL: https://thanks-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/thanks-io/

## Connect Thanks.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Thanks.io by UsefulAPI, URL https://thanks-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Thanks.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fthanks-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http thanks-io https://thanks-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install thanks-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Thanks.io by UsefulAPI' https://thanks-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add thanks-io --url https://thanks-io.usefulapi.io/mcp`, then `codex mcp login thanks-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Thanks.io by UsefulAPI, URL https://thanks-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Thanks.io by UsefulAPI, URL https://thanks-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://thanks-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Thanks.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the Thanks.io dashboard under **Settings → API Access**, in the **API Keys** section. The key is shown only once. Orders placed through this server are charged to your Thanks.io account; turn on **Test Mode** in the same settings page to try it safely. The key is used only to call the API on your behalf.

## Example requests

- Which mailing lists do we have in Thanks.io, and how many recipients are in each?
- Estimate the cost of a 6x9 postcard to the recipients of my spring list.
- Track the status of my most recent Thanks.io order.
- Cancel the order I placed this morning, if it is still in review.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Thanks.io server only.

## Tools (22)

### Read only (15)

- `thanksio_list_sub_accounts`: List sub-accounts. List the sub-accounts of the account (separate senders or clients). Their ids work as sub\_account in the order tools.
- `thanksio_get_sub_account`: Get sub-account. Get one sub-account by id, with its return address settings.
- `thanksio_list_mailing_lists`: List mailing lists. List the mailing lists in the account. Their ids work as mailing\_list\_ids in the order tools.
- `thanksio_get_mailing_list`: Get mailing list. Get one mailing list by id: its description, sub-account and recipient count.
- `thanksio_list_mailing_list_recipients`: List mailing list recipients. List the recipients of one mailing list. Pass updated\_since to get only recent changes.
- `thanksio_get_recipient`: Get recipient. Get one recipient by id: name, address and custom fields.
- `thanksio_list_creatives`: List creatives. List saved creatives (an image template paired with a message template). Pass a creative id as creative\_id to send it.
- `thanksio_get_creative`: Get creative. Get one creative by id.
- `thanksio_list_message_templates`: List message templates. List message templates (the text and handwriting used on the back of a mailer).
- `thanksio_get_message_template`: Get message template. Get one message template by id.
- `thanksio_list_handwriting_styles`: List handwriting styles. List the handwriting styles you can pass as handwriting\_style\_id.
- `thanksio_list_orders`: List orders. List recent orders, newest first. Amounts are integer cents. Each order shows its estimated cost and final cost.
- `thanksio_track_order`: Track order. Get the printing and delivery status of one order.
- `thanksio_list_order_items`: List order items. List the mail pieces (items) inside one order, with their status.
- `thanksio_estimate_postcard`: Estimate postcard cost. Estimate the cost of a postcard order to the given recipients or mailing lists. Nothing is sent and nothing is charged. The estimate does not run address lookups, so an email-only recipient is priced as if its address were found.

### Changes data (3)

- `thanksio_create_recipient`: Create recipient. Add one recipient to a mailing list. Give a street address, or an email only if you accept that a send may charge an address lookup for it. Creates a record only; it sends no mail.
- `thanksio_send_postcard`: Send postcard (paid, physical mail). PAYS AND MAILS a physical postcard to the given recipients or mailing lists. Charged to the account credit or card. A mailed order cannot be recalled once printing starts. Email-only recipients are skipped unless email\_lookup is true, because each address found is charged. Pass preview: true to get a preview instead of an order.
- `thanksio_cancel_order`: Cancel order. Cancel an order that is still in review. The credits go back to the account. Orders that have started printing cannot be cancelled.

### Your UsefulAPI plan (4)

- `thanksio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `thanksio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Thanks.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `thanksio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Thanks.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `thanksio_cancel_subscription`: Cancel the paid plan. Cancel every paid Thanks.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run thanksio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Thanks.io in Claude or ChatGPT?

Estimate a postcard before you order it. Track the printing and delivery of an order. Look up one recipient in a mailing list. Add a recipient with a street address. Mail a postcard or cancel an order in review. See [what you can do](https://usefulapi.io/thanks-io/#uses) for the details.

### Is this an official Thanks.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Thanks.io. The server calls the Thanks.io API with your own Thanks.io access, so it sees only the data that your account can see.

### How do I connect Thanks.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Thanks.io by UsefulAPI** and the URL `https://thanks-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Thanks.io API key**. Then turn on **Thanks.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http thanks-io https://thanks-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/thanks-io/#connect).

### How do I connect Thanks.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Thanks.io by UsefulAPI** and the URL `https://thanks-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Thanks.io API key**. Then install **Thanks.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Thanks.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Thanks.io API key**. See [Before you connect](https://usefulapi.io/thanks-io/#setup) for where to find it.

### Do I put my Thanks.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Thanks.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Thanks.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Thanks.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Thanks.io.

### Can the AI change my Thanks.io data?

Yes, if you approve it. 3 of the 18 Thanks.io tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`thanksio_usage_status` is free). They do not change the limits of the Thanks.io API, which still apply. Each subscription covers this Thanks.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `thanksio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `thanksio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `thanksio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Thanks.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `thanksio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Thanks.io MCP server page](https://usefulapi.io/thanks-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
