# HDPhotoHub MCP server

> Manage HDPhotoHub sites, clients, orders and media for real estate photography. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HDPhotoHub).

- Server URL: https://hdphotohub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hdphotohub/

## Connect HDPhotoHub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HDPhotoHub by UsefulAPI, URL https://hdphotohub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HDPhotoHub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhdphotohub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hdphotohub https://hdphotohub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hdphotohub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HDPhotoHub by UsefulAPI' https://hdphotohub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hdphotohub --url https://hdphotohub.usefulapi.io/mcp`, then `codex mcp login hdphotohub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HDPhotoHub by UsefulAPI, URL https://hdphotohub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HDPhotoHub by UsefulAPI, URL https://hdphotohub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hdphotohub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HDPhotoHub API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Make one in HDPhotoHub → Business Tools → API & Webhooks → API Tokens → Create Token: pick the user the token acts as (the owner sees everything, including orders). Your token is used only to call the API on your behalf; it is never shown to anyone.

Connected before December 2026 with an old v1 API key? HDPhotoHub is retiring that API, so make an API token as above. Paste the old key in the second field too: your plan and usage then move to this connection.

## Example requests

- Which of my clients have an unpaid balance, and on which sites?
- List all sites for agent jane@example.com and show their status.
- Show the unpaid orders from last month with the client and address.
- Hide the second photo of site 12345 and mark the first one as highlighted.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this HDPhotoHub server only.

## Tools (22)

### Read only (13)

- `hdphotohub_get_brand`: Get brand. Get the business (brand) the API token belongs to: id, name, contact details, address, country and units.
- `hdphotohub_list_users`: List clients. List the business's clients (agents, group admins, assistants) with their balance due and account funds. Filter with search (name, email, phone, address, group or tag), group\_id or status. Returns one page (default 25): items and next\_offset (null when no more). Team members: hdphotohub\_list\_team\_members. API: GET /clients/search, or GET /clients without a filter.
- `hdphotohub_get_user`: Get a client. Get one client by client\_id or email: name, contact details, status, type, billing option and dates.
- `hdphotohub_list_user_transactions`: Client ledger. Get a client's ledger with running balances: orders (debits), payments and credits. view timeline (default) lists every row by date; by-site groups the rows by site with a paid-up flag; manual lists manual transactions. date\_from/date\_to keep timeline rows in that range.
- `hdphotohub_list_sites`: List sites. Find property sites. Filter by search (address or client name), client\_id, group\_id, order\_id, address, city, region, postal\_code, status or bought dates; sort by address, bought, city, client, price or created (add desc). Rows carry the client, media count, order total and balance due. Returns one page (default 25): items and next\_offset (null when no more).
- `hdphotohub_get_site`: Get a site. Get one property site: status, address, client contact details, listing details, its orders (lines, taxes, totals), its media (id, name, type, order, visibility, original URL) and its balance due.
- `hdphotohub_get_media`: Get a media item. Get one media item (photo, video, floor plan, embed) by id: name, type, status, order, file size and the original URL with its width and height.
- `hdphotohub_list_orders`: List orders. Search the business's orders. Rows carry the client, site, address, tasks and unpaid (balance due). Filter by search (order or site id, product, client or team member name, address, group), site\_id, client\_id, status, dates (created, shoot, payment, invoice), delivered or unpaid\_only. Returns one page (default 25): items and next\_offset (null when no more); with site\_id, client\_id or unpaid\_only a page can hold fewer rows than limit, so follow next\_offset. Needs a token that acts as the owner or a user with the Order Management key.
- `hdphotohub_get_order`: Get an order. Get one order: client, site, address, lines (tasks) with team member and status, taxes, payments, totals and unpaid (balance due). HDPhotoHub API v3 gives no invoice link.
- `hdphotohub_list_groups`: List groups. List groups (brokerages and teams). name keeps groups whose name contains it (up to the first 1,000 groups). Returns one page (default 25): items and next\_offset (null when no more).
- `hdphotohub_get_group`: Get a group. Get one group by id; include\_clients adds the group's clients.
- `hdphotohub_list_team_members`: List team members. List the business's team members (photographers, staff): id, name, email, phone, status and markets.
- `hdphotohub_list_order_tags`: List order tags. List available tags for orders in this HDPhotoHub business. Use an active tag's id with hdphotohub\_add\_order\_tag.

### Changes data (5)

- `hdphotohub_add_order_tag`: Add tag to order. WRITE: attach an existing order tag. Ask the user before changing the order. The order and its tag have to belong to the same business. An order can only carry a given tag once.
- `hdphotohub_update_site`: Update a site. WRITE: change fields of a property site; only the fields you pass change. In a test on 2026-12-05 HDPhotoHub refused every field (400 Invalid field) on sites not yet paid for. The address is locked 90 days after the site went live. A site with an unpaid balance cannot move to another client. Status: hdphotohub\_set\_site\_status.
- `hdphotohub_set_site_status`: Set site status. WRITE: set a site's status. active works only while the site has a current marketing kit; this tool never buys a delivery. In a test on 2026-12-05 HDPhotoHub refused status changes (400 Invalid field) on sites not yet paid for.
- `hdphotohub_update_media`: Update a media item. WRITE: change a media item's name, description, type, visibility, highlight or download and branding flags.
- `hdphotohub_upsert_user`: Create or update a client. WRITE: with client\_id, change only the fields you pass. Without client\_id, the client with that exact email is updated; if there is none, a new client is created (name and email required; HDPhotoHub may email them a welcome).

### Your UsefulAPI plan (4)

- `hdphotohub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hdphotohub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HDPhotoHub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hdphotohub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HDPhotoHub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hdphotohub_cancel_subscription`: Cancel the paid plan. Cancel every paid HDPhotoHub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hdphotohub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HDPhotoHub in Claude or ChatGPT?

Find clients with an unpaid balance. Review all sites of one agent. Hide a photo and highlight the best one. Add a new agent as a client. Check the payment history of a client. See [what you can do](https://usefulapi.io/hdphotohub/#uses) for the details.

### Is this an official HDPhotoHub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HDPhotoHub. The server calls the HDPhotoHub API with your own HDPhotoHub access, so it sees only the data that your account can see.

### How do I connect HDPhotoHub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HDPhotoHub by UsefulAPI** and the URL `https://hdphotohub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HDPhotoHub API token**. Then turn on **HDPhotoHub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hdphotohub https://hdphotohub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hdphotohub/#connect).

### How do I connect HDPhotoHub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HDPhotoHub by UsefulAPI** and the URL `https://hdphotohub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HDPhotoHub API token**. Then install **HDPhotoHub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HDPhotoHub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HDPhotoHub API token**. See [Before you connect](https://usefulapi.io/hdphotohub/#setup) for where to find it.

### Do I put my HDPhotoHub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HDPhotoHub API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HDPhotoHub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HDPhotoHub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HDPhotoHub.

### Can the AI change my HDPhotoHub data?

Yes, if you approve it. 5 of the 18 HDPhotoHub tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hdphotohub_usage_status` is free). They do not change the limits of the HDPhotoHub API, which still apply. Each subscription covers this HDPhotoHub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hdphotohub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hdphotohub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hdphotohub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HDPhotoHub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hdphotohub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HDPhotoHub MCP server page](https://usefulapi.io/hdphotohub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
