# Gorgias MCP server

> Read tickets, messages, customers, macros and tags in Gorgias. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gorgias).

- Server URL: https://gorgias.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gorgias/

## Connect Gorgias to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gorgias by UsefulAPI, URL https://gorgias.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gorgias%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgorgias.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gorgias https://gorgias.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gorgias@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gorgias by UsefulAPI' https://gorgias.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gorgias --url https://gorgias.usefulapi.io/mcp`, then `codex mcp login gorgias`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gorgias by UsefulAPI, URL https://gorgias.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gorgias by UsefulAPI, URL https://gorgias.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gorgias.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gorgias account subdomain**, **Gorgias account email** and **Gorgias Private app API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Gorgias → **Settings → REST API** (Private app). The subdomain is the part before `.gorgias.com`. The key and email are used only to call the API on your behalf.

## Example requests

- Show the open tickets from the last 24 hours, oldest first.
- Find the customer with the email jane@example.com and list her recent tickets.
- Which macros do we have about refunds?
- How many tickets carry the tag 'shipping-delay'?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Gorgias server only.

## Tools (18)

### Read only (10)

- `gorgias_get_account`: Get account. Get the Gorgias account this key belongs to (name, domain, timezone, and settings).
- `gorgias_list_tickets`: List tickets. List support tickets, newest first by default. Filter by customer, saved view, ticket ids or external id. Returns a cursor page: pass meta.next\_cursor back as cursor.
- `gorgias_get_ticket`: Get a ticket. Get one ticket by id, with its status, tags, assignee, channel and customer.
- `gorgias_list_messages`: List messages. List messages (customer and agent replies, internal notes) with optional ticket filter, oldest first or newest first. Cursor paged.
- `gorgias_list_customers`: List customers. List customers, ordered by creation or update time. Filter by name, email or external id. Cursor paged.
- `gorgias_get_customer`: Get a customer. Get one customer by id, with channels, tags and custom fields when requested.
- `gorgias_search`: Search. Search Gorgias resources by text: agents, customers, customer profiles, channels (email or phone), integrations, teams or tags. A read-only search that uses POST.
- `gorgias_list_users`: List users. List agents and other users of the account, by name. Filter by search text, email or role. Cursor paged.
- `gorgias_list_macros`: List macros. List saved reply macros (canned responses), by usage. Filter by search text, tags or languages. Cursor paged.
- `gorgias_list_tags`: List tags. List ticket tags with their usage count. Filter by name text. Cursor paged.

### Changes data (4)

- `gorgias_add_ticket_tags`: Add tags to a ticket. WRITE: add tags to one ticket, by tag name or tag id. Adds only; it never removes a tag. Preview first: without confirm: true nothing is sent. Ask the user before confirm: true.
- `gorgias_update_ticket`: Update a ticket. WRITE: change one ticket's assignee user or team, status (open or closed) or priority. Only the fields you pass are sent. Preview first: without confirm: true nothing is sent. Ask the user before confirm: true.
- `gorgias_add_internal_note`: Add an internal note. WRITE: add an internal note to a ticket. Customers never see it. It is written as the account login user. Preview first: without confirm: true nothing is sent. Ask the user before confirm: true. Gorgias API: POST /api/tickets/{ticket\_id}/messages (channel internal-note).
- `gorgias_send_reply`: Send a reply to a customer. WRITE: send an email reply to the customer of an email ticket. Gorgias sends it to the customer. It is sent from the address the customer wrote to, as the account login user. Refused if the same text was already sent in the last 10 minutes. Preview first: without confirm: true nothing is sent. Ask the user before confirm: true. Gorgias API: POST /api/tickets/{ticket\_id}/messages (channel email).

### Your UsefulAPI plan (4)

- `gorgias_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gorgias_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gorgias tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gorgias_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gorgias (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gorgias_cancel_subscription`: Cancel the paid plan. Cancel every paid Gorgias subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gorgias\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gorgias in Claude or ChatGPT?

Review tickets and their tags. Read a customer's history. Find a saved reply. Count tickets by tag. Find an agent or search the account. See [what you can do](https://usefulapi.io/gorgias/#uses) for the details.

### Is this an official Gorgias product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gorgias. The server calls the Gorgias API with your own Gorgias access, so it sees only the data that your account can see.

### How do I connect Gorgias to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gorgias by UsefulAPI** and the URL `https://gorgias.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gorgias account subdomain**, **Gorgias account email** and **Gorgias Private app API key**. Then turn on **Gorgias by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gorgias https://gorgias.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gorgias/#connect).

### How do I connect Gorgias to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gorgias by UsefulAPI** and the URL `https://gorgias.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gorgias account subdomain**, **Gorgias account email** and **Gorgias Private app API key**. Then install **Gorgias by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gorgias MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gorgias account subdomain**, **Gorgias account email** and **Gorgias Private app API key**. See [Before you connect](https://usefulapi.io/gorgias/#setup) for where to find them.

### Do I put my Gorgias key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gorgias account subdomain**, **Gorgias account email** and **Gorgias Private app API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gorgias credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gorgias API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gorgias.

### Can the AI change my Gorgias data?

Yes, if you approve it. 4 of the 14 Gorgias tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gorgias_usage_status` is free). They do not change the limits of the Gorgias API, which still apply. Each subscription covers this Gorgias server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gorgias_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gorgias_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gorgias_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gorgias tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gorgias_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gorgias MCP server page](https://usefulapi.io/gorgias/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
