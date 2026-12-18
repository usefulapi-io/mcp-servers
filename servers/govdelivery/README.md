# GovDelivery MCP server

> Read topics, subscribers and bulletins; set subscriber topics and send bulletins in GovDelivery. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GovDelivery).

- Server URL: https://govdelivery.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/govdelivery/

## Connect GovDelivery to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GovDelivery by UsefulAPI, URL https://govdelivery.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GovDelivery%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgovdelivery.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http govdelivery https://govdelivery.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install govdelivery@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GovDelivery by UsefulAPI' https://govdelivery.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add govdelivery --url https://govdelivery.usefulapi.io/mcp`, then `codex mcp login govdelivery`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GovDelivery by UsefulAPI, URL https://govdelivery.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GovDelivery by UsefulAPI, URL https://govdelivery.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://govdelivery.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account code**, **Web-services username (email)** and **Web-services password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Ask your GovDelivery project manager or Communications Cloud administrator for the account code (Account Settings), and create a dedicated web-services user (a generic email address) with only the topic and bulletin permissions you need. Sending a bulletin emails your subscribers, so this server asks for explicit confirmation on each send. Your credentials are used only to call the GovDelivery API on your behalf; they are never shown to anyone.

## Example requests

- Which topics do we have in GovDelivery, and how many subscribers does each have?
- Is jane.doe@example.org subscribed to the planning-updates topic?
- Draft a bulletin about the council meeting on Tuesday for the newsletter topic.
- Is bulletin 1234 still a draft, or was it sent?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GovDelivery server only.

## Tools (10)

### Read only (3)

- `govdelivery_list_topics`: List topics. List the topics of the GovDelivery account (their codes and names). Topic codes are needed for subscriptions and bulletins. Read-only.
- `govdelivery_get_subscriber`: Get subscriber. Read one subscriber by email address: their topic subscriptions and record fields, as GovDelivery returns them (XML). Read-only. GovDelivery REST: GET /api/account/{account}/subscribers/{base64 email}.xml.
- `govdelivery_get_bulletin`: Get bulletin. Read one bulletin by id: subject, state (draft or sent), topics and total subscribers, as GovDelivery returns them (XML). Read-only. Bulletin ids come from the bulletin you created or from GovDelivery.

### Changes data (3)

- `govdelivery_set_subscriber_topics`: Set subscriber topics. WRITE: adds ONE subscriber to topics, or REPLACES that subscriber's topic subscriptions with exactly the codes given (GovDelivery 'replace or create'), so topics not listed may be removed. Use only for a person who opted in to these topics; never for purchased or scraped lists. Set send\_notifications true only when the subscriber should receive a notice.
- `govdelivery_create_bulletin_draft`: Create bulletin draft. WRITE: creates a DRAFT bulletin for the given topics. Nothing is sent: the draft waits in GovDelivery until govdelivery\_send\_bulletin sends it. Subject: plain text, max 400 characters; GovDelivery advises against special characters such as ! or quotes because spam filters may flag them (advice only, not enforced). Body: HTML or plain text. Open and click tracking are off.
- `govdelivery_send_bulletin`: Send bulletin. WRITE: SENDS an existing DRAFT bulletin by email to every subscriber of its topics, now. This cannot be undone. Set confirm\_send to true only after the user has approved this exact bulletin in this conversation. A sent bulletin cannot be sent again.

### Your UsefulAPI plan (4)

- `govdelivery_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `govdelivery_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GovDelivery tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `govdelivery_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GovDelivery (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `govdelivery_cancel_subscription`: Cancel the paid plan. Cancel every paid GovDelivery subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run govdelivery\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GovDelivery in Claude or ChatGPT?

Check a subscriber's topic subscriptions. Add opted-in subscribers to topics. Draft and send a bulletin. Check whether a bulletin was sent. See [what you can do](https://usefulapi.io/govdelivery/#uses) for the details.

### Is this an official GovDelivery product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GovDelivery. The server calls the GovDelivery API with your own GovDelivery access, so it sees only the data that your account can see.

### How do I connect GovDelivery to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GovDelivery by UsefulAPI** and the URL `https://govdelivery.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account code**, **Web-services username (email)** and **Web-services password**. Then turn on **GovDelivery by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http govdelivery https://govdelivery.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/govdelivery/#connect).

### How do I connect GovDelivery to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GovDelivery by UsefulAPI** and the URL `https://govdelivery.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account code**, **Web-services username (email)** and **Web-services password**. Then install **GovDelivery by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GovDelivery MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account code**, **Web-services username (email)** and **Web-services password**. See [Before you connect](https://usefulapi.io/govdelivery/#setup) for where to find them.

### Do I put my GovDelivery key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account code**, **Web-services username (email)** and **Web-services password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GovDelivery credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GovDelivery API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GovDelivery.

### Can the AI change my GovDelivery data?

Yes, if you approve it. 3 of the 6 GovDelivery tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`govdelivery_usage_status` is free). They do not change the limits of the GovDelivery API, which still apply. Each subscription covers this GovDelivery server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `govdelivery_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `govdelivery_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `govdelivery_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GovDelivery tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `govdelivery_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GovDelivery MCP server page](https://usefulapi.io/govdelivery/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
