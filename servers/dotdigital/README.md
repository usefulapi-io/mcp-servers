# Dotdigital MCP server

> Read campaign summaries, metrics, contacts, unsubscribes and address books in Dotdigital. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dotdigital).

- Server URL: https://dotdigital.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dotdigital/

## Connect Dotdigital to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dotdigital by UsefulAPI, URL https://dotdigital.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dotdigital%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdotdigital.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dotdigital https://dotdigital.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dotdigital@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dotdigital by UsefulAPI' https://dotdigital.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dotdigital --url https://dotdigital.usefulapi.io/mcp`, then `codex mcp login dotdigital`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dotdigital by UsefulAPI, URL https://dotdigital.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dotdigital by UsefulAPI, URL https://dotdigital.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dotdigital.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account region**, **Dotdigital API user name** and **Dotdigital API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an API user in your Dotdigital account (Settings → API users). The region is the r1, r2 or r3 in your account's API address, for example https://r1-api.dotdigital.com. The credentials are sent to the Dotdigital API on your behalf and are never shown to anyone.

## Example requests

- How many API calls are left on our Dotdigital account this hour?
- Show the summary of our newsletter campaign sent last week.
- Which campaigns were sent in November, and what were their open and click counts?
- List the contacts who unsubscribed since 1 December.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dotdigital server only.

## Tools (21)

### Read only (17)

- `dotdigital_get_account_info`: Get account information. Get a status summary of the Dotdigital account: name, main e-mail, API calls used and remaining, and account settings. Good first call to check the connection.
- `dotdigital_list_address_books`: List address books. List the address books (contact lists) of the account, with their ids and visibility. Use the id in other tools.
- `dotdigital_get_address_book`: Get an address book. Get one address book by id, with its name, visibility and contact count.
- `dotdigital_list_segments`: List segments. List the contact segments (dynamic audiences) of the account.
- `dotdigital_list_data_fields`: List contact data fields. List the contact data fields (for example FIRSTNAME or LASTNAME) defined in the account.
- `dotdigital_get_contact`: Get a contact. Get one contact by an identifier type and its value, for example identifier email and value a@example.com. The identifier can be contactId, email, mobileNumber or a custom identifier.
- `dotdigital_list_contacts`: List contacts. List contacts with optional filters by address book, segment, or modified or created date, and optional data fields. Returns a page and a marker for the next page.
- `dotdigital_list_unsubscribed_contacts`: List unsubscribed contacts. List contacts that unsubscribed or were suppressed since a date. Useful for a compliance or list-hygiene check.
- `dotdigital_list_campaigns`: List campaigns. List email campaigns with optional filters by type, status, sent date or scheduled date range.
- `dotdigital_get_campaign`: Get a campaign. Get one campaign by id with its details (name, subject, from address, sent or scheduled dates, content references).
- `dotdigital_get_campaign_summary`: Get a campaign summary. Get the summary of one campaign: sends, delivered, opens, clicks, bounces, unsubscribes and their rates.
- `dotdigital_get_campaign_send_status`: Get campaign send status. Get the send status of one send request (for example Sending or Sent) and its progress. Pass the send ID (a GUID) returned when the campaign was sent.
- `dotdigital_list_campaign_opens`: List campaign opens. List the contacts who opened one campaign, one page at a time.
- `dotdigital_list_campaign_clicks`: List campaign clicks. List the clicks on one campaign, one page at a time.
- `dotdigital_list_campaign_hard_bounces`: List campaign hard bounces. List the contacts with hard bounces for one campaign, one page at a time. Set with\_full\_data to include the contact data fields.
- `dotdigital_get_campaign_activity_for_contact`: Get a contact's campaign activity. Get the activity (opens, clicks, bounces and similar) of one contact in one campaign.
- `dotdigital_get_campaign_metrics`: Get daily campaign metrics. Get sent-campaign metric rows between two UTC date-times (one row per campaign and day, with sends, opens and clicks). Page with select and skip for busy periods.

### Your UsefulAPI plan (4)

- `dotdigital_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dotdigital_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dotdigital tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dotdigital_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dotdigital (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dotdigital_cancel_subscription`: Cancel the paid plan. Cancel every paid Dotdigital subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dotdigital\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dotdigital in Claude or ChatGPT?

Review how a campaign performed. Review the opens and clicks of a campaign. Review bounces and unsubscribes for list hygiene. Look up a contact and the audience structure. Track daily campaign metrics over a period. See [what you can do](https://usefulapi.io/dotdigital/#uses) for the details.

### Is this an official Dotdigital product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dotdigital. The server calls the Dotdigital API with your own Dotdigital access, so it sees only the data that your account can see.

### How do I connect Dotdigital to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dotdigital by UsefulAPI** and the URL `https://dotdigital.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account region**, **Dotdigital API user name** and **Dotdigital API password**. Then turn on **Dotdigital by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dotdigital https://dotdigital.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dotdigital/#connect).

### How do I connect Dotdigital to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dotdigital by UsefulAPI** and the URL `https://dotdigital.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account region**, **Dotdigital API user name** and **Dotdigital API password**. Then install **Dotdigital by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dotdigital MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account region**, **Dotdigital API user name** and **Dotdigital API password**. See [Before you connect](https://usefulapi.io/dotdigital/#setup) for where to find them.

### Do I put my Dotdigital key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account region**, **Dotdigital API user name** and **Dotdigital API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dotdigital credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dotdigital API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Dotdigital.

### Can the AI change my Dotdigital data?

All 17 Dotdigital tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dotdigital_usage_status` is free). They do not change the limits of the Dotdigital API, which still apply. Each subscription covers this Dotdigital server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dotdigital_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dotdigital_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dotdigital_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dotdigital tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dotdigital_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dotdigital MCP server page](https://usefulapi.io/dotdigital/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
