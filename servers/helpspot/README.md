# HelpSpot MCP server

> Search and read requests; create requests and add notes or assignments in HelpSpot. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HelpSpot).

- Server URL: https://helpspot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/helpspot/

## Connect HelpSpot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HelpSpot by UsefulAPI, URL https://helpspot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HelpSpot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhelpspot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http helpspot https://helpspot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install helpspot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HelpSpot by UsefulAPI' https://helpspot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add helpspot --url https://helpspot.usefulapi.io/mcp`, then `codex mcp login helpspot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HelpSpot by UsefulAPI, URL https://helpspot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HelpSpot by UsefulAPI, URL https://helpspot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://helpspot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HelpSpot site** and **HelpSpot staff API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The site is the first part of your HelpSpot address (`https://**yourname**.helpspot.com`). Create the token in HelpSpot under your **staff profile, API keys**. Your administrator must enable the Private API under **Admin → Settings → Web Services API**. The token has the same rights as your staff account, so use a staff account with only the access the AI client needs.

## Example requests

- Which open requests are still unassigned in my inbox?
- Show request 12745 with all its notes.
- Find the requests from jane@example.com opened this month.
- Add a private note to request 12745 and assign it to Sam.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HelpSpot server only.

## Tools (16)

### Read only (10)

- `helpspot_get_request`: Get a request. Get one HelpSpot request by number: status, category, assigned staff, custom fields and its notes.
- `helpspot_get_requests`: Get several requests. Get several HelpSpot requests by number in one call (up to 50).
- `helpspot_search_requests`: Search requests. Search HelpSpot requests by text, customer, status, category, assigned staff, open state or date. Use the ids from the list tools. Dates are unix timestamps.
- `helpspot_get_filter_requests`: List requests in a filter. List the requests in one HelpSpot filter (queue). Use helpspot\_list\_filters for the filter ids, or inbox / myq.
- `helpspot_list_filters`: List filters. List the filters (queues) the signed-in staff member can use, with their ids and open counts.
- `helpspot_list_categories`: List categories. List the HelpSpot request categories with their ids. Use the ids in create, update and search.
- `helpspot_list_status_types`: List status types. List the HelpSpot request statuses with their ids. Use the ids in update and search.
- `helpspot_list_staff`: List active staff. List the active HelpSpot staff members with their ids (xPerson). Use the ids for assignment.
- `helpspot_get_my_preferences`: Show my profile. Show the signed-in staff member's HelpSpot profile and preferences (id, name, e-mail, signature).
- `helpspot_list_canned_responses`: List canned responses. List the canned responses (saved reply templates) the signed-in staff member can see.

### Changes data (2)

- `helpspot_create_request`: Create a request. Create a HelpSpot request with its first note and a category. A public note (noteType 1) emails the customer, so use a private note unless the customer should read it.
- `helpspot_update_request`: Update a request. Change one HelpSpot request: add a note, set the category, assignment, status or open state. A public note (noteType 1) emails the customer. Nothing is deleted.

### Your UsefulAPI plan (4)

- `helpspot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `helpspot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HelpSpot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `helpspot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HelpSpot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `helpspot_cancel_subscription`: Cancel the paid plan. Cancel every paid HelpSpot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run helpspot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HelpSpot in Claude or ChatGPT?

Work through a filter of open requests. Find all requests from one customer. Look up ids for searches and updates. Add a private note and assign a request. Open a new request with a first note. Look up saved canned responses. See [what you can do](https://usefulapi.io/helpspot/#uses) for the details.

### Is this an official HelpSpot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HelpSpot. The server calls the HelpSpot API with your own HelpSpot access, so it sees only the data that your account can see.

### How do I connect HelpSpot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HelpSpot by UsefulAPI** and the URL `https://helpspot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HelpSpot site** and **HelpSpot staff API token**. Then turn on **HelpSpot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http helpspot https://helpspot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/helpspot/#connect).

### How do I connect HelpSpot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HelpSpot by UsefulAPI** and the URL `https://helpspot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HelpSpot site** and **HelpSpot staff API token**. Then install **HelpSpot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HelpSpot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HelpSpot site** and **HelpSpot staff API token**. See [Before you connect](https://usefulapi.io/helpspot/#setup) for where to find them.

### Do I put my HelpSpot key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HelpSpot site** and **HelpSpot staff API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HelpSpot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HelpSpot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HelpSpot.

### Can the AI change my HelpSpot data?

Yes, if you approve it. 2 of the 12 HelpSpot tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`helpspot_usage_status` is free). They do not change the limits of the HelpSpot API, which still apply. Each subscription covers this HelpSpot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `helpspot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `helpspot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `helpspot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HelpSpot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `helpspot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HelpSpot MCP server page](https://usefulapi.io/helpspot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
