# CallHippo MCP server

> Read users, contacts and call logs; manage contacts and Do Not Call numbers in CallHippo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CallHippo).

- Server URL: https://callhippo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/callhippo/

## Connect CallHippo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CallHippo by UsefulAPI, URL https://callhippo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CallHippo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcallhippo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http callhippo https://callhippo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install callhippo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CallHippo by UsefulAPI' https://callhippo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add callhippo --url https://callhippo.usefulapi.io/mcp`, then `codex mcp login callhippo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CallHippo by UsefulAPI, URL https://callhippo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CallHippo by UsefulAPI, URL https://callhippo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://callhippo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CallHippo REST API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in CallHippo → **Integration** → **REST API**. Click **+** to create a key. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List the users in our CallHippo account and their teams.
- Show the call logs for last week, filtered to one CRM record.
- Add this new lead to our contacts with her number and email.
- Add this number to the Do Not Call list for outgoing calls.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CallHippo server only.

## Tools (19)

### Read only (8)

- `callhippo_list_users`: List users. List the users (agents) in the CallHippo account, with their email, status and team. Good first call to find a user id.
- `callhippo_get_user`: Get a user. Get one user's details by user id.
- `callhippo_list_teams`: List teams. List the teams in the account, with pagination.
- `callhippo_list_contacts`: List contacts of a user. List the contacts that belong to one user, with pagination. Optionally only those updated since a date.
- `callhippo_list_call_logs`: List call logs. List call logs (the activity feed) for a date range, with an offset (skip) and a page size (limit). Optionally filter by CRM record id or call SID. Read only. CallHippo API: POST /activityfeed (the vendor takes this read as POST).
- `callhippo_list_sms_logs`: List SMS logs. List SMS logs for a date range, with an offset (skip) and a page size (limit). Optionally filter by SMS id, sender or recipient. Read only. CallHippo API: POST /sms/logs (the vendor takes this read as POST).
- `callhippo_list_campaigns`: List campaigns. List power-dialer campaigns, with pagination and an optional campaign type filter.
- `callhippo_get_campaign`: Get a campaign. Get one power-dialer campaign by id, including its settings.

### Changes data (7)

- `callhippo_add_contact`: Add a contact. Create a contact with a phone number, first name, last name and email. Writes to the account; it creates a new record each time it runs.
- `callhippo_update_contact`: Update a contact. Replace a contact's phone number, first name, last name and email. Send all four values, the current ones included.
- `callhippo_delete_contact`: Delete a contact. DELETES a contact from CallHippo. Permanent for the contact record. Call only when the user asked to delete this exact contact; confirm must be true.
- `callhippo_add_dnc_number`: Add a number to the Do Not Call list. Add a phone number to the account's Do Not Call list, for incoming calls, outgoing calls, or both. Adding a number blocks calls to or from it.
- `callhippo_remove_dnc_number`: Remove a number from the Do Not Call list. Remove a phone number from the Do Not Call list, so calls to and from it are allowed again. Removing a number can break a customer's opt-out. Call only when the user asked for this exact number; confirm must be true.
- `callhippo_make_call`: Place a call. PLACES A REAL PHONE CALL from an agent's number to a phone number, and can link the call to a CRM record. Costs money and rings a real phone. Call only when the user asked for this exact call; confirm must be true.
- `callhippo_set_campaign_status`: Start or stop a campaign. START or STOP a power-dialer campaign. A started campaign places real calls to its contacts. Call only when the user asked for this exact change; confirm must be true.

### Your UsefulAPI plan (4)

- `callhippo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `callhippo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CallHippo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `callhippo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CallHippo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `callhippo_cancel_subscription`: Cancel the paid plan. Cancel every paid CallHippo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run callhippo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CallHippo in Claude or ChatGPT?

Review call logs for a CRM record. Check SMS logs by sender or recipient. Add or update a contact. Manage the Do Not Call list. Check power-dialer campaigns. See [what you can do](https://usefulapi.io/callhippo/#uses) for the details.

### Is this an official CallHippo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CallHippo. The server calls the CallHippo API with your own CallHippo access, so it sees only the data that your account can see.

### How do I connect CallHippo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CallHippo by UsefulAPI** and the URL `https://callhippo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CallHippo REST API key**. Then turn on **CallHippo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http callhippo https://callhippo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/callhippo/#connect).

### How do I connect CallHippo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CallHippo by UsefulAPI** and the URL `https://callhippo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CallHippo REST API key**. Then install **CallHippo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CallHippo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CallHippo REST API key**. See [Before you connect](https://usefulapi.io/callhippo/#setup) for where to find it.

### Do I put my CallHippo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CallHippo REST API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CallHippo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CallHippo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CallHippo.

### Can the AI change my CallHippo data?

Yes, if you approve it. 7 of the 15 CallHippo tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`callhippo_usage_status` is free). They do not change the limits of the CallHippo API, which still apply. Each subscription covers this CallHippo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `callhippo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `callhippo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `callhippo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CallHippo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `callhippo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CallHippo MCP server page](https://usefulapi.io/callhippo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
