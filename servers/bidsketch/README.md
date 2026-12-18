# Bidsketch MCP server

> Read Bidsketch clients, proposals, fees and templates; create and update clients, proposals, fees. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bidsketch).

- Server URL: https://bidsketch.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bidsketch/

## Connect Bidsketch to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bidsketch by UsefulAPI, URL https://bidsketch.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bidsketch%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbidsketch.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bidsketch https://bidsketch.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bidsketch@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bidsketch by UsefulAPI' https://bidsketch.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bidsketch --url https://bidsketch.usefulapi.io/mcp`, then `codex mcp login bidsketch`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bidsketch by UsefulAPI, URL https://bidsketch.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bidsketch by UsefulAPI, URL https://bidsketch.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bidsketch.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bidsketch API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Bidsketch → **Account → API Tokens** (only Admin users can create tokens). The token acts with full access to your Bidsketch account. Your token is used only to call the Bidsketch API on your behalf; it is never shown to anyone.

## Example requests

- Which proposals are still pending and who are they for?
- Show the fees and sections of my latest proposal.
- Create a client called Acme Ltd and a proposal for them from my web design template.
- List my saved fees grouped by category.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bidsketch server only.

## Tools (33)

### Read only (17)

- `bidsketch_list_clients`: List clients. List the clients (people or companies proposals are prepared for) with id, name, email and phone.
- `bidsketch_get_client`: Get a client. Get one client with full contact details, address, notes and secondary contact.
- `bidsketch_list_client_proposals`: List a client's proposals. List the proposals of one client with status (Pending, Viewed, Accepted, Declined) and draft flag.
- `bidsketch_list_proposals`: List proposals. List all proposals with name, status (Pending, Viewed, Accepted, Declined), draft flag and dates.
- `bidsketch_get_proposal_stats`: Get proposal stats. Proposal statistics for the account (the total number of proposals).
- `bidsketch_get_proposal`: Get a proposal. Get one proposal: status, client, currency, fee subtotals and total, tax/discount, settings and counts of its opening sections, fees and closing sections.
- `bidsketch_get_proposal_content`: Get a proposal's content. Get the full content of a proposal in order: opening sections, fees and closing sections.
- `bidsketch_list_proposal_sections`: List a proposal's sections. List the text sections of one proposal (opening and closing).
- `bidsketch_get_proposal_section`: Get a proposal section. Get one section of a proposal with its HTML description.
- `bidsketch_list_proposal_fees`: List a proposal's fees. List the fee lines of one proposal with type, totals and the optional flag.
- `bidsketch_get_proposal_fee`: Get a proposal fee. Get one fee line of a proposal.
- `bidsketch_list_fees`: List saved fees. List the reusable fees saved on the account with category, type and total.
- `bidsketch_get_fee`: Get a saved fee. Get one saved fee with amount, quantity, unit and description.
- `bidsketch_list_sections`: List saved sections. List the reusable content sections saved on the account with category and type (opening or closing).
- `bidsketch_get_section`: Get a saved section. Get one saved section with its HTML description.
- `bidsketch_list_templates`: List proposal templates. List the proposal templates saved on the account. Use a template id with bidsketch\_create\_proposal.
- `bidsketch_get_template`: Get a proposal template. Get one template with the saved sections and fees it is made of.

### Changes data (12)

- `bidsketch_create_client`: Create a client. WRITE: create a client in Bidsketch. first\_name, last\_name and email are required (put a company name in `name`). Some Bidsketch plans cap the number of clients (HTTP 426 when reached).
- `bidsketch_update_client`: Update a client. WRITE: change fields of an existing client; only the fields you pass are sent and overwrite the old values.
- `bidsketch_create_proposal`: Create a proposal. WRITE: create a proposal for a client, optionally from a template (template\_id from bidsketch\_list\_templates, which copies its sections and fees). The proposal is created as a draft; this tool does not send anything to the client. Some plans cap the number of proposals (HTTP 426).
- `bidsketch_update_proposal`: Update a proposal. WRITE: change fields of a proposal; only the fields you pass are sent and overwrite the old values.
- `bidsketch_add_proposal_section`: Add a section to a proposal. WRITE: add a text section to a proposal, as an opening or closing section.
- `bidsketch_update_proposal_section`: Update a proposal section. WRITE: change a section of a proposal; only the fields you pass are sent and overwrite the old values.
- `bidsketch_add_proposal_fee`: Add a fee to a proposal. WRITE: add a fee line to a proposal; it changes the proposal's price. Fixed fees take amount as the total; hourly, monthly and yearly fees take amount per unit and a quantity.
- `bidsketch_update_proposal_fee`: Update a proposal fee. WRITE: change a fee line of a proposal (changes its price); only the fields you pass are sent.
- `bidsketch_create_fee`: Create a saved fee. WRITE: save a reusable fee on the account (it is not added to any proposal).
- `bidsketch_update_fee`: Update a saved fee. WRITE: change a saved fee; only the fields you pass are sent. Proposals that already use it keep their own copy.
- `bidsketch_create_section`: Create a saved section. WRITE: save a reusable content section on the account (it is not added to any proposal).
- `bidsketch_update_section`: Update a saved section. WRITE: change a saved section; only the fields you pass are sent. Proposals that already use it keep their own copy.

### Your UsefulAPI plan (4)

- `bidsketch_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bidsketch_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bidsketch tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bidsketch_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bidsketch (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bidsketch_cancel_subscription`: Cancel the paid plan. Cancel every paid Bidsketch subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bidsketch\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bidsketch in Claude or ChatGPT?

Check which proposals are viewed, accepted or declined. Read a proposal's content and price. Look up, add or update a client. Create a draft proposal from a template. Edit the sections and fees of a proposal. Save reusable fees and text sections. See [what you can do](https://usefulapi.io/bidsketch/#uses) for the details.

### Is this an official Bidsketch product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bidsketch. The server calls the Bidsketch API with your own Bidsketch access, so it sees only the data that your account can see.

### How do I connect Bidsketch to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bidsketch by UsefulAPI** and the URL `https://bidsketch.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bidsketch API token**. Then turn on **Bidsketch by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bidsketch https://bidsketch.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bidsketch/#connect).

### How do I connect Bidsketch to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bidsketch by UsefulAPI** and the URL `https://bidsketch.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bidsketch API token**. Then install **Bidsketch by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bidsketch MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bidsketch API token**. See [Before you connect](https://usefulapi.io/bidsketch/#setup) for where to find it.

### Do I put my Bidsketch key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bidsketch API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bidsketch credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bidsketch API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bidsketch.

### Can the AI change my Bidsketch data?

Yes, if you approve it. 12 of the 29 Bidsketch tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bidsketch_usage_status` is free). They do not change the limits of the Bidsketch API, which still apply. Each subscription covers this Bidsketch server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bidsketch_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bidsketch_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bidsketch_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bidsketch tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bidsketch_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bidsketch MCP server page](https://usefulapi.io/bidsketch/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
