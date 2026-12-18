# LastFolk MCP server

> Price, dispatch, track and cancel same-day courier deliveries in LastFolk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by LastFolk).

- Server URL: https://lastfolk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lastfolk/

## Connect LastFolk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name LastFolk by UsefulAPI, URL https://lastfolk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LastFolk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flastfolk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lastfolk https://lastfolk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lastfolk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'LastFolk by UsefulAPI' https://lastfolk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lastfolk --url https://lastfolk.usefulapi.io/mcp`, then `codex mcp login lastfolk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name LastFolk by UsefulAPI, URL https://lastfolk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name LastFolk by UsefulAPI, URL https://lastfolk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lastfolk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LastFolk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in your LastFolk dashboard. It is shown only once, so copy it when it appears. Sandbox keys start with **lf_test_**, production keys with **lf_live_**. Deliveries run on your own Uber Direct account, which you need before you can dispatch.

## Example requests

- Price a same-day delivery from our shop to a customer across town.
- Dispatch the delivery for order 10482 and tell me its tracking link.
- Which of today's deliveries are still waiting for the courier to pick up?
- Cancel the delivery for order 10477, it has not been collected yet.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this LastFolk server only.

## Tools (13)

### Read only (6)

- `lastfolk_whoami`: Check API key identity. Show which LastFolk tenant and environment (sandbox or production) this API key belongs to, plus the key prefix and last four characters. Use it to confirm the key works.
- `lastfolk_check_environment`: Check key and courier account environment. Check that the API key environment matches the connected courier provider account, before any delivery is created. Returns match: true when they agree. A mismatch is an error.
- `lastfolk_create_quote`: Price a delivery quote. Price a pickup-to-dropoff delivery and get a quote\_id. Reserves nothing and charges nothing. The quote is single-use and expires at expires\_at; pass quote\_id to lastfolk\_create\_delivery before then. Price amounts are decimal strings: never parse them as floats.
- `lastfolk_list_deliveries`: List deliveries. List your deliveries, newest first, with status, tracking URL and ETAs. Filter by status, your external\_order\_id, or a created date range. Page with next\_cursor. The dropoff PIN is not in lists: use lastfolk\_get\_delivery.
- `lastfolk_get_delivery`: Get delivery details. Read one delivery: status, tracking URL, ETAs, timestamps, and the dropoff verification\_pin the recipient gives the courier. The PIN is a secret: share it only with the recipient.
- `lastfolk_get_billing_profile`: Get billing profile. Read the account's fiscal identity: legal company name, tax ID and type, and billing address. Exactly seven fields, each text or null.

### Changes data (3)

- `lastfolk_create_delivery`: Dispatch a delivery (creates a courier job). DISPATCHES a real courier job against a quote\_id from lastfolk\_create\_quote, and starts the billing for it. The quote must be unused and not expired. Use a unique idempotency\_key per delivery (an order id works): a retry with the same key and body returns the original delivery and never dispatches a second courier. The same key with a different body is refused. dropoff.phone must be a real, reachable number.
- `lastfolk_cancel_delivery`: Cancel a delivery. Cancel a delivery that the courier has not collected yet (status pending or pickup). Cancelling a delivery that is already cancelled succeeds with changed: false. After pickup, the API refuses with delivery\_not\_cancellable. Cancelling moves no money in the same call.
- `lastfolk_update_billing_profile`: Update billing profile. Change the account's fiscal identity. Fields you omit or send empty keep their stored value. Send null to clear one field. The tax ID is checked against the resulting billing country, and the whole update is refused if it fails. Changes flow to billing records and invoices.

### Your UsefulAPI plan (4)

- `lastfolk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lastfolk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the LastFolk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lastfolk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for LastFolk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lastfolk_cancel_subscription`: Cancel the paid plan. Cancel every paid LastFolk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lastfolk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with LastFolk in Claude or ChatGPT?

Price a delivery before you dispatch it. Confirm the key works before you dispatch. Dispatch a delivery for an order. Track today's deliveries. Cancel a delivery before pickup. See [what you can do](https://usefulapi.io/lastfolk/#uses) for the details.

### Is this an official LastFolk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by LastFolk. The server calls the LastFolk API with your own LastFolk access, so it sees only the data that your account can see.

### How do I connect LastFolk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **LastFolk by UsefulAPI** and the URL `https://lastfolk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **LastFolk API key**. Then turn on **LastFolk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lastfolk https://lastfolk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lastfolk/#connect).

### How do I connect LastFolk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **LastFolk by UsefulAPI** and the URL `https://lastfolk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **LastFolk API key**. Then install **LastFolk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted LastFolk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **LastFolk API key**. See [Before you connect](https://usefulapi.io/lastfolk/#setup) for where to find it.

### Do I put my LastFolk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LastFolk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my LastFolk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the LastFolk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in LastFolk.

### Can the AI change my LastFolk data?

Yes, if you approve it. 3 of the 9 LastFolk tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lastfolk_usage_status` is free). They do not change the limits of the LastFolk API, which still apply. Each subscription covers this LastFolk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lastfolk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lastfolk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lastfolk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a LastFolk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lastfolk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [LastFolk MCP server page](https://usefulapi.io/lastfolk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
