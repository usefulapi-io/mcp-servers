# Rossum MCP server

> Read queues, annotations, extracted data and blockers; start and confirm annotations in Rossum. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rossum).

- Server URL: https://rossum.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rossum/

## Connect Rossum to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rossum by UsefulAPI, URL https://rossum.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rossum%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frossum.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rossum https://rossum.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rossum@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rossum by UsefulAPI' https://rossum.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rossum --url https://rossum.usefulapi.io/mcp`, then `codex mcp login rossum`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rossum by UsefulAPI, URL https://rossum.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rossum by UsefulAPI, URL https://rossum.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rossum.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rossum tenant**, **Rossum login e-mail** and **Rossum password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The tenant is the part before **.rossum.app** in your Rossum address, for example east-west-trading. Rossum issues the API key for this login; the key lasts about 162 hours, and the server signs in again when it expires. Your password is stored encrypted in your connection and used only to sign in to Rossum on your behalf. Prefer a dedicated Rossum user with only the access you need. Tools can read data and start or confirm annotations. Tool results, including extracted document data, go to your AI assistant. [Rossum API guide](https://elis.rossum.ai/api/docs/openapi/guides/getting-started/).

## Example requests

- Which documents are waiting for review in our invoice queue?
- Show the extracted invoice number and total for annotation 4821.
- What is blocking automation on the purchase order queue?
- Confirm the annotation I reviewed for the Acme invoice.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rossum server only.

## Tools (22)

### Read only (16)

- `rossum_get_current_user`: Get the signed-in user. The Rossum user this connection signs in as, with its organization and roles.
- `rossum_list_organizations`: List organizations. List the organizations the user can see (usually one).
- `rossum_list_workspaces`: List workspaces. List workspaces: the groups that hold queues.
- `rossum_list_queues`: List queues. List queues, where documents wait for extraction and review. Each queue names its workspace, schema and inbox.
- `rossum_get_queue`: Get a queue. Get one queue by id, with its schema, inbox, workspace and automation level.
- `rossum_list_schemas`: List schemas. List extraction schemas (the fields Rossum captures).
- `rossum_get_schema`: Get a schema. Get one extraction schema by id, with its fields and datapoint definitions.
- `rossum_list_inboxes`: List inboxes. List inboxes: the e-mail addresses that send documents into queues.
- `rossum_list_users`: List users. List users in the organization, with active state and last login.
- `rossum_list_annotations`: List annotations. List annotations (one processed document in a queue) with status, queue and modification times. Filter by queue and status, e.g. status to\_review.
- `rossum_get_annotation`: Get an annotation. Get one annotation by id: status, queue, document, assignee and timestamps.
- `rossum_get_annotation_content`: Get extracted data. Get the extracted data of one annotation: each field with its value, confidence and position.
- `rossum_search_annotations`: Search annotations. Search annotations with a MongoDB-style query object (for example {"status": "to\_review"}) or a query\_string. Search results can lag a few seconds behind changes. Rossum API: POST /api/v1/annotations/search (read only).
- `rossum_list_documents`: List documents. List uploaded documents with creation time, original file name and attachment status.
- `rossum_get_document`: Get a document. Get one document by id: file name, page count, creation time and attachment status.
- `rossum_list_automation_blockers`: List automation blockers. List the reasons documents were not processed automatically (for example a missing field or a validation rule). Filter by annotation id.

### Changes data (2)

- `rossum_start_annotation`: Start validation of an annotation. Start validating an annotation: it is assigned to this user and opens for review. Changes the annotation status to reviewing.
- `rossum_confirm_annotation`: Confirm an annotation. Confirm the validated data of an annotation. Confirmed annotations can be exported and trigger the queue's hooks and workflows.

### Your UsefulAPI plan (4)

- `rossum_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rossum_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rossum tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rossum_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rossum (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rossum_cancel_subscription`: Cancel the paid plan. Cancel every paid Rossum subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rossum\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rossum in Claude or ChatGPT?

See which documents wait for review. Read the extracted fields of a document. Find why a document skipped automation. Search annotations with a query. Start and confirm a reviewed annotation. See [what you can do](https://usefulapi.io/rossum/#uses) for the details.

### Is this an official Rossum product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rossum. The server calls the Rossum API with your own Rossum access, so it sees only the data that your account can see.

### How do I connect Rossum to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rossum by UsefulAPI** and the URL `https://rossum.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rossum tenant**, **Rossum login e-mail** and **Rossum password**. Then turn on **Rossum by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rossum https://rossum.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rossum/#connect).

### How do I connect Rossum to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rossum by UsefulAPI** and the URL `https://rossum.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rossum tenant**, **Rossum login e-mail** and **Rossum password**. Then install **Rossum by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rossum MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rossum tenant**, **Rossum login e-mail** and **Rossum password**. See [Before you connect](https://usefulapi.io/rossum/#setup) for where to find them.

### Do I put my Rossum key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rossum tenant**, **Rossum login e-mail** and **Rossum password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rossum credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rossum API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rossum.

### Can the AI change my Rossum data?

Yes, if you approve it. 2 of the 18 Rossum tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rossum_usage_status` is free). They do not change the limits of the Rossum API, which still apply. Each subscription covers this Rossum server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rossum_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rossum_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rossum_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rossum tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rossum_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rossum MCP server page](https://usefulapi.io/rossum/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
