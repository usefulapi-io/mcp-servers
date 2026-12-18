# Mistral MCP server

> Manage your Mistral platform — models, files, batch jobs, agents and RAG document libraries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mistral).

- Server URL: https://mistral.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mistral/

## Connect Mistral to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mistral by UsefulAPI, URL https://mistral.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mistral%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmistral.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mistral https://mistral.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mistral@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mistral by UsefulAPI' https://mistral.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mistral --url https://mistral.usefulapi.io/mcp`, then `codex mcp login mistral`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mistral by UsefulAPI, URL https://mistral.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mistral by UsefulAPI, URL https://mistral.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mistral.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mistral API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Mistral console → **API keys** (console.mistral.ai). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which models are available on my account?
- Which batch jobs are running or finished recently?
- What files have I uploaded to my account?
- Which agents and document libraries have I created?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Mistral server only.

## Tools (19)

### Read only (12)

- `mistral_list_models`: List models. List every model available to your account — Mistral base models plus your fine-tuned models.
- `mistral_get_model`: Get a model. Retrieve details for a single model (base or fine-tuned).
- `mistral_list_files`: List files. List uploaded files belonging to your organization (fine-tune data, batch inputs/outputs, etc.).
- `mistral_get_file`: Get a file. Retrieve metadata about a specific uploaded file.
- `mistral_get_file_url`: Get a file download URL. Get a temporary signed download URL for an uploaded file.
- `mistral_list_batch_jobs`: List batch jobs. List batch inference jobs for your organization and user, with optional filters.
- `mistral_get_batch_job`: Get a batch job. Retrieve details and status for a single batch job.
- `mistral_list_agents`: List agents. List agent entities in your account, sorted by creation time.
- `mistral_get_agent`: Get an agent. Retrieve a single agent entity with its configuration.
- `mistral_list_libraries`: List document libraries. List RAG document libraries you own or that have been shared with you.
- `mistral_get_library`: Get a document library. Retrieve details about a single document library.
- `mistral_list_library_documents`: List documents in a library. List the documents uploaded to a given document library.

### Changes data (3)

- `mistral_create_agent`: Create an agent. Creates a Mistral Agent (additive configuration). Management API: POST /v1/agents. Requires model and name; instructions, tools, completion\_args, description and handoffs are optional.
- `mistral_cancel_batch_job`: Cancel a batch job. Cancels a running Mistral batch job — stops processing and further billing for that job.
- `mistral_delete_file`: Delete a file. Permanently deletes an uploaded file from Mistral. Destructive.

### Your UsefulAPI plan (4)

- `mistral_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mistral_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mistral tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mistral_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mistral (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mistral_cancel_subscription`: Cancel the paid plan. Cancel every paid Mistral subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mistral\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mistral in Claude or ChatGPT?

See which models you can use. Track your batch jobs. Cancel a running batch job. Find uploaded files or delete one. Review your agents or create one. Browse your document libraries. See [what you can do](https://usefulapi.io/mistral/#uses) for the details.

### Is this an official Mistral product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mistral. The server calls the Mistral API with your own Mistral access, so it sees only the data that your account can see.

### How do I connect Mistral to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mistral by UsefulAPI** and the URL `https://mistral.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mistral API key**. Then turn on **Mistral by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mistral https://mistral.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mistral/#connect).

### How do I connect Mistral to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mistral by UsefulAPI** and the URL `https://mistral.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mistral API key**. Then install **Mistral by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mistral MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mistral API key**. See [Before you connect](https://usefulapi.io/mistral/#setup) for where to find it.

### Do I put my Mistral key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mistral API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mistral credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mistral API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mistral.

### Can the AI change my Mistral data?

Yes, if you approve it. 3 of the 15 Mistral tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mistral_usage_status` is free). They do not change the limits of the Mistral API, which still apply. Each subscription covers this Mistral server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mistral_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mistral_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mistral_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mistral tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mistral_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mistral MCP server page](https://usefulapi.io/mistral/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
