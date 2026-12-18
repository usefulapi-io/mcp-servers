# Affinda MCP server

> Read documents, extracted data, document types and credit usage in Affinda. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Affinda).

- Server URL: https://affinda.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/affinda/

## Connect Affinda to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Affinda by UsefulAPI, URL https://affinda.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Affinda%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faffinda.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http affinda https://affinda.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install affinda@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Affinda by UsefulAPI' https://affinda.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add affinda --url https://affinda.usefulapi.io/mcp`, then `codex mcp login affinda`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Affinda by UsefulAPI, URL https://affinda.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Affinda by UsefulAPI, URL https://affinda.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://affinda.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Affinda region** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the Affinda web app open **Settings → API Keys** and copy a key. A key works only on the region where it was generated. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which documents in our resume workspace failed processing this week?
- List the document types in our organization and show the fields of the invoice one.
- Show the extracted data for document 'INV-2026-0412'.
- How many pages did we use in each workspace this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Affinda server only.

## Tools (14)

### Read only (10)

- `affinda_list_organizations`: List organizations. List the organizations this API key can reach, with their identifiers. Call this first: most other tools need an organization identifier.
- `affinda_list_workspaces`: List workspaces. List the workspaces in an organization. A workspace groups documents, permissions and webhook settings.
- `affinda_get_workspace`: Get workspace. Get one workspace by its identifier.
- `affinda_get_workspace_usage`: Get workspace usage. Get the monthly credits used by one workspace over a range of months (YYYY-MM).
- `affinda_list_document_types`: List document types. List the document types (extraction models such as invoice, resume or passport) in an organization, optionally for one workspace.
- `affinda_get_document_type`: Get document type. Get one document type by its identifier: its name, workspace and extraction settings.
- `affinda_get_document_type_json_schema`: Get document type JSON schema. Get the JSON schema of the fields one document type extracts, so you know which keys to expect in document data.
- `affinda_list_documents`: List documents. List documents with their processing state. Filter by workspace, collection, tag IDs or text. Returns { count, next, previous, results }.
- `affinda_get_document`: Get document. Get one document by its identifier: its extracted data, extractor, metadata, warnings and any error. To find a document by your own custom identifier, use affinda\_list\_documents with custom\_identifier.
- `affinda_get_usage`: Get usage. Get the daily credits used by an organization over a date range (YYYY-MM-DD). Needs an admin or owner key. Optional workspace and document\_type filters: give both to scope to one pair.

### Your UsefulAPI plan (4)

- `affinda_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `affinda_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Affinda tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `affinda_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Affinda (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `affinda_cancel_subscription`: Cancel the paid plan. Cancel every paid Affinda subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run affinda\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Affinda in Claude or ChatGPT?

Find documents and check their processing state. Read the fields a document type extracts. Track monthly credits per workspace. Review daily credit use for the organization. See [what you can do](https://usefulapi.io/affinda/#uses) for the details.

### Is this an official Affinda product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Affinda. The server calls the Affinda API with your own Affinda access, so it sees only the data that your account can see.

### How do I connect Affinda to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Affinda by UsefulAPI** and the URL `https://affinda.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Affinda region** and **API key**. Then turn on **Affinda by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http affinda https://affinda.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/affinda/#connect).

### How do I connect Affinda to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Affinda by UsefulAPI** and the URL `https://affinda.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Affinda region** and **API key**. Then install **Affinda by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Affinda MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Affinda region** and **API key**. See [Before you connect](https://usefulapi.io/affinda/#setup) for where to find them.

### Do I put my Affinda key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Affinda region** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Affinda credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Affinda API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Affinda.

### Can the AI change my Affinda data?

All 10 Affinda tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`affinda_usage_status` is free). They do not change the limits of the Affinda API, which still apply. Each subscription covers this Affinda server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `affinda_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `affinda_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `affinda_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Affinda tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `affinda_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Affinda MCP server page](https://usefulapi.io/affinda/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
