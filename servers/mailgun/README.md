# Mailgun MCP server

> Read domains, DNS, events, bounces and lists; send email and add list members in Mailgun. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mailgun).

- Server URL: https://mailgun.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailgun/

## Connect Mailgun to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mailgun by UsefulAPI, URL https://mailgun.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mailgun%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailgun.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailgun https://mailgun.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailgun@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mailgun by UsefulAPI' https://mailgun.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailgun --url https://mailgun.usefulapi.io/mcp`, then `codex mcp login mailgun`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mailgun by UsefulAPI, URL https://mailgun.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mailgun by UsefulAPI, URL https://mailgun.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailgun.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account region** and **Mailgun primary account API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in Mailgun → **Account Settings → API keys** (primary account key, not a sending key: sending keys cannot list domains). The region is US or EU, set when the account was created. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our sending domains are verified, and which DNS records are still missing?
- How many emails were delivered and how many failed on our domain in the last 7 days?
- Trace the delivery events for one recipient address and tell me why it bounced.
- Add this new subscriber to our newsletter mailing list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mailgun server only.

## Tools (20)

### Read only (13)

- `mailgun_list_domains`: List domains. List sending domains on the account with state, type, and creation time. Good first call to find a domain name for other tools.
- `mailgun_get_domain`: Get a domain. Get one sending domain with its state, DNS records to publish (SPF, DKIM, MX, CNAME), and verification status.
- `mailgun_get_domain_tracking`: Get domain tracking settings. Get the click, open, and unsubscribe tracking settings of one domain.
- `mailgun_get_domain_stats`: Get domain stats. Get total counts of one event (for example accepted, delivered, failed, opened, clicked, complained, unsubscribed) for a domain over a time window.
- `mailgun_list_events`: List message events. List message events for a domain (delivered, failed, opened, clicked, and so on) with recipient, status, and timestamps. Use it to trace one recipient's delivery.
- `mailgun_list_bounces`: List bounced addresses. List addresses that bounced on a domain, with the bounce code and reason. Mailgun suppresses these addresses for future sends.
- `mailgun_list_unsubscribes`: List unsubscribed addresses. List addresses that unsubscribed from mail sent through a domain. Mailgun suppresses these for future sends.
- `mailgun_list_complaints`: List spam complaints. List addresses that marked mail from a domain as spam. Mailgun suppresses these for future sends.
- `mailgun_list_mailing_lists`: List mailing lists. List mailing lists on the account with their addresses, names, and member counts.
- `mailgun_list_mailing_list_members`: List mailing list members. List members of one mailing list, with subscription state and member variables.
- `mailgun_list_templates`: List templates. List message templates on a domain with their names, descriptions, and active versions.
- `mailgun_list_routes`: List routes. List inbound routes on the account: which incoming messages match, and where they are forwarded or stored.
- `mailgun_list_tags`: List tags. List message tags used on a domain with their counts. Tags group sends for reporting.

### Changes data (3)

- `mailgun_send_message`: Send an email. SENDS a real email from a domain now. Give text, html, or a stored template. Set testmode to true to have Mailgun accept the message without delivering it.
- `mailgun_add_mailing_list_member`: Add a mailing list member. ADDS an address to a mailing list, so later sends to the list reach it. With upsert yes, an existing member is updated.
- `mailgun_verify_domain`: Re-check domain DNS. Asks Mailgun to re-check the DNS records of a domain now and returns the result. Running it again gives the same answer if nothing changed.

### Your UsefulAPI plan (4)

- `mailgun_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailgun_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mailgun tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailgun_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mailgun (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailgun_cancel_subscription`: Cancel the paid plan. Cancel every paid Mailgun subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailgun\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mailgun in Claude or ChatGPT?

Check domain verification and DNS records. Trace why one address got no mail. Measure delivery over a time window. Review mailing lists and their members. Send one email or add a list member. Re-check a domain's DNS records. See [what you can do](https://usefulapi.io/mailgun/#uses) for the details.

### Is this an official Mailgun product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mailgun. The server calls the Mailgun API with your own Mailgun access, so it sees only the data that your account can see.

### How do I connect Mailgun to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mailgun by UsefulAPI** and the URL `https://mailgun.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account region** and **Mailgun primary account API key**. Then turn on **Mailgun by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailgun https://mailgun.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailgun/#connect).

### How do I connect Mailgun to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mailgun by UsefulAPI** and the URL `https://mailgun.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account region** and **Mailgun primary account API key**. Then install **Mailgun by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mailgun MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account region** and **Mailgun primary account API key**. See [Before you connect](https://usefulapi.io/mailgun/#setup) for where to find them.

### Do I put my Mailgun key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account region** and **Mailgun primary account API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mailgun credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mailgun API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mailgun.

### Can the AI change my Mailgun data?

Yes, if you approve it. 3 of the 16 Mailgun tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailgun_usage_status` is free). They do not change the limits of the Mailgun API, which still apply. Each subscription covers this Mailgun server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailgun_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailgun_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailgun_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mailgun tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailgun_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mailgun MCP server page](https://usefulapi.io/mailgun/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
