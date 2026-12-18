# Quentn MCP server

> Read contacts, tags, deals and campaign stats; write contacts, contact tags and deals in Quentn. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Quentn).

- Server URL: https://quentn.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/quentn/

## Connect Quentn to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Quentn by UsefulAPI, URL https://quentn.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Quentn%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fquentn.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http quentn https://quentn.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install quentn@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Quentn by UsefulAPI' https://quentn.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add quentn --url https://quentn.usefulapi.io/mcp`, then `codex mcp login quentn`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Quentn by UsefulAPI, URL https://quentn.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Quentn by UsefulAPI, URL https://quentn.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://quentn.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Quentn system address** and **Quentn API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Quentn → **Settings → Quentn API V3** (Basic plan or higher). The system address is the part before **.quentn.com** in your system URL, for example **xk7mdf.eu-5**. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which contacts were added this month and carry the tag 'webinar'?
- Show the deals in our sales pipeline that are still open, with their stage.
- Add the tag 'vip' to the contact jane@example.com.
- How many contacts does campaign 12 reach, per week, since 1 October?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Quentn server only.

## Tools (25)

### Read only (15)

- `quentn_list_contacts`: List contacts. List contacts, newest first by default. Filter by tag ids or by creation date. Uses keyset pages: pass next\_cursor back to get the next page.
- `quentn_get_contact`: Get a contact. Read one contact by its numeric id or e-mail address.
- `quentn_count_contacts`: Count contacts. Count the contacts that match a tag or creation-date filter.
- `quentn_list_contact_tags`: List a contact's tags. List the tags currently assigned to one contact, with the date each was assigned.
- `quentn_list_tags`: List tags. List the tags used to segment contacts. Use the ids with the contact filters.
- `quentn_list_contact_fields`: List custom contact fields. List the custom contact field definitions and their containers. They describe the shape of a contact, not its data.
- `quentn_list_pipelines`: List sales pipelines. List the sales pipelines with their currency and opportunity counts.
- `quentn_list_pipeline_stages`: List pipeline stages. List the ordered stages of one sales pipeline.
- `quentn_list_opportunities`: List opportunities. List deals (opportunities) in the sales pipelines, optionally by pipeline or stage.
- `quentn_get_contact_pipeline_status`: Get a contact's deals. List the deals of one contact across pipelines, with their state. The status filter is 'operator|value', for example 'eq|active' or 'in|won,lost'.
- `quentn_list_lost_reasons`: List lost reasons. List the reasons that can close a lost deal.
- `quentn_list_campaigns`: List campaigns. List the marketing campaigns (automations) with their status.
- `quentn_get_campaign_stats`: Get campaign statistics. Read the contact numbers of one campaign over a date range, per day, week or month.
- `quentn_list_webpages`: List webpages. List the landing pages and webpages of the system.
- `quentn_list_domains`: List own domains. List the own domains of the system, with their state and whether they are live.

### Changes data (6)

- `quentn_create_contact`: Create a contact. Create a contact, or merge into an existing one with the same e-mail (default update\_add overwrites fields). Add only contacts who gave e-mail consent (Quentn terms, section 4). Needs mail, or first\_name, family\_name, ba\_street, ba\_city and ba\_postal\_code.
- `quentn_update_contact`: Update a contact. Change fields of one contact by its numeric id. Only the fields you pass are sent. Use the tag tools to change tags.
- `quentn_add_contact_tags`: Add tags to a contact. Assign tags to one contact. A tag the contact already has is a no-op.
- `quentn_remove_contact_tags`: Remove tags from a contact. Remove tags from one contact. Removing a tag the contact lacks is a no-op.
- `quentn_create_opportunity`: Create an opportunity. Create a deal for one contact in a pipeline stage.
- `quentn_move_opportunity`: Move, win or lose an opportunity. Move a deal to another stage, or mark it won or lost. moveToStage needs stage\_id; lost takes lost\_reason\_id or lost\_reason\_title. Deleting deals is not offered.

### Your UsefulAPI plan (4)

- `quentn_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `quentn_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Quentn tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `quentn_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Quentn (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `quentn_cancel_subscription`: Cancel the paid plan. Cancel every paid Quentn subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run quentn\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Quentn in Claude or ChatGPT?

Count and list contacts by tag or date. Review one contact's tags and deals. Track open deals across the sales pipeline. Measure how a campaign reaches contacts. Add a consented contact and tag it. Create a deal and move it through the pipeline. See [what you can do](https://usefulapi.io/quentn/#uses) for the details.

### Is this an official Quentn product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Quentn. The server calls the Quentn API with your own Quentn access, so it sees only the data that your account can see.

### How do I connect Quentn to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Quentn by UsefulAPI** and the URL `https://quentn.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Quentn system address** and **Quentn API key**. Then turn on **Quentn by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http quentn https://quentn.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/quentn/#connect).

### How do I connect Quentn to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Quentn by UsefulAPI** and the URL `https://quentn.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Quentn system address** and **Quentn API key**. Then install **Quentn by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Quentn MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Quentn system address** and **Quentn API key**. See [Before you connect](https://usefulapi.io/quentn/#setup) for where to find them.

### Do I put my Quentn key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Quentn system address** and **Quentn API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Quentn credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Quentn API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Quentn.

### Can the AI change my Quentn data?

Yes, if you approve it. 6 of the 21 Quentn tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`quentn_usage_status` is free). They do not change the limits of the Quentn API, which still apply. Each subscription covers this Quentn server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `quentn_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `quentn_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `quentn_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Quentn tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `quentn_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Quentn MCP server page](https://usefulapi.io/quentn/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
