# SendPulse MCP server

> Read lists, campaigns and blacklist; create mailing lists and blacklist entries in SendPulse. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SendPulse).

- Server URL: https://sendpulse.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sendpulse/

## Connect SendPulse to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SendPulse by UsefulAPI, URL https://sendpulse.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SendPulse%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsendpulse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sendpulse https://sendpulse.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sendpulse@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SendPulse by UsefulAPI' https://sendpulse.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sendpulse --url https://sendpulse.usefulapi.io/mcp`, then `codex mcp login sendpulse`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SendPulse by UsefulAPI, URL https://sendpulse.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SendPulse by UsefulAPI, URL https://sendpulse.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sendpulse.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SendPulse API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SendPulse → **Settings → API → API keys** → Generate. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What is my SendPulse balance, and which currency is it in?
- List my mailing lists with their active contact counts.
- How did my last five campaigns perform? Show opens and clicks.
- Add this address to my SendPulse blacklist: unsubscribed@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SendPulse server only.

## Tools (27)

### Read only (21)

- `sendpulse_get_account`: Get account. Get the account id and name of this API key. Only these two fields are returned.
- `sendpulse_get_balance`: Get balance. Get the account balance.
- `sendpulse_get_balance_by_currency`: Get balance by currency. Get the account balance in one currency, for example USD or EUR.
- `sendpulse_list_mailing_lists`: List mailing lists. List mailing lists (addressbooks) with contact counts and status. Good first call.
- `sendpulse_get_mailing_list`: Get mailing list. Get one mailing list by id, with its name, counts and status.
- `sendpulse_get_mailing_list_variables`: Get mailing list variables. List the custom variables (contact fields) defined on a mailing list.
- `sendpulse_count_mailing_list_contacts`: Count mailing list contacts. Count the contacts in a mailing list, all or only active ones.
- `sendpulse_list_mailing_list_contacts`: List mailing list contacts. List contacts (email, status, variables) in a mailing list. Contact data is personal: read only what the task needs.
- `sendpulse_list_mailing_list_campaigns`: List campaigns for a mailing list. List the campaigns created for one mailing list, with each campaign's status.
- `sendpulse_list_campaigns`: List campaigns. List email campaigns with status and send dates. Filter by status codes or include scheduled campaigns.
- `sendpulse_get_campaign`: Get campaign. Get one campaign by id: subject, status, recipients and send settings.
- `sendpulse_get_campaign_countries`: Get campaign opens by country. Get the number of emails opened per country for a campaign (country code to count).
- `sendpulse_get_campaign_referrals`: Get campaign link clicks. Get the click count of each link in a campaign email (link and count).
- `sendpulse_list_templates`: List templates. List email templates: your own (owner=me, shown as owner you) or SendPulse system templates (default).
- `sendpulse_get_template`: Get template. Get one template's details (name, language, dates) and its preview URL.
- `sendpulse_list_senders`: List senders. List sender addresses and whether each is activated.
- `sendpulse_get_email_info`: Get email info. Get the general record of one email address across all lists (status, lists, variables).
- `sendpulse_get_email_stats`: Get email campaign stats. Get the campaign statistics (sent, opened, clicked) for one email address.
- `sendpulse_get_email_details`: Get email details. Get the lists one email address belongs to, with each entry's list id, name, date added and source.
- `sendpulse_list_blacklist`: List blacklist. List the addresses on the Bulk Email blacklist of this account. No bulk campaign is sent to them.
- `sendpulse_list_tags`: List tags. List the tags defined on the account.

### Changes data (2)

- `sendpulse_create_mailing_list`: Create mailing list. Create an empty mailing list with a name. Adds no contacts and sends no email.
- `sendpulse_add_to_blacklist`: Add to blacklist. Add email addresses to the Bulk Email blacklist of this account: no bulk campaign is sent to them. SMTP unsubscribes are separate. There is no remove tool; remove addresses in SendPulse.

### Your UsefulAPI plan (4)

- `sendpulse_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendpulse_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SendPulse tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendpulse_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SendPulse (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendpulse_cancel_subscription`: Cancel the paid plan. Cancel every paid SendPulse subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendpulse\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SendPulse in Claude or ChatGPT?

Check the balance before planning a send. Review how the last campaigns performed. Compare the size of the mailing lists. Look up one address across all lists. Add addresses that must not get bulk mail. See [what you can do](https://usefulapi.io/sendpulse/#uses) for the details.

### Is this an official SendPulse product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SendPulse. The server calls the SendPulse API with your own SendPulse access, so it sees only the data that your account can see.

### How do I connect SendPulse to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SendPulse by UsefulAPI** and the URL `https://sendpulse.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SendPulse API key**. Then turn on **SendPulse by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sendpulse https://sendpulse.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sendpulse/#connect).

### How do I connect SendPulse to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SendPulse by UsefulAPI** and the URL `https://sendpulse.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SendPulse API key**. Then install **SendPulse by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SendPulse MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SendPulse API key**. See [Before you connect](https://usefulapi.io/sendpulse/#setup) for where to find it.

### Do I put my SendPulse key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SendPulse API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SendPulse credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SendPulse API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SendPulse.

### Can the AI change my SendPulse data?

Yes, if you approve it. 2 of the 23 SendPulse tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendpulse_usage_status` is free). They do not change the limits of the SendPulse API, which still apply. Each subscription covers this SendPulse server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendpulse_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendpulse_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendpulse_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SendPulse tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendpulse_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SendPulse MCP server page](https://usefulapi.io/sendpulse/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
