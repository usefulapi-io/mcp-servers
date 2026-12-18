# Pocketlaw MCP server

> Read documents, templates and folders; create and update documents in Pocketlaw. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pocketlaw).

- Server URL: https://pocketlaw.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pocketlaw/

## Connect Pocketlaw to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pocketlaw by UsefulAPI, URL https://pocketlaw.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pocketlaw%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpocketlaw.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pocketlaw https://pocketlaw.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pocketlaw@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pocketlaw by UsefulAPI' https://pocketlaw.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pocketlaw --url https://pocketlaw.usefulapi.io/mcp`, then `codex mcp login pocketlaw`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pocketlaw by UsefulAPI, URL https://pocketlaw.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pocketlaw by UsefulAPI, URL https://pocketlaw.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pocketlaw.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pocketlaw client ID** and **Pocketlaw client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Pocketlaw, go to **Settings → Account → API Keys**, choose **Create key**, and copy both values. The client secret is shown only once. The key gives access to the documents, templates and folders of your Pocketlaw account; keep it private.

## Example requests

- Which contracts in Pocketlaw are waiting for a signature?
- List the templates we can use for a new supplier agreement.
- Create a draft NDA from our standard template for Acme Ltd.
- Show the folders under our customer contracts folder.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Pocketlaw server only.

## Tools (15)

### Read only (9)

- `pocketlaw_list_documents`: List documents. List documents with their name, status, template, sign status and metadata. Read only.
- `pocketlaw_search_documents`: Search documents. List documents whose external metadata matches a filter, for example an id from your own system. Read only.
- `pocketlaw_get_document`: Get a document. Get one document by id, with its field values, attachments and sign request. Read only.
- `pocketlaw_list_templates`: List templates. List contract templates with their categories and locales. Use a template id with pocketlaw\_create\_document. Read only.
- `pocketlaw_get_template`: Get a template. Get one template by id, with its fields, field rules and conditional logic. Read only.
- `pocketlaw_list_folders`: List folders. List document folders with their parent ids. Read only.
- `pocketlaw_search_folders`: Search folders. List folders matching a parent id or a name. Read only.
- `pocketlaw_list_users`: List users. List the users of the Pocketlaw account (id, name, e-mail). Read only.
- `pocketlaw_list_sign_providers`: List signing providers. List the e-signature providers the account can use for sign requests. Read only.

### Changes data (2)

- `pocketlaw_create_document`: Create a document from a template. Create a new document from a template, with its field values. Creates a record only: nothing is sent for signature. Get the template id and its field ids first (pocketlaw\_get\_template).
- `pocketlaw_update_document`: Update a document. Change a document's name, field values or external metadata. Only the fields you pass change. Does not send the document for signature.

### Your UsefulAPI plan (4)

- `pocketlaw_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pocketlaw_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pocketlaw tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pocketlaw_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pocketlaw (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pocketlaw_cancel_subscription`: Cancel the paid plan. Cancel every paid Pocketlaw subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pocketlaw\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pocketlaw in Claude or ChatGPT?

Find contracts and their signing status. Browse templates before drafting. Create a draft from a template. Update the fields of a document. Browse the folders of the account. See [what you can do](https://usefulapi.io/pocketlaw/#uses) for the details.

### Is this an official Pocketlaw product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pocketlaw. The server calls the Pocketlaw API with your own Pocketlaw access, so it sees only the data that your account can see.

### How do I connect Pocketlaw to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pocketlaw by UsefulAPI** and the URL `https://pocketlaw.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Pocketlaw client ID** and **Pocketlaw client secret**. Then turn on **Pocketlaw by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pocketlaw https://pocketlaw.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pocketlaw/#connect).

### How do I connect Pocketlaw to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pocketlaw by UsefulAPI** and the URL `https://pocketlaw.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Pocketlaw client ID** and **Pocketlaw client secret**. Then install **Pocketlaw by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pocketlaw MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Pocketlaw client ID** and **Pocketlaw client secret**. See [Before you connect](https://usefulapi.io/pocketlaw/#setup) for where to find them.

### Do I put my Pocketlaw key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pocketlaw client ID** and **Pocketlaw client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pocketlaw credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pocketlaw API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pocketlaw.

### Can the AI change my Pocketlaw data?

Yes, if you approve it. 2 of the 11 Pocketlaw tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pocketlaw_usage_status` is free). They do not change the limits of the Pocketlaw API, which still apply. Each subscription covers this Pocketlaw server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pocketlaw_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pocketlaw_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pocketlaw_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pocketlaw tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pocketlaw_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pocketlaw MCP server page](https://usefulapi.io/pocketlaw/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
