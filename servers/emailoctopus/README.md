# EmailOctopus MCP server

> Manage lists, contacts and campaigns, and read campaign performance reports on EmailOctopus. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by EmailOctopus).

- Server URL: https://emailoctopus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/emailoctopus/

## Connect EmailOctopus to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name EmailOctopus by UsefulAPI, URL https://emailoctopus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EmailOctopus%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Femailoctopus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http emailoctopus https://emailoctopus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install emailoctopus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'EmailOctopus by UsefulAPI' https://emailoctopus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add emailoctopus --url https://emailoctopus.usefulapi.io/mcp`, then `codex mcp login emailoctopus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name EmailOctopus by UsefulAPI, URL https://emailoctopus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name EmailOctopus by UsefulAPI, URL https://emailoctopus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://emailoctopus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EmailOctopus API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in EmailOctopus → **Settings → API keys** (app.emailoctopus.com → API keys). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How did my last email campaign do for opens and clicks?
- How many subscribers are on each of my lists?
- Which links got the most clicks in my last newsletter?
- Add jane@example.com to my newsletter list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this EmailOctopus server only.

## Tools (17)

### Read only (8)

- `emailoctopus_list_lists`: List lists. List all lists in the account. Returns {data:\[...\],paging:{...}} — each list's id, name, contact counts by status, and created\_at. Paginate with `limit` (max 100) and `starting_after` (cursor from the previous page).
- `emailoctopus_get_list`: Get list. Get a single list by its id. Returns the list's full state — name, contact counts by status, and created\_at.
- `emailoctopus_list_contacts`: List contacts. List the contacts in a list. Returns {data:\[...\],paging:{...}} — each contact's id, email\_address, fields, tags, status, and created\_at. Paginate with `limit` (max 100) and `starting_after`.
- `emailoctopus_get_contact`: Get contact. Get a single contact in a list. Returns email\_address, fields, tags, status, and created\_at. `contact_id` is the MD5 hash of the lowercased email address, or the `id` returned by emailoctopus\_list\_contacts.
- `emailoctopus_list_campaigns`: List campaigns. List all campaigns in the account. Returns {data:\[...\],paging:{...}} — each campaign's id, name, status, subject, and created\_at. Paginate with `limit` (max 100) and `starting_after`.
- `emailoctopus_get_campaign`: Get campaign. Get a single campaign by its id. Returns the campaign's full state — name, status, subject, from, content, and created\_at.
- `emailoctopus_get_campaign_report`: Get campaign report. Get a campaign's aggregate performance report — sent, opened, clicked, bounced, unsubscribed, complained, and related counts.
- `emailoctopus_get_campaign_links_report`: Get campaign links report. Get a campaign's per-link click report — for each link in the campaign, the URL and its click counts.

### Changes data (5)

- `emailoctopus_create_list`: Create list. CREATES a new list — this MODIFIES live data. Provide a `name`. EmailOctopus: POST /lists. Returns the created list.
- `emailoctopus_update_list`: Update list. UPDATES an existing list by id — this MODIFIES live data. Sets the list's `name`. EmailOctopus: PUT /lists/{list\_id}. Returns the updated list.
- `emailoctopus_create_contact`: Create contact. CREATES a new contact in a list — this MODIFIES live data (adds a subscriber). `email_address` is required; optionally set `fields` (keyed by field tag), `tags`, and `status`. EmailOctopus: POST /lists/{list\_id}/contacts. Returns the created contact.
- `emailoctopus_update_contact`: Update contact. UPDATES an existing contact in a list — this MODIFIES live data. Send only the fields you want to change (email\_address, fields, tags, status). `contact_id` is the MD5 hash of the lowercased email address, or the id from list\_contacts. EmailOctopus: PUT /lists/{list\_id}/contacts/{contact\_id}. Returns the updated contact.
- `emailoctopus_delete_contact`: Delete contact. PERMANENTLY REMOVES a contact from a list — this MODIFIES live data and cannot be undone. `contact_id` is the MD5 hash of the lowercased email address, or the id from list\_contacts.

### Your UsefulAPI plan (4)

- `emailoctopus_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `emailoctopus_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the EmailOctopus tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `emailoctopus_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for EmailOctopus (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `emailoctopus_cancel_subscription`: Cancel the paid plan. Cancel every paid EmailOctopus subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run emailoctopus\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with EmailOctopus in Claude or ChatGPT?

Check how a campaign did. Find which links got the most clicks. See how many subscribers each list has. Add, update or remove a subscriber. Create or rename a list. See [what you can do](https://usefulapi.io/emailoctopus/#uses) for the details.

### Is this an official EmailOctopus product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by EmailOctopus. The server calls the EmailOctopus API with your own EmailOctopus access, so it sees only the data that your account can see.

### How do I connect EmailOctopus to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **EmailOctopus by UsefulAPI** and the URL `https://emailoctopus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **EmailOctopus API key**. Then turn on **EmailOctopus by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http emailoctopus https://emailoctopus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/emailoctopus/#connect).

### How do I connect EmailOctopus to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **EmailOctopus by UsefulAPI** and the URL `https://emailoctopus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **EmailOctopus API key**. Then install **EmailOctopus by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted EmailOctopus MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **EmailOctopus API key**. See [Before you connect](https://usefulapi.io/emailoctopus/#setup) for where to find it.

### Do I put my EmailOctopus key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EmailOctopus API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my EmailOctopus credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the EmailOctopus API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in EmailOctopus.

### Can the AI change my EmailOctopus data?

Yes, if you approve it. 5 of the 13 EmailOctopus tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`emailoctopus_usage_status` is free). They do not change the limits of the EmailOctopus API, which still apply. Each subscription covers this EmailOctopus server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `emailoctopus_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `emailoctopus_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `emailoctopus_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a EmailOctopus tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `emailoctopus_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [EmailOctopus MCP server page](https://usefulapi.io/emailoctopus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
