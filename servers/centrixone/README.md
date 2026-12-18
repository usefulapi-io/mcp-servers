# CentrixOne MCP server

> Read contacts, lists, users and opportunities; add or edit contacts in CentrixOne. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CentrixOne).

- Server URL: https://centrixone.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/centrixone/

## Connect CentrixOne to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CentrixOne by UsefulAPI, URL https://centrixone.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CentrixOne%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcentrixone.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http centrixone https://centrixone.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install centrixone@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CentrixOne by UsefulAPI' https://centrixone.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add centrixone --url https://centrixone.usefulapi.io/mcp`, then `codex mcp login centrixone`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CentrixOne by UsefulAPI, URL https://centrixone.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CentrixOne by UsefulAPI, URL https://centrixone.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://centrixone.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CentrixOne account number** and **CentrixOne API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Ask CentrixOne support (support@centrix.one) for your account number and API key. They issue the key after they check your use case. Your key is used only to call the CentrixOne API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the CentrixOne contacts in list 999 whose company contains Acme.
- Which CentrixOne users own the opportunities in list 999?
- Add a contact with the company name Acme and put them in list 999.
- List the revenue types at the first sub-level.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CentrixOne server only.

## Tools (10)

### Read only (5)

- `centrixone_list_contacts`: List contacts. List CentrixOne contacts with their list memberships (the ContactScript table). Use basic\_filter for a contact, an external id or a list; add one filter\_field condition to narrow further. Endpoint: GET Contacts-\<account\>-\<apiKey\>-\<basic\>.awp.
- `centrixone_list_contact_lists`: List contact lists. List the contact lists of the account (CentrixOne calls them scripts). Use the list ids in centrixone\_list\_contacts and centrixone\_upsert\_contact. Endpoint: GET Scripts-\<account\>-\<apiKey\>.awp.
- `centrixone_list_users`: List users. List the CentrixOne users (sales representatives) of the account. Use them to find who owns a contact or an opportunity. Endpoint: GET Users-\<account\>-\<apiKey\>-all.awp.
- `centrixone_list_opportunities`: List opportunities. List sales opportunities with their stage and value. basic\_filter selects the list (for example "S999") or "all" (default). Endpoint: GET Opportunities-\<account\>-\<apiKey\>-\<basic\>.awp.
- `centrixone_list_revenue_types`: List revenue types. List the revenue types of the account at one level: 1 = RevenueTypes, 2 = RevenueTypesSub1, 3 = RevenueTypesSub2. Endpoint: GET RevenueTypes\[Sub1|Sub2\]-\<account\>-\<apiKey\>-all.awp.

### Changes data (1)

- `centrixone_upsert_contact`: Add or edit a contact. Create a contact, or edit one, in CentrixOne. Pass contact\_id to edit a known contact, or external\_id to match your own id; with neither, a new contact is created. Fields you omit keep their value; an empty string clears a field. list\_id adds the contact to a list. Endpoint: POST Contacts-\<account\>-\<apiKey\>-C.awp.

### Your UsefulAPI plan (4)

- `centrixone_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `centrixone_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CentrixOne tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `centrixone_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CentrixOne (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `centrixone_cancel_subscription`: Cancel the paid plan. Cancel every paid CentrixOne subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run centrixone\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CentrixOne in Claude or ChatGPT?

Find contacts in a list. Review opportunities and their owners. Read the revenue types. Add a contact or edit one. See [what you can do](https://usefulapi.io/centrixone/#uses) for the details.

### Is this an official CentrixOne product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CentrixOne. The server calls the CentrixOne API with your own CentrixOne access, so it sees only the data that your account can see.

### How do I connect CentrixOne to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CentrixOne by UsefulAPI** and the URL `https://centrixone.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CentrixOne account number** and **CentrixOne API key**. Then turn on **CentrixOne by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http centrixone https://centrixone.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/centrixone/#connect).

### How do I connect CentrixOne to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CentrixOne by UsefulAPI** and the URL `https://centrixone.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CentrixOne account number** and **CentrixOne API key**. Then install **CentrixOne by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CentrixOne MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CentrixOne account number** and **CentrixOne API key**. See [Before you connect](https://usefulapi.io/centrixone/#setup) for where to find them.

### Do I put my CentrixOne key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CentrixOne account number** and **CentrixOne API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CentrixOne credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CentrixOne API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CentrixOne.

### Can the AI change my CentrixOne data?

Yes, if you approve it. 1 of the 6 CentrixOne tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`centrixone_usage_status` is free). They do not change the limits of the CentrixOne API, which still apply. Each subscription covers this CentrixOne server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `centrixone_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `centrixone_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `centrixone_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CentrixOne tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `centrixone_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CentrixOne MCP server page](https://usefulapi.io/centrixone/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
