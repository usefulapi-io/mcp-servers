# MailPace MCP server

> Send transactional emails, check delivery, and manage sending domains in MailPace. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MailPace).

- Server URL: https://mailpace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailpace/

## Connect MailPace to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MailPace by UsefulAPI, URL https://mailpace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MailPace%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailpace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailpace https://mailpace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailpace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MailPace by UsefulAPI' https://mailpace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailpace --url https://mailpace.usefulapi.io/mcp`, then `codex mcp login mailpace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MailPace by UsefulAPI, URL https://mailpace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MailPace by UsefulAPI, URL https://mailpace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailpace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MailPace organization API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The organization token is in MailPace → **Organization → API Tokens**; it manages domains and checks email status. The domain token is on the domain's **API Tokens** page; it sends email from that domain. A wrong domain token is not checked when you connect; it shows as an error on the first send. Both are used only to call the API on your behalf and to derive a private account id.

## Example requests

- Send a password reset email to ana@example.com from our help address.
- Did the welcome email for the order we sent yesterday get delivered or bounced?
- List our sending domains and tell me which ones still fail DKIM verification.
- Create a sending domain for mail.example.com and show the DNS records it needs.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MailPace server only.

## Tools (11)

### Read only (3)

- `mailpace_get_email_status`: Get an email's delivery status. Get the delivery status of an email sent with mailpace\_send\_email: queued, delivered, deferred, bounced or spam, with the bounce or deferral reason. Needs the domain id that sent it and the email id. Uses the organization token when set, else the domain token, unless via says otherwise.
- `mailpace_list_domains`: List sending domains. List the sending domains of the organization, with DKIM and advanced verification flags. Good first call: its ids feed the other domain and status tools.
- `mailpace_get_domain`: Get a sending domain. Get one sending domain by id, with its DKIM settings and verification flags.

### Changes data (4)

- `mailpace_send_email`: Send a transactional email. Send one transactional email from the domain of the domain token. Use only for transactional email: MailPace terms forbid marketing sends. Confirm the recipients with the user first. The send is queued and returns an id; check delivery with mailpace\_get\_email\_status. Pass an idempotency\_key on every send: a timed-out call with a key can be retried safely, and one without a key may send twice. Uses the domain token.
- `mailpace_create_domain`: Create a sending domain. Create a sending domain for the organization. Give the lower-case domain name, for example example.com. The reply includes the DKIM selector and key to publish in DNS. Then run mailpace\_verify\_domain.
- `mailpace_update_domain`: Update a sending domain. Rename a sending domain or change its URL. Give at least one of name or url.
- `mailpace_verify_domain`: Verify a domain's DNS records. Check the DKIM and advanced verification DNS records of a sending domain. Returns the flags and the vendor's error for each record still missing. Safe to repeat.

### Your UsefulAPI plan (4)

- `mailpace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailpace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MailPace tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailpace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MailPace (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailpace_cancel_subscription`: Cancel the paid plan. Cancel every paid MailPace subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailpace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MailPace in Claude or ChatGPT?

Check whether a sent email was delivered. Find sending domains that fail verification. Set up a new sending domain. Send a transactional email and track it. See [what you can do](https://usefulapi.io/mailpace/#uses) for the details.

### Is this an official MailPace product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MailPace. The server calls the MailPace API with your own MailPace access, so it sees only the data that your account can see.

### How do I connect MailPace to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MailPace by UsefulAPI** and the URL `https://mailpace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MailPace organization API token**. Then turn on **MailPace by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailpace https://mailpace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailpace/#connect).

### How do I connect MailPace to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MailPace by UsefulAPI** and the URL `https://mailpace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MailPace organization API token**. Then install **MailPace by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MailPace MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MailPace organization API token**. See [Before you connect](https://usefulapi.io/mailpace/#setup) for where to find it.

### Do I put my MailPace key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MailPace organization API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MailPace credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MailPace API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MailPace.

### Can the AI change my MailPace data?

Yes, if you approve it. 4 of the 7 MailPace tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailpace_usage_status` is free). They do not change the limits of the MailPace API, which still apply. Each subscription covers this MailPace server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailpace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailpace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailpace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MailPace tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailpace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MailPace MCP server page](https://usefulapi.io/mailpace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
