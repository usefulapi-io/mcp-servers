# EngageBay MCP server

> Read contacts, deals, tasks and tickets; create or update contacts, and add notes in EngageBay. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by EngageBay).

- Server URL: https://engagebay.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/engagebay/

## Connect EngageBay to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name EngageBay by UsefulAPI, URL https://engagebay.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EngageBay%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fengagebay.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http engagebay https://engagebay.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install engagebay@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'EngageBay by UsefulAPI' https://engagebay.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add engagebay --url https://engagebay.usefulapi.io/mcp`, then `codex mcp login engagebay`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name EngageBay by UsefulAPI, URL https://engagebay.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name EngageBay by UsefulAPI, URL https://engagebay.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://engagebay.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EngageBay REST API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in EngageBay → **Account Admin Settings → API → REST API Key**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which deals are in the sales track, and what is the total value of the open ones?
- Find the contact with the email address anna@example.com and show her notes.
- List tasks that are not started yet, newest first.
- Add a note to deal 1234 that says the proposal was sent today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this EngageBay server only.

## Tools (29)

### Read only (22)

- `engagebay_list_contacts`: List contacts. List contacts (subscribers) with their properties, tags and score. Returns items and next\_cursor; pass next\_cursor back to get the next page.
- `engagebay_get_contact`: Get a contact. Get one contact by its id.
- `engagebay_get_contact_by_email`: Get a contact by email. Get one contact by its email address.
- `engagebay_list_contact_tags`: List a contact's tags. List the tags on one contact.
- `engagebay_list_contact_notes`: List a contact's notes. List the notes on one contact.
- `engagebay_search`: Search contacts, companies or deals. Search one record type by text.
- `engagebay_list_companies`: List companies. List companies. Returns items and next\_cursor.
- `engagebay_get_company`: Get a company. Get one company by its id.
- `engagebay_list_deals`: List deals. List deals. The vendor docs state creation-time order; sort\_key sets the order explicitly. track\_id limits the list to one deal track (see engagebay\_list\_tracks). Returns items and next\_cursor.
- `engagebay_get_deal`: Get a deal. Get one deal by its id.
- `engagebay_list_tracks`: List deal tracks. List the deal tracks (pipelines) of the account, for use with engagebay\_list\_deals.
- `engagebay_list_tasks`: List tasks. List tasks. task\_status and task\_type filter the list (sent as taskStatus and taskType; the docs show not\_started and ALL). Returns items and next\_cursor.
- `engagebay_get_task`: Get a task. Get one task by its id.
- `engagebay_list_events`: List calendar events. List calendar events in a time window. start\_time and end\_time are epoch milliseconds.
- `engagebay_list_tickets`: List tickets. List help-desk tickets. Returns items and next\_cursor.
- `engagebay_get_ticket`: Get a ticket. Get one help-desk ticket by its id.
- `engagebay_list_products`: List products. List products in the catalogue. Returns items and next\_cursor.
- `engagebay_list_tags`: List tags. List all tags in the account.
- `engagebay_list_contact_lists`: List contact lists. List the contact lists (static segments) of the account.
- `engagebay_list_owners`: List owners. List the users (owners) of the account, who can own contacts, companies and deals.
- `engagebay_list_custom_fields`: List custom fields. List the custom fields of one record type.
- `engagebay_get_user_profile`: Get the API key owner's profile. Get the profile of the user that owns the REST API key.

### Changes data (3)

- `engagebay_create_contact`: Create a contact. Create a contact with name, email, phone, custom fields, tags and score. Creates a new record each call.
- `engagebay_update_contact`: Update contact properties. Update or add properties of one contact (partial update). Cannot delete properties, and cannot change tags or lead score.
- `engagebay_create_note`: Create a note. Add a note to a contact, company or deal. parent\_id is the id of that record.

### Your UsefulAPI plan (4)

- `engagebay_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `engagebay_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the EngageBay tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `engagebay_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for EngageBay (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `engagebay_cancel_subscription`: Cancel the paid plan. Cancel every paid EngageBay subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run engagebay\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with EngageBay in Claude or ChatGPT?

Review the open deals in one sales track. Find a contact and read the history before a reply. Check tasks that are not started and open tickets. Add a call summary as a note on a deal. Add a new lead as a contact. See [what you can do](https://usefulapi.io/engagebay/#uses) for the details.

### Is this an official EngageBay product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by EngageBay. The server calls the EngageBay API with your own EngageBay access, so it sees only the data that your account can see.

### How do I connect EngageBay to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **EngageBay by UsefulAPI** and the URL `https://engagebay.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **EngageBay REST API Key**. Then turn on **EngageBay by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http engagebay https://engagebay.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/engagebay/#connect).

### How do I connect EngageBay to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **EngageBay by UsefulAPI** and the URL `https://engagebay.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **EngageBay REST API Key**. Then install **EngageBay by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted EngageBay MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **EngageBay REST API Key**. See [Before you connect](https://usefulapi.io/engagebay/#setup) for where to find it.

### Do I put my EngageBay key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EngageBay REST API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my EngageBay credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the EngageBay API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in EngageBay.

### Can the AI change my EngageBay data?

Yes, if you approve it. 3 of the 25 EngageBay tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`engagebay_usage_status` is free). They do not change the limits of the EngageBay API, which still apply. Each subscription covers this EngageBay server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `engagebay_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `engagebay_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `engagebay_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a EngageBay tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `engagebay_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [EngageBay MCP server page](https://usefulapi.io/engagebay/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
