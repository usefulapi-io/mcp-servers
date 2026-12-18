# Nusii MCP server

> Read proposals and clients; create and update proposals, clients and line items in Nusii. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nusii).

- Server URL: https://nusii.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nusii/

## Connect Nusii to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nusii by UsefulAPI, URL https://nusii.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nusii%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnusii.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nusii https://nusii.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nusii@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nusii by UsefulAPI' https://nusii.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nusii --url https://nusii.usefulapi.io/mcp`, then `codex mcp login nusii`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nusii by UsefulAPI, URL https://nusii.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nusii by UsefulAPI, URL https://nusii.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nusii.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nusii API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Nusii → **Settings → API**. The key acts as the team member who created it and allows only what that member's role allows. It is used only to call the Nusii API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which proposals did clients open this week, and which have not been answered yet?
- Draft a new proposal for the client Acme Ltd from our web design template.
- Add a line item called Hosting for 120.00 EUR to the Pricing section of proposal 4411.
- Archive the proposal 'Old website quote' that expired last month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nusii server only.

## Tools (29)

### Read only (17)

- `nusii_get_account`: Get my Nusii account. Get the connected Nusii account details: name, subdomain, currency, country and contact e-mail.
- `nusii_list_clients`: List clients. List the clients (customers) of the account, with name, e-mail, locale and currency.
- `nusii_get_client`: Get a client. Get one client by id.
- `nusii_list_proposals`: List proposals. List proposals with their title and status. Use it to find a proposal id.
- `nusii_get_proposal`: Get a proposal. Get one proposal by id, with its status, title, client and dates.
- `nusii_list_proposal_activities`: List proposal activities. List the activity log of proposals, filtered by proposal or client.
- `nusii_get_proposal_activity`: Get a proposal activity. Get one proposal activity by id.
- `nusii_list_taxations`: List proposal taxes. List the tax lines of one proposal.
- `nusii_list_sections`: List sections. List the sections of a proposal or a template. Pass one of the two ids.
- `nusii_get_section`: Get a section. Get one section by id.
- `nusii_list_line_items`: List line items. List the line items (priced rows) of one section.
- `nusii_get_line_item`: Get a line item. Get one line item by id.
- `nusii_list_templates`: List templates. List proposal templates.
- `nusii_get_template`: Get a template. Get one template by id. To read its sections, use nusii\_list\_sections with template\_id.
- `nusii_list_users`: List team members. List the team members of the account.
- `nusii_list_themes`: List themes. List the proposal themes the account can use.
- `nusii_list_currencies`: List currencies. List the currencies Nusii supports.

### Changes data (8)

- `nusii_create_client`: Create a client. Create a client record. It sends nothing to the client.
- `nusii_update_client`: Update a client. Change the fields of one client. Only the fields you pass are sent.
- `nusii_create_proposal`: Create a proposal. Create a draft proposal, optionally from a template, for a client. It does not send the proposal.
- `nusii_update_proposal`: Update a proposal. Change the title of one proposal.
- `nusii_archive_proposal`: Archive a proposal. Archive one proposal by id. It does not delete the proposal, and this server offers no delete tool.
- `nusii_create_section`: Create a section. Add a section with a title to a proposal.
- `nusii_create_line_item`: Create a line item. Add a priced line item to a section.
- `nusii_update_line_item`: Update a line item. Change the fields of one line item. Only the fields you pass are sent.

### Your UsefulAPI plan (4)

- `nusii_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nusii_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nusii tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nusii_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nusii (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nusii_cancel_subscription`: Cancel the paid plan. Cancel every paid Nusii subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nusii\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nusii in Claude or ChatGPT?

Review proposal status and activity. Look up a client and its details. Read the sections and prices of a proposal. Draft a proposal from a template. Add a priced line item to a section. Archive a proposal you no longer need. See [what you can do](https://usefulapi.io/nusii/#uses) for the details.

### Is this an official Nusii product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nusii. The server calls the Nusii API with your own Nusii access, so it sees only the data that your account can see.

### How do I connect Nusii to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nusii by UsefulAPI** and the URL `https://nusii.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nusii API key**. Then turn on **Nusii by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nusii https://nusii.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nusii/#connect).

### How do I connect Nusii to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nusii by UsefulAPI** and the URL `https://nusii.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nusii API key**. Then install **Nusii by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nusii MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nusii API key**. See [Before you connect](https://usefulapi.io/nusii/#setup) for where to find it.

### Do I put my Nusii key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nusii API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nusii credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nusii API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nusii.

### Can the AI change my Nusii data?

Yes, if you approve it. 8 of the 25 Nusii tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nusii_usage_status` is free). They do not change the limits of the Nusii API, which still apply. Each subscription covers this Nusii server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nusii_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nusii_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nusii_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nusii tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nusii_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nusii MCP server page](https://usefulapi.io/nusii/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
