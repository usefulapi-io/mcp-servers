# rapidmail MCP server

> Read rapidmail lists, recipients, mailings and stats; add, update or unsubscribe one recipient. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by rapidmail).

- Server URL: https://rapidmail.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rapidmail/

## Connect rapidmail to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name rapidmail by UsefulAPI, URL https://rapidmail.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=rapidmail%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frapidmail.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rapidmail https://rapidmail.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rapidmail@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'rapidmail by UsefulAPI' https://rapidmail.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rapidmail --url https://rapidmail.usefulapi.io/mcp`, then `codex mcp login rapidmail`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name rapidmail by UsefulAPI, URL https://rapidmail.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name rapidmail by UsefulAPI, URL https://rapidmail.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rapidmail.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API user** and **API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in rapidmail under **Settings › API** (my.rapidmail.de) with **Create new API access**. These are separate API credentials, not your rapidmail login e-mail and password. They are used only to call the rapidmail API on your behalf and are never shown to anyone.

## Example requests

- How many people subscribed to and left my newsletter list in the last 30 days?
- What were the open and click rates of my latest newsletter?
- Is jane.smith@example.com subscribed to my main list?
- Show whether john.doe@example.com is on my main newsletter list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this rapidmail server only.

## Tools (20)

### Read only (13)

- `rapidmail_list_recipientlists`: List recipient lists. List the recipient lists (newsletter audiences) of the rapidmail account with id, name, description, whether unsubscribed recipients are blacklisted, and which is the default. Use the ids for recipients and mailing filters.
- `rapidmail_get_recipientlist`: Get recipient list. One recipient list by id.
- `rapidmail_get_recipientlist_activity_stats`: Get recipient list activity stats. Subscription activity of one recipient list between two dates (for example new subscriptions and unsubscriptions). The range may be at most one year, must not start before the list was created and must not lie in the future.
- `rapidmail_list_recipients`: List recipients. List the recipients (subscribers) of ONE recipient list, optionally filtered by e-mail address, external id or status. recipientlist\_id is required. The long text fields (extrabig1-10) are only returned with include\_extrabig.
- `rapidmail_get_recipient`: Get recipient. One recipient by id: e-mail, name, status, custom fields and timestamps.
- `rapidmail_list_mailings`: List mailings. List newsletters (mailings) with status, subject, sender, send time, recipient count and recipient lists. Filter by status, recipient list, created / updated / sent date. Read only: mailings are never created, sent or scheduled by this server.
- `rapidmail_get_mailing`: Get mailing. One mailing by id: status, subject, sender, destinations (recipient lists), send time, size and attachments.
- `rapidmail_get_mailing_stats`: Get mailing statistics. Statistics of one sent mailing (opens, clicks, bounces, unsubscriptions and similar totals).
- `rapidmail_list_mailing_activity`: List mailing recipient activity. The recipients a mailing went to and what each did (delivered, opened, clicked, bounced). Detailed event information is only available if the respective plugin is enabled in the rapidmail account.
- `rapidmail_get_mailing_recipient_activity`: Get one recipient's activity in a mailing. Delivery and engagement details of one recipient of one mailing.
- `rapidmail_list_mailing_folders`: List mailing folders. The folders used to organise mailings, with id and name.
- `rapidmail_list_blacklist`: List blacklist entries. The account's blacklist: e-mail addresses, domains and patterns that never receive mailings, with their type, source and dates.
- `rapidmail_list_transactional_emails`: List transactional e-mails. Transactional (SMTP) e-mails sent through the rapidmail account: sender, recipient, subject, status (queued, delivered, bounced...), delivery diagnostics and open/click counts. Metadata only, no message bodies. Filter by date, status, project or address.

### Changes data (3)

- `rapidmail_create_recipient`: Add recipient. WRITE: add ONE recipient (subscriber) to a recipient list. By default double opt-in is used: the recipient is created with status 'new' and rapidmail sends ONE confirmation e-mail to that address; they only receive newsletters after confirming. Set double\_opt\_in=false only if you hold the person's documented consent: the recipient is then stored as 'active' and no e-mail is sent (refused if the address was unsubscribed before). If a deleted recipient with the same address exists it is re-activated; an existing address returns a conflict error. Never use for bulk imports.
- `rapidmail_update_recipient`: Update recipient. WRITE: partially update ONE recipient (only the fields you pass change): e-mail, name, custom fields. The status and the recipient list cannot be changed here, and no e-mail is sent. An e-mail address that already exists in the list returns a conflict error.
- `rapidmail_unsubscribe_recipient`: Unsubscribe recipient. WRITE: remove ONE recipient from their list. rapidmail only soft-deletes the record (status 'deleted', as if the person had unsubscribed) and the statistics count it as an unsubscription. No goodbye e-mail is sent. Single recipient only.

### Your UsefulAPI plan (4)

- `rapidmail_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rapidmail_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the rapidmail tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rapidmail_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for rapidmail (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rapidmail_cancel_subscription`: Cancel the paid plan. Cancel every paid rapidmail subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rapidmail\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with rapidmail in Claude or ChatGPT?

Check how a newsletter performed. See who opened, clicked or bounced in a mailing. Check new subscriptions and unsubscriptions of a list. Find a subscriber in a list. Add, update or unsubscribe a recipient. Check blocked addresses and transactional email status. See [what you can do](https://usefulapi.io/rapidmail/#uses) for the details.

### Is this an official rapidmail product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by rapidmail. The server calls the rapidmail API with your own rapidmail access, so it sees only the data that your account can see.

### How do I connect rapidmail to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **rapidmail by UsefulAPI** and the URL `https://rapidmail.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API user** and **API password**. Then turn on **rapidmail by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rapidmail https://rapidmail.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rapidmail/#connect).

### How do I connect rapidmail to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **rapidmail by UsefulAPI** and the URL `https://rapidmail.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API user** and **API password**. Then install **rapidmail by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted rapidmail MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API user** and **API password**. See [Before you connect](https://usefulapi.io/rapidmail/#setup) for where to find them.

### Do I put my rapidmail key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API user** and **API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my rapidmail credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the rapidmail API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in rapidmail.

### Can the AI change my rapidmail data?

Yes, if you approve it. 3 of the 16 rapidmail tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rapidmail_usage_status` is free). They do not change the limits of the rapidmail API, which still apply. Each subscription covers this rapidmail server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rapidmail_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rapidmail_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rapidmail_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a rapidmail tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rapidmail_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [rapidmail MCP server page](https://usefulapi.io/rapidmail/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
