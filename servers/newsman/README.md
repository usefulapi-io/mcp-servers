# NewsMAN MCP server

> Read NewsMAN lists, subscribers, segments, newsletter and automation stats; manage subscribers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NewsMAN).

- Server URL: https://newsman.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/newsman/

## Connect NewsMAN to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NewsMAN by UsefulAPI, URL https://newsman.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NewsMAN%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnewsman.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http newsman https://newsman.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install newsman@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NewsMAN by UsefulAPI' https://newsman.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add newsman --url https://newsman.usefulapi.io/mcp`, then `codex mcp login newsman`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NewsMAN by UsefulAPI, URL https://newsman.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NewsMAN by UsefulAPI, URL https://newsman.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://newsman.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NewsMAN Authorization token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in NewsMAN under **Account → API**, in the **Authorization token** field. It is your numeric user id and your API key joined by a dash (`<user_id>-<api_key>`). A limited-access key works too; tools it may not call will report that. Your token is used only to call the NewsMAN API on your behalf; it is never shown to anyone.

## Example requests

- How many active subscribers does each of my NewsMAN lists have?
- Show the open and click stats of my last three newsletters.
- Is jane@example.com subscribed, and what did she open recently?
- Subscribe sam@example.com to my main list and tag them as vip.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this NewsMAN server only.

## Tools (30)

### Read only (20)

- `newsman_list_lists`: List subscriber lists. All email lists (and SMS lists) this key can access, each with list\_id, list\_name and list\_type. Start here: most other tools need a list\_id.
- `newsman_get_list`: Get list properties. Properties of one list: sender name and email, owner contact details, site, link parameters, send rate. The list secret is never returned.
- `newsman_count_list_subscribers`: Count list subscribers. The number of active (subscribed) subscribers of a list.
- `newsman_list_subscribers`: List subscribers by status. Subscribers of a list with a given status (subscribed, unsubscribed, bounced, spam, inactivated), optionally only those who joined since a UTC date. Each item has subscriber\_id, email and the date of that status. Paged (page from 0, up to 1000 per page).
- `newsman_get_list_growth`: Get list growth. Daily evolution of a list: total and eligible subscribers, unsubscribes, spam reports and hard bounces per day. Give `days` (last N days) OR start\_date/stop\_date; the period is at most 90 days.
- `newsman_search_subscribers`: Search subscribers. Search the subscribers of a list by keywords (email or name) and status, optionally only those who joined since a UTC date. Paged (page from 0, up to 1000 per page).
- `newsman_get_subscriber`: Get subscriber by email. One subscriber of a list by email address: status and dates, name, IP, custom properties and segments.
- `newsman_get_subscriber_by_id`: Get subscriber by id. One subscriber by subscriber\_id: status and dates, name, IP, custom properties and segments.
- `newsman_get_subscriber_history`: Get subscriber history. The last 100 actions of a subscriber: subscribe, unsubscribe, send, view, click, bounce, spam, each with a date and metadata (newsletter, link).
- `newsman_list_segments`: List segments. The segments of a list with segment\_id, segment\_name, subscriber count and status (0 idle, 1 import running, 2 counting, 3 searching). NewsMAN allows 20 calls a minute for this method.
- `newsman_count_segment_subscribers`: Count segment subscribers. The number of active subscribers in a segment.
- `newsman_list_segment_subscribers`: List segment subscribers. The subscribers of a segment (subscriber\_id and email). Paged (page from 0, up to 1000 per page).
- `newsman_list_newsletters`: List newsletters. Newsletters (campaigns) of a list with newsletter\_id, subject, status, dates, segments and headline stats. Filter by status (-1 cancelled, 0 new, 1 confirmed, 2 sending, 3 paused, 4 resumed, 5 sent; or a comma list such as 1,5; default all), by creation date range, or the last N days. Paged.
- `newsman_get_newsletter`: Get newsletter. Properties of one newsletter: subject, sender, status, dates, segments, links to the online view. Long HTML is clipped.
- `newsman_get_newsletter_stats`: Get newsletter stats. Delivery and engagement stats of one newsletter: sent, views, clicks, unsubscribes, bounces, spam reports and rates.
- `newsman_get_newsletter_clicked_links`: Get newsletter clicked links. The links clicked in one newsletter with the number of clicks and the last click time.
- `newsman_list_automations`: List automations. Automation workflows of a list with workflow\_id, name, type, status (0 inactive, 1 active), version and stats. Filter by name, status and last-updated range.
- `newsman_get_automation`: Get automation. One automation workflow: name, type, status, version, recurrence, stats and preview links.
- `newsman_get_automation_stats`: Get automation stats. Daily stats of the automations of a list: sends, opens, clicks, purchases, bounces, unsubscribes. Optionally for given workflows and a period (last N days, or start\_date/stop\_date; at most 90 days).
- `newsman_get_import_status`: Get import status. Status of a background subscriber import by import\_id: new, running, finished or error, with times and the last error.

### Changes data (6)

- `newsman_subscribe_email`: Subscribe an email. WRITE: subscribe an email address to a list (or update it if it exists), with optional name and custom properties. A property key with the tag\_ prefix sets a tag. Only use for people who gave consent. The subscriber is active at once, with no confirmation email. Returns the subscriber\_id.
- `newsman_unsubscribe_email`: Unsubscribe an email. WRITE: unsubscribe an email address from a list, so it no longer receives campaigns from that list. Returns the subscriber\_id.
- `newsman_update_subscriber`: Update a subscriber. WRITE: change the email, first name or last name of a subscriber. Give only the fields to change; the others are left as they are.
- `newsman_add_subscriber_tags`: Add tags to a subscriber. WRITE: add tags to a subscriber (existing tags stay).
- `newsman_add_subscriber_to_segment`: Add a subscriber to a segment. WRITE: add a subscriber to a (static) segment.
- `newsman_remove_subscriber_from_segment`: Remove a subscriber from a segment. WRITE: remove a subscriber from a segment (the subscriber stays on the list).

### Your UsefulAPI plan (4)

- `newsman_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `newsman_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NewsMAN tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `newsman_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NewsMAN (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `newsman_cancel_subscription`: Cancel the paid plan. Cancel every paid NewsMAN subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run newsman\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NewsMAN in Claude or ChatGPT?

Compare newsletter results. Track list growth. Look up a subscriber. Subscribe and tag a person who gave consent. Handle an unsubscribe request. Check automation performance. See [what you can do](https://usefulapi.io/newsman/#uses) for the details.

### Is this an official NewsMAN product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NewsMAN. The server calls the NewsMAN API with your own NewsMAN access, so it sees only the data that your account can see.

### How do I connect NewsMAN to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NewsMAN by UsefulAPI** and the URL `https://newsman.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **NewsMAN Authorization token**. Then turn on **NewsMAN by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http newsman https://newsman.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/newsman/#connect).

### How do I connect NewsMAN to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NewsMAN by UsefulAPI** and the URL `https://newsman.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **NewsMAN Authorization token**. Then install **NewsMAN by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NewsMAN MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **NewsMAN Authorization token**. See [Before you connect](https://usefulapi.io/newsman/#setup) for where to find it.

### Do I put my NewsMAN key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NewsMAN Authorization token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NewsMAN credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NewsMAN API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NewsMAN.

### Can the AI change my NewsMAN data?

Yes, if you approve it. 6 of the 26 NewsMAN tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`newsman_usage_status` is free). They do not change the limits of the NewsMAN API, which still apply. Each subscription covers this NewsMAN server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `newsman_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `newsman_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `newsman_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NewsMAN tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `newsman_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NewsMAN MCP server page](https://usefulapi.io/newsman/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
