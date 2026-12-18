# GetResponse MCP server

> Manage GetResponse contacts, campaigns, newsletters and autoresponders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GetResponse).

- Server URL: https://getresponse.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/getresponse/

## Connect GetResponse to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GetResponse by UsefulAPI, URL https://getresponse.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GetResponse%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgetresponse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http getresponse https://getresponse.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install getresponse@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GetResponse by UsefulAPI' https://getresponse.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add getresponse --url https://getresponse.usefulapi.io/mcp`, then `codex mcp login getresponse`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GetResponse by UsefulAPI, URL https://getresponse.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GetResponse by UsefulAPI, URL https://getresponse.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://getresponse.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GetResponse API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in GetResponse → **Settings → API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me all my mailing lists and when each one was created.
- Show me the newsletters I sent recently and their status.
- Look up the contact jane.smith@example.com and tell me which lists and tags she has.
- Which automated drip emails do I have running on my lists?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this GetResponse server only.

## Tools (18)

### Read only (11)

- `getresponse_get_account`: Get account. Get the authenticated GetResponse account profile (id, email, name, company, plan, timezone, etc.).
- `getresponse_list_campaigns`: List campaigns (lists). List the account's campaigns — GetResponse's name for mailing lists a contact can subscribe to. Paginated. Optional name filter and sort.
- `getresponse_get_campaign`: Get campaign (list). Get a single campaign (mailing list) by id, including subscription confirmation settings.
- `getresponse_list_contacts`: List contacts. List/search contacts across the account. Paginated, with optional email/name/campaign filters, sort, and a fields selector.
- `getresponse_get_contact`: Get contact. Get a single contact by id, including campaign membership, tags, custom field values and engagement scoring.
- `getresponse_list_newsletters`: List newsletters. List newsletters (one-off email broadcasts). Paginated, with optional subject filter and sort.
- `getresponse_get_newsletter`: Get newsletter. Get a single newsletter (email broadcast) by id, including its status and send settings.
- `getresponse_list_autoresponders`: List autoresponders. List autoresponders (drip/cycle emails sent automatically on a schedule after subscription). Paginated.
- `getresponse_list_tags`: List tags. List the account's tags (labels applied to contacts for segmentation).
- `getresponse_list_custom_fields`: List custom fields. List the account's custom field definitions (custom contact attributes) — id, name, type and values.
- `getresponse_list_from_fields`: List from-fields. List the account's verified 'from' fields (sender name/email addresses usable when sending).

### Changes data (3)

- `getresponse_create_contact`: Create contact. Add a contact to a campaign (mailing list). GetResponse processes this asynchronously and returns HTTP 202 (queued) with no body — the contact appears in the list within a few minutes.
- `getresponse_update_contact`: Update contact. Update an existing contact's mutable fields (name, tags, custom field values). Only the fields you supply are changed.
- `getresponse_delete_contact`: Delete contact. Delete (remove) a contact from the account. This unsubscribes them and deletes their data.

### Your UsefulAPI plan (4)

- `getresponse_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `getresponse_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GetResponse tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `getresponse_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GetResponse (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `getresponse_cancel_subscription`: Cancel the paid plan. Cancel every paid GetResponse subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run getresponse\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GetResponse in Claude or ChatGPT?

Look up a contact and see lists, tags and fields. Review mailing lists and their settings. Check recent newsletters and their status. Audit autoresponders, tags, custom fields and senders. Add, update or remove contacts. See [what you can do](https://usefulapi.io/getresponse/#uses) for the details.

### Is this an official GetResponse product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GetResponse. The server calls the GetResponse API with your own GetResponse access, so it sees only the data that your account can see.

### How do I connect GetResponse to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GetResponse by UsefulAPI** and the URL `https://getresponse.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GetResponse API key**. Then turn on **GetResponse by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http getresponse https://getresponse.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/getresponse/#connect).

### How do I connect GetResponse to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GetResponse by UsefulAPI** and the URL `https://getresponse.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GetResponse API key**. Then install **GetResponse by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GetResponse MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GetResponse API key**. See [Before you connect](https://usefulapi.io/getresponse/#setup) for where to find it.

### Do I put my GetResponse key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GetResponse API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GetResponse credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GetResponse API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GetResponse.

### Can the AI change my GetResponse data?

Yes, if you approve it. 3 of the 14 GetResponse tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`getresponse_usage_status` is free). They do not change the limits of the GetResponse API, which still apply. Each subscription covers this GetResponse server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `getresponse_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `getresponse_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `getresponse_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GetResponse tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `getresponse_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GetResponse MCP server page](https://usefulapi.io/getresponse/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
