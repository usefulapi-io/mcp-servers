# Better Proposals MCP server

> Read proposals, templates, companies and quotes; create and edit proposals in Better Proposals. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Better Proposals).

- Server URL: https://better-proposals.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/better-proposals/

## Connect Better Proposals to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Better Proposals by UsefulAPI, URL https://better-proposals.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Better%20Proposals%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbetter-proposals.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http better-proposals https://better-proposals.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install better-proposals@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Better Proposals by UsefulAPI' https://better-proposals.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add better-proposals --url https://better-proposals.usefulapi.io/mcp`, then `codex mcp login better-proposals`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Better Proposals by UsefulAPI, URL https://better-proposals.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Better Proposals by UsefulAPI, URL https://better-proposals.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://better-proposals.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Better Proposals API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in your Better Proposals account: open the **API key generator**, then click **Generate API Key**. The API needs a Premium or Enterprise plan. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which proposals were opened but not signed yet?
- Show me all signed proposals and their totals.
- Create a draft proposal for Acme from our standard template.
- How many proposals do we have in total?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Better Proposals server only.

## Tools (23)

### Read only (17)

- `betterproposals_list_proposals`: List proposals. List proposals in the account, optionally only one state: all, new, opened, sent, signed or paid. Each item carries the proposal id and its details.
- `betterproposals_get_proposal_count`: Count proposals. Get the total number of proposals in the account.
- `betterproposals_get_proposal`: Get a proposal. Get one proposal by id: its status, company, contacts, currency, totals, sections and links.
- `betterproposals_list_templates`: List templates. List the proposal templates in the account. Use a template id when creating a proposal.
- `betterproposals_get_template`: Get a template. Get one template by id, with its sections and content.
- `betterproposals_list_companies`: List companies. List the client companies saved in the account. Use a company id when creating a proposal.
- `betterproposals_get_company`: Get a company. Get one client company by id, with its contact details.
- `betterproposals_list_currencies`: List currencies. List the currencies available for proposals.
- `betterproposals_get_currency`: Get a currency. Get one currency by id.
- `betterproposals_list_document_types`: List document types. List the document types (for example Proposal). Use a name or id when creating a proposal.
- `betterproposals_list_quotes`: List quotes. List the quotes in the account.
- `betterproposals_get_quote`: Get a quote. Get one quote by id, with its line items and totals.
- `betterproposals_get_settings`: Get account settings. Get the account settings (also a cheap check that the token works).
- `betterproposals_get_brand_settings`: Get brand settings. Get the brand settings (brands, logos, colours) of the account.
- `betterproposals_list_merge_tags`: List merge tags. List the custom merge tags of the account, for use in MergeTags when creating a proposal.
- `betterproposals_list_library_items`: List content library items. List the items of the account's Content Library (blocks, sections, pricing tables), newest first. Set prebuilt to list the vendor's prebuilt blocks and sections instead.
- `betterproposals_get_library_item`: Get a content library item. Get one Content Library item with its full content: a block's HTML, a section's blocks, or a pricing table's line items.

### Changes data (2)

- `betterproposals_create_proposal`: Create a proposal. Create a new proposal from a template for a company. Returns the proposal's view, preview and editor links. The vendor API reference documents no email step for this call.
- `betterproposals_edit_proposal`: Edit a proposal. Change settings of an existing proposal. Only the fields you pass change. Recipients are not editable here.

### Your UsefulAPI plan (4)

- `betterproposals_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `betterproposals_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Better Proposals tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `betterproposals_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Better Proposals (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `betterproposals_cancel_subscription`: Cancel the paid plan. Cancel every paid Better Proposals subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run betterproposals\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Better Proposals in Claude or ChatGPT?

Find proposals opened but not signed yet. Review signed proposals and the proposal count. Check templates and merge tags before drafting. Draft a proposal from a template for a client. Change the settings of a proposal. See [what you can do](https://usefulapi.io/better-proposals/#uses) for the details.

### Is this an official Better Proposals product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Better Proposals. The server calls the Better Proposals API with your own Better Proposals access, so it sees only the data that your account can see.

### How do I connect Better Proposals to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Better Proposals by UsefulAPI** and the URL `https://better-proposals.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Better Proposals API token**. Then turn on **Better Proposals by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http better-proposals https://better-proposals.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/better-proposals/#connect).

### How do I connect Better Proposals to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Better Proposals by UsefulAPI** and the URL `https://better-proposals.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Better Proposals API token**. Then install **Better Proposals by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Better Proposals MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Better Proposals API token**. See [Before you connect](https://usefulapi.io/better-proposals/#setup) for where to find it.

### Do I put my Better Proposals key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Better Proposals API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Better Proposals credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Better Proposals API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Better Proposals.

### Can the AI change my Better Proposals data?

Yes, if you approve it. 2 of the 19 Better Proposals tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`betterproposals_usage_status` is free). They do not change the limits of the Better Proposals API, which still apply. Each subscription covers this Better Proposals server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `betterproposals_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `betterproposals_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `betterproposals_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Better Proposals tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `betterproposals_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Better Proposals MCP server page](https://usefulapi.io/better-proposals/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
