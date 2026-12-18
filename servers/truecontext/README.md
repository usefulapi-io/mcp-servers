# TrueContext MCP server

> Read FormSpaces, forms, submissions and data sources, and fetch data sources in TrueContext. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TrueContext).

- Server URL: https://truecontext.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/truecontext/

## Connect TrueContext to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TrueContext by UsefulAPI, URL https://truecontext.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TrueContext%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftruecontext.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http truecontext https://truecontext.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install truecontext@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TrueContext by UsefulAPI' https://truecontext.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add truecontext --url https://truecontext.usefulapi.io/mcp`, then `codex mcp login truecontext`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TrueContext by UsefulAPI, URL https://truecontext.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TrueContext by UsefulAPI, URL https://truecontext.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://truecontext.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Key ID** and **API Key Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An admin creates the key in TrueContext under **Users & Groups → API Keys**. API keys need the Intelligent or Elite plan. A read-only key can read data but cannot change it. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which forms were submitted in the last 7 days, and who sent them?
- List the FormSpaces in our account and the forms in each one.
- Show the incomplete form submissions that are waiting for a reassignment.
- Fetch the newest data for our parts lookup data source now.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TrueContext server only.

## Tools (19)

### Read only (14)

- `truecontext_list_formspaces`: List FormSpaces. List the FormSpaces (work areas) in your TrueContext account. FormSpace ids go into the other tools. Uses GET /api/1.1/formspaces.
- `truecontext_get_formspace`: Get a FormSpace. Get the details of one FormSpace. Uses GET /api/1.1/formspaces/{formSpaceId}.
- `truecontext_list_forms`: List forms. List the forms in one FormSpace. Uses GET /api/1.1/formspaces/{formSpaceId}/forms.
- `truecontext_get_form`: Get a form. Get the details of one form in a FormSpace. Uses GET /api/1.1/formspaces/{formSpaceId}/forms/{formId}.
- `truecontext_list_form_versions`: List form versions. List the versions (iterations) of one form. Uses GET /api/1.1/formspaces/{formSpaceId}/forms/{formId}/iterations.
- `truecontext_get_form_version`: Get a form version. Get the details of one form version. Uses GET /api/1.1/formspaces/{formSpaceId}/forms/{formId}/iterations/{formVersionId}.
- `truecontext_list_submissions`: List form submissions. List dispatched and submitted forms (form submissions). Filter by name, FormSpace, form, version, group, user or state. Dates use the ftime field with stime and etime. Uses GET /api/1.1/data.
- `truecontext_get_submission`: Get a form submission. Get the details of one form submission. Uses GET /api/1.1/data/{dataId}.
- `truecontext_list_data_sources`: List data sources. List the data sources (lookups) in one FormSpace. Uses GET /api/1.1/formspaces/{formSpaceId}/sources.
- `truecontext_get_data_source`: Get a data source. Get the details of one data source. Uses GET /api/1.1/formspaces/{formSpaceId}/sources/{sourceId}.
- `truecontext_list_destinations`: List data destinations. List the data destinations in one FormSpace (where submitted data is sent). Uses GET /api/1.1/formspaces/{formSpaceId}/destinations.
- `truecontext_list_resources`: List resources. List the resources (documents and images for field users) in one FormSpace. Uses GET /api/1.1/formspaces/{formSpaceId}/resources.
- `truecontext_list_groups`: List groups. List the user groups in your TrueContext account. Uses GET /api/1.1/groups.
- `truecontext_list_users`: List users. List the user accounts in your TrueContext account. Uses GET /api/1.1/users.

### Changes data (1)

- `truecontext_fetch_data_source`: Fetch a data source now. Ask TrueContext to fetch fresh data for a dynamic data source now, which updates that source. Not for manual upload or user-list sources. Read-only keys cannot use it. Each call runs a new fetch. Uses POST /api/1.1/formspaces/{formSpaceId}/sources/{sourceId}/fetch.

### Your UsefulAPI plan (4)

- `truecontext_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `truecontext_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TrueContext tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `truecontext_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TrueContext (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `truecontext_cancel_subscription`: Cancel the paid plan. Cancel every paid TrueContext subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run truecontext\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TrueContext in Claude or ChatGPT?

Review recent form submissions. Browse the forms in a FormSpace. Check the data sources behind the forms. Fetch fresh data for a lookup source. Check where submitted data goes. See [what you can do](https://usefulapi.io/truecontext/#uses) for the details.

### Is this an official TrueContext product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TrueContext. The server calls the TrueContext API with your own TrueContext access, so it sees only the data that your account can see.

### How do I connect TrueContext to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TrueContext by UsefulAPI** and the URL `https://truecontext.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API Key ID** and **API Key Secret**. Then turn on **TrueContext by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http truecontext https://truecontext.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/truecontext/#connect).

### How do I connect TrueContext to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TrueContext by UsefulAPI** and the URL `https://truecontext.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API Key ID** and **API Key Secret**. Then install **TrueContext by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TrueContext MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API Key ID** and **API Key Secret**. See [Before you connect](https://usefulapi.io/truecontext/#setup) for where to find them.

### Do I put my TrueContext key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Key ID** and **API Key Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TrueContext credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TrueContext API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TrueContext.

### Can the AI change my TrueContext data?

Yes, if you approve it. 1 of the 15 TrueContext tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`truecontext_usage_status` is free). They do not change the limits of the TrueContext API, which still apply. Each subscription covers this TrueContext server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `truecontext_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `truecontext_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `truecontext_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TrueContext tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `truecontext_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TrueContext MCP server page](https://usefulapi.io/truecontext/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
