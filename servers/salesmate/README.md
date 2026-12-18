# Salesmate MCP server

> Read contacts, companies, deals, notes and users; create contacts and add notes in Salesmate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Salesmate).

- Server URL: https://salesmate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/salesmate/

## Connect Salesmate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Salesmate by UsefulAPI, URL https://salesmate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Salesmate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsalesmate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http salesmate https://salesmate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install salesmate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Salesmate by UsefulAPI' https://salesmate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add salesmate --url https://salesmate.usefulapi.io/mcp`, then `codex mcp login salesmate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Salesmate by UsefulAPI, URL https://salesmate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Salesmate by UsefulAPI, URL https://salesmate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://salesmate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Salesmate link name** and **Salesmate Access Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The link name is the first part of your Salesmate address (`https://**yourname**.salesmate.io`). Find the Access Key in Salesmate: click your profile picture, then **My Account**, then the **Access Key** tab. The key acts as you, so Salesmate shows only the data your user can see. Use a dedicated user for this connection if you can. Your key is used only to call the Salesmate API on your behalf; it is never shown to anyone.

## Example requests

- Which deals are open in the sales pipeline, and who owns each one?
- Find contacts created this month that have no company linked.
- Show the notes on the Acme deal and add a note that the proposal was sent today.
- Which users are active in our Salesmate account?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Salesmate server only.

## Tools (17)

### Read only (11)

- `salesmate_list_active_users`: List active users. List the active users of the Salesmate account (owners for contacts, companies and deals).
- `salesmate_get_module_id`: Get module id. Get the numeric id of a module from its internal name (e.g. contact, deal, or a custom module).
- `salesmate_get_contact`: Get a contact. Get one contact by id, with its fields.
- `salesmate_search_contacts`: Search contacts. Search contacts with filter rules (AND), field selection, sorting and paging; at most 250 per call.
- `salesmate_get_company`: Get a company. Get one company by id, with its fields.
- `salesmate_search_companies`: Search companies. Search companies with filter rules (AND), field selection, sorting and paging.
- `salesmate_get_deal`: Get a deal. Get one deal by id, with its fields (stage, pipeline, owner, primary contact).
- `salesmate_search_deals`: Search deals. Search deals with filter rules (AND), field selection and sorting. The API returns one batch per call and takes no offset.
- `salesmate_get_activity`: Get an activity. Get one activity (task, call, meeting or email) by id.
- `salesmate_list_notes`: List notes. List the notes of one record. module\_id is the module's numeric id (contact 1, deal 4, company 5; a custom module's id from salesmate\_get\_module\_id).
- `salesmate_get_custom_record`: Get a custom module record. Get one record of a custom module by its numeric module id and record id. Get the module id from salesmate\_get\_module\_id.

### Changes data (2)

- `salesmate_create_contact`: Create a contact. Create a contact. last\_name and owner (a user id from salesmate\_list\_active\_users) are required by Salesmate. This creates a record that is visible to the account's users.
- `salesmate_add_note`: Add a note. Add a note to a contact, company or deal. The text is escaped and stored as a plain note.

### Your UsefulAPI plan (4)

- `salesmate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `salesmate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Salesmate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `salesmate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Salesmate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `salesmate_cancel_subscription`: Cancel the paid plan. Cancel every paid Salesmate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run salesmate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Salesmate in Claude or ChatGPT?

Review the deals in the sales pipeline. Find contacts that match a rule. Read the notes of a record and one activity. Add a new contact with an owner and a note. Read a custom module record. See [what you can do](https://usefulapi.io/salesmate/#uses) for the details.

### Is this an official Salesmate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Salesmate. The server calls the Salesmate API with your own Salesmate access, so it sees only the data that your account can see.

### How do I connect Salesmate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Salesmate by UsefulAPI** and the URL `https://salesmate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Salesmate link name** and **Salesmate Access Key**. Then turn on **Salesmate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http salesmate https://salesmate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/salesmate/#connect).

### How do I connect Salesmate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Salesmate by UsefulAPI** and the URL `https://salesmate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Salesmate link name** and **Salesmate Access Key**. Then install **Salesmate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Salesmate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Salesmate link name** and **Salesmate Access Key**. See [Before you connect](https://usefulapi.io/salesmate/#setup) for where to find them.

### Do I put my Salesmate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Salesmate link name** and **Salesmate Access Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Salesmate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Salesmate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Salesmate.

### Can the AI change my Salesmate data?

Yes, if you approve it. 2 of the 13 Salesmate tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`salesmate_usage_status` is free). They do not change the limits of the Salesmate API, which still apply. Each subscription covers this Salesmate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `salesmate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `salesmate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `salesmate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Salesmate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `salesmate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Salesmate MCP server page](https://usefulapi.io/salesmate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
