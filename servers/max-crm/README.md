# Max CRM MCP server

> Read leads, notes, appointments and activity; create and update leads and add notes in Max CRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Max CRM).

- Server URL: https://max-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/max-crm/

## Connect Max CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Max CRM by UsefulAPI, URL https://max-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Max%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmax-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http max-crm https://max-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install max-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Max CRM by UsefulAPI' https://max-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add max-crm --url https://max-crm.usefulapi.io/mcp`, then `codex mcp login max-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Max CRM by UsefulAPI, URL https://max-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Max CRM by UsefulAPI, URL https://max-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://max-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Max CRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Max CRM → **Settings → Your API → Make a key**. The key starts with `mxout_` and is shown once. A full-access key can create and change leads; a read-only key works for lookups. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which leads in Max CRM have an appointment scheduled this week?
- Show the notes and recent activity for lead 4821.
- Add a new lead for Ana Lee, phone 555-014-2000, final expense.
- Move lead 4821 to follow\_up and add a note saying the client asked for a callback Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Max CRM server only.

## Tools (14)

### Read only (7)

- `maxcrm_get_account`: Get account. Show the Max CRM account behind the key: token access (full or read only), today's usage, limits and lead routing.
- `maxcrm_get_reference`: Get allowed values. List the allowed lead statuses, lead types, origins, webhook events and limits. Use it before setting a status or lead type.
- `maxcrm_list_leads`: List leads. List leads, newest first. Filter by status, source, phone or updated\_since. Page with next\_cursor.
- `maxcrm_get_lead`: Get a lead. Show one lead by id, including monthly\_premium, coverage\_amount, policy\_number and vendor when set.
- `maxcrm_list_lead_notes`: List lead notes. List the notes on a lead's phone that this account wrote, newest first (up to 50).
- `maxcrm_list_appointments`: List appointments. List appointments, newest first. Filter by first and last date (YYYY-MM-DD) or by lead. Page with next\_cursor.
- `maxcrm_list_activity`: List activity. Read the newest-first feed of status changes, notes, calls and texts for this account's leads. Page with next\_cursor.

### Changes data (3)

- `maxcrm_create_lead`: Create a lead. Add one lead to the account. Give a phone and a first or last name. A phone already on file returns DUPLICATE\_PHONE with the existing lead id. The account's own new-lead rules (drip, first messages, consent) apply.
- `maxcrm_update_lead`: Update a lead. Change some fields of one lead. Changing status goes through the same rules as the CRM and can start its automations. Fields not given stay as they are.
- `maxcrm_add_lead_note`: Add a lead note. Add one activity note to a lead's phone. The CRM keeps 25 notes per phone (NOTE\_LIMIT\_REACHED after that).

### Your UsefulAPI plan (4)

- `maxcrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `maxcrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Max CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `maxcrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Max CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `maxcrm_cancel_subscription`: Cancel the paid plan. Cancel every paid Max CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run maxcrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Max CRM in Claude or ChatGPT?

Check this week's appointments. Review a lead's history. Add a new lead. Move a lead to another status. See [what you can do](https://usefulapi.io/max-crm/#uses) for the details.

### Is this an official Max CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Max CRM. The server calls the Max CRM API with your own Max CRM access, so it sees only the data that your account can see.

### How do I connect Max CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Max CRM by UsefulAPI** and the URL `https://max-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Max CRM API key**. Then turn on **Max CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http max-crm https://max-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/max-crm/#connect).

### How do I connect Max CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Max CRM by UsefulAPI** and the URL `https://max-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Max CRM API key**. Then install **Max CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Max CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Max CRM API key**. See [Before you connect](https://usefulapi.io/max-crm/#setup) for where to find it.

### Do I put my Max CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Max CRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Max CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Max CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Max CRM.

### Can the AI change my Max CRM data?

Yes, if you approve it. 3 of the 10 Max CRM tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`maxcrm_usage_status` is free). They do not change the limits of the Max CRM API, which still apply. Each subscription covers this Max CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `maxcrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `maxcrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `maxcrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Max CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `maxcrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Max CRM MCP server page](https://usefulapi.io/max-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
