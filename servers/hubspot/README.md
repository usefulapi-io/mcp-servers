# HubSpot MCP server

> Search, read, create and update CRM contacts, companies, deals and tickets in HubSpot. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HubSpot).

- Server URL: https://hubspot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hubspot/

## Connect HubSpot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HubSpot by UsefulAPI, URL https://hubspot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HubSpot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhubspot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hubspot https://hubspot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hubspot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HubSpot by UsefulAPI' https://hubspot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hubspot --url https://hubspot.usefulapi.io/mcp`, then `codex mcp login hubspot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HubSpot by UsefulAPI, URL https://hubspot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HubSpot by UsefulAPI, URL https://hubspot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hubspot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HubSpot service key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in HubSpot → **Development → Keys → Service keys** (a super admin or a user with developer tools access). Grant the object scopes you need, for example crm.objects.contacts.read. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which deals are open in the sales pipeline, and in which stage is each one?
- Find contacts created this month whose company is still empty.
- Update the lifecycle stage of contact 123 to customer.
- List the companies linked to these three contacts.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HubSpot server only.

## Tools (13)

### Read only (7)

- `hubspot_list_objects`: List CRM records. List contacts, companies, deals or tickets, one page at a time. Pass the returned paging cursor to get the next page.
- `hubspot_get_object`: Get a CRM record. Get one contact, company, deal or ticket by id, with the requested properties and associated record ids.
- `hubspot_search_objects`: Search CRM records. Search contacts, companies, deals or tickets with property filters (up to 5 filter groups, 6 filters each, ANDed inside a group and ORed across groups), a sort and a free-text query. Returns up to 200 records per page. HubSpot API: POST /crm/objects/2026-09/{objectType}/search. This only reads data.
- `hubspot_list_owners`: List owners. List the users who own CRM records (name, email, user id). Use the owner id in the hubspot\_ownerid property.
- `hubspot_list_pipelines`: List pipelines. List the pipelines and their stages for deals or tickets, with stage ids for filtering and updates.
- `hubspot_list_properties`: List properties. List the property definitions of a contact, company, deal or ticket (internal name, label, type, options). Use it to find the internal names before a search or an update.
- `hubspot_read_associations`: Read associations. Read which records of one type are linked to records of another type, for up to 100 source ids per call (for example, the companies linked to some contacts). HubSpot API: POST /crm/associations/2026-09/{fromObjectType}/{toObjectType}/batch/read. This only reads data.

### Changes data (2)

- `hubspot_create_object`: Create a CRM record. Create a contact, company, deal or ticket with the given property values. This writes new data to the customer's HubSpot account.
- `hubspot_update_object`: Update a CRM record. Change the given property values of one contact, company, deal or ticket. Properties not listed keep their values. This changes data in the customer's HubSpot account.

### Your UsefulAPI plan (4)

- `hubspot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hubspot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HubSpot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hubspot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HubSpot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hubspot_cancel_subscription`: Cancel the paid plan. Cancel every paid HubSpot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hubspot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HubSpot in Claude or ChatGPT?

Find deals by pipeline stage. Find contacts with missing data. See which companies link to contacts. Update a lifecycle or deal stage. Create a record from a new lead. See [what you can do](https://usefulapi.io/hubspot/#uses) for the details.

### Is this an official HubSpot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HubSpot. The server calls the HubSpot API with your own HubSpot access, so it sees only the data that your account can see.

### How do I connect HubSpot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HubSpot by UsefulAPI** and the URL `https://hubspot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HubSpot service key**. Then turn on **HubSpot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hubspot https://hubspot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hubspot/#connect).

### How do I connect HubSpot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HubSpot by UsefulAPI** and the URL `https://hubspot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HubSpot service key**. Then install **HubSpot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HubSpot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HubSpot service key**. See [Before you connect](https://usefulapi.io/hubspot/#setup) for where to find it.

### Do I put my HubSpot key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HubSpot service key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HubSpot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HubSpot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HubSpot.

### Can the AI change my HubSpot data?

Yes, if you approve it. 2 of the 9 HubSpot tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hubspot_usage_status` is free). They do not change the limits of the HubSpot API, which still apply. Each subscription covers this HubSpot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hubspot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hubspot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hubspot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HubSpot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hubspot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HubSpot MCP server page](https://usefulapi.io/hubspot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
