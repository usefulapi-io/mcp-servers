# Memberstack MCP server

> Manage members, their plan links and data table records; verify member tokens in Memberstack. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Memberstack).

- Server URL: https://memberstack.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/memberstack/

## Connect Memberstack to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Memberstack by UsefulAPI, URL https://memberstack.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Memberstack%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmemberstack.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http memberstack https://memberstack.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install memberstack@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Memberstack by UsefulAPI' https://memberstack.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add memberstack --url https://memberstack.usefulapi.io/mcp`, then `codex mcp login memberstack`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Memberstack by UsefulAPI, URL https://memberstack.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Memberstack by UsefulAPI, URL https://memberstack.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://memberstack.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Memberstack secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Memberstack dashboard under **Developer → Keys & IDs**. Use the secret key (it starts with **sk_sb_** for test mode or **sk_** for live mode), not the public key. The key gives full access to the app, so keep it private. [API guide](https://developers.memberstack.com/admin-rest-api/quick-start).

## Example requests

- How many members signed up this week, and which plans are they on?
- Find the member for jane@example.com and show her plan connections.
- Add the free plan pln\_newsletter to member mem\_abc123.
- List the rows of the 'products' data table where inStock is true.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Memberstack server only.

## Tools (16)

### Read only (6)

- `memberstack_list_members`: List members. List members of the app, one page at a time (newest or oldest first). Page with endCursor as after while hasNextPage is true.
- `memberstack_get_member`: Get a member. Get one member by member id (mem\_...) or by email address, with plan connections and custom fields.
- `memberstack_verify_token`: Verify a member token. Check a member's JWT (from the browser) is valid and not expired, and return its payload. An invalid token returns valid: false.
- `memberstack_list_data_tables`: List data tables. List the app's data tables with their fields and access rules.
- `memberstack_get_data_table`: Get a data table. Get one data table with its fields (key, type, required).
- `memberstack_query_records`: Query data table records. Find records in a data table with filters, sorting and cursor pages (take up to 100). Pass findMany for a list or findUnique for one record. A query that only reads does not change data.

### Changes data (6)

- `memberstack_create_member`: Create a member. Create a member. Password is required unless the app uses passwordless sign-in. Plans must be free plans; paid plans need the browser checkout.
- `memberstack_update_member`: Update a member. Change a member's email, custom fields, metadata, JSON data, login redirect, verified flag or profile image. Only the fields you pass change.
- `memberstack_add_free_plan`: Add a free plan to a member. Connect a free plan (no prices) to a member. Paid plans are rejected (plan-not-free).
- `memberstack_remove_free_plan`: Remove a free plan from a member. Disconnect a free plan from a member, which removes the access that plan grants. Only free plans can be removed this way.
- `memberstack_create_record`: Create a data table record. Add a record to a data table. Pass member\_id to link the record to a member.
- `memberstack_update_record`: Update a data table record. Change the listed fields of one data table record. Other fields stay as they are.

### Your UsefulAPI plan (4)

- `memberstack_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `memberstack_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Memberstack tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `memberstack_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Memberstack (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `memberstack_cancel_subscription`: Cancel the paid plan. Cancel every paid Memberstack subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run memberstack\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Memberstack in Claude or ChatGPT?

List members and read one member. Check a member's login token. Query records in a data table. Add or change data table records. Create or update a member. Connect or disconnect an access plan on a member. See [what you can do](https://usefulapi.io/memberstack/#uses) for the details.

### Is this an official Memberstack product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Memberstack. The server calls the Memberstack API with your own Memberstack access, so it sees only the data that your account can see.

### How do I connect Memberstack to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Memberstack by UsefulAPI** and the URL `https://memberstack.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Memberstack secret key**. Then turn on **Memberstack by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http memberstack https://memberstack.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/memberstack/#connect).

### How do I connect Memberstack to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Memberstack by UsefulAPI** and the URL `https://memberstack.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Memberstack secret key**. Then install **Memberstack by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Memberstack MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Memberstack secret key**. See [Before you connect](https://usefulapi.io/memberstack/#setup) for where to find it.

### Do I put my Memberstack key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Memberstack secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Memberstack credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Memberstack API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Memberstack.

### Can the AI change my Memberstack data?

Yes, if you approve it. 6 of the 12 Memberstack tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`memberstack_usage_status` is free). They do not change the limits of the Memberstack API, which still apply. Each subscription covers this Memberstack server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `memberstack_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `memberstack_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `memberstack_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Memberstack tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `memberstack_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Memberstack MCP server page](https://usefulapi.io/memberstack/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
