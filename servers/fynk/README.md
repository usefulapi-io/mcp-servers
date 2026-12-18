# fynk MCP server

> Read documents, parties and templates; create draft documents and archive them in fynk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by fynk).

- Server URL: https://fynk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fynk/

## Connect fynk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name fynk by UsefulAPI, URL https://fynk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=fynk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffynk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fynk https://fynk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fynk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'fynk by UsefulAPI' https://fynk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fynk --url https://fynk.usefulapi.io/mcp`, then `codex mcp login fynk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name fynk by UsefulAPI, URL https://fynk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name fynk by UsefulAPI, URL https://fynk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fynk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **fynk API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in fynk → **Account Settings → Integrations → API** (only an account Owner can create one). Give it the Template Reader and Document Reader roles for the read tools, and Document Manager for the write tools; fynk returns HTTP 403 when a role is missing. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which documents are waiting in review right now?
- List the templates we can use and create a draft NDA from the standard template.
- Who are the signatories on the supplier contract, and have they been added yet?
- Archive the expired draft from last year.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this fynk server only.

## Tools (22)

### Read only (15)

- `fynk_whoami`: Show API token details. Show the fynk API token this server uses: its name, expiry date and the account it belongs to. Use it to check the connection.
- `fynk_list_documents`: List documents. List documents in the account with their name, stage, origin and dates. Filter by name, archived state or stage.
- `fynk_get_document`: Get a document. Get one document by uuid: name, stage, signature type, sequential signing setting and dates.
- `fynk_list_document_parties`: List document parties. List the parties (companies or entities) that a document uses, with their address and scope.
- `fynk_list_document_signatories`: List document signatories. List the signatories of a document with their name, e-mail, title, signing order and status.
- `fynk_list_document_comments`: List document comments. List the comments on a document, with their resolution status.
- `fynk_list_document_dynamic_fields`: List document dynamic fields. List the dynamic fields (template placeholders with their current values) of a document.
- `fynk_list_document_metadata_values`: List document metadata values. List the metadata values set on a document (custom fields defined in the account).
- `fynk_list_document_attachments`: List document attachments. List the files attached to a document (names, sizes, uuids). The file content is not returned.
- `fynk_list_templates`: List templates. List the templates the token can see, with name, locale, published state and signature type. Use the uuid with fynk\_create\_document\_from\_template.
- `fynk_get_template`: Get a template. Get one template by uuid: name, locale, signature type, sequential signing and external signatory settings.
- `fynk_list_document_types`: List document types. List the document types defined in the account (used to classify documents).
- `fynk_list_metadata`: List metadata fields. List the metadata field definitions of the account (the custom fields that documents can carry).
- `fynk_list_tags`: List tags. List the tags of the account, with their names and ids.
- `fynk_list_teams`: List teams. List the teams of the account. Documents and templates can be assigned to a team.

### Changes data (3)

- `fynk_create_document_from_template`: Create a draft document from a template. Create a new document in the draft stage from a template, with optional name and dynamic field values. It sends no e-mail. The draft keeps the parties and signatories that the template defines. Returns the new document. fynk API: POST /documents/create-from-template with initial\_stage 'draft'.
- `fynk_archive_document`: Archive a document. Archive a document so it leaves the active lists. Archiving can also stop the notifications for that document. It is reversible with fynk\_unarchive\_document.
- `fynk_unarchive_document`: Unarchive a document. Restore an archived document to the active lists.

### Your UsefulAPI plan (4)

- `fynk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fynk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the fynk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fynk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for fynk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fynk_cancel_subscription`: Cancel the paid plan. Cancel every paid fynk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fynk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with fynk in Claude or ChatGPT?

Find documents waiting for review or signature. Check the parties and signatories of a contract. Read the fields and attachments of a document. Create a draft from a template. Archive an old draft and restore it later. See [what you can do](https://usefulapi.io/fynk/#uses) for the details.

### Is this an official fynk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by fynk. The server calls the fynk API with your own fynk access, so it sees only the data that your account can see.

### How do I connect fynk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **fynk by UsefulAPI** and the URL `https://fynk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **fynk API token**. Then turn on **fynk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fynk https://fynk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fynk/#connect).

### How do I connect fynk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **fynk by UsefulAPI** and the URL `https://fynk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **fynk API token**. Then install **fynk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted fynk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **fynk API token**. See [Before you connect](https://usefulapi.io/fynk/#setup) for where to find it.

### Do I put my fynk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **fynk API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my fynk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the fynk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in fynk.

### Can the AI change my fynk data?

Yes, if you approve it. 3 of the 18 fynk tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fynk_usage_status` is free). They do not change the limits of the fynk API, which still apply. Each subscription covers this fynk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fynk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fynk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fynk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a fynk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fynk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [fynk MCP server page](https://usefulapi.io/fynk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
