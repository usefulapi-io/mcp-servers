# Groq MCP server

> Run chat completions, manage batch jobs and files, and list models in Groq. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Groq).

- Server URL: https://groq.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/groq/

## Connect Groq to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Groq by UsefulAPI, URL https://groq.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Groq%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgroq.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http groq https://groq.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install groq@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Groq by UsefulAPI' https://groq.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add groq --url https://groq.usefulapi.io/mcp`, then `codex mcp login groq`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Groq by UsefulAPI, URL https://groq.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Groq by UsefulAPI, URL https://groq.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://groq.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Groq API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key at **console.groq.com → API Keys**. Your key is used only to call the Groq API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which models can my Groq account use right now?
- Answer this question with llama-3.3-70b-versatile and keep the reply under 100 tokens.
- List my batch jobs and show the status of the most recent one.
- Read the output file of my finished batch and summarize the failed requests.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Groq server only.

## Tools (14)

### Read only (6)

- `groq_list_models`: List models. List the models available to this Groq account, with their ids, owners, context window and status. Use the id in groq\_create\_chat\_completion.
- `groq_list_batches`: List batches. List the batch jobs of this organization, with status and request counts.
- `groq_get_batch`: Get a batch. Get one batch job by id: status, endpoint, input and output file ids, and timestamps.
- `groq_list_files`: List files. List the files uploaded to this organization (batch inputs and batch outputs).
- `groq_get_file`: Get a file. Get the metadata of one file by id: name, purpose, size and creation time.
- `groq_get_file_content`: Get file content. Read the text of one file, for example a batch output in JSONL. Returns at most 200000 characters and says when it cut the text.

### Changes data (4)

- `groq_create_chat_completion`: Create a chat completion. Run one chat completion on a Groq model and return the reply with token usage. This call is billed to the Groq account (tokens). Non-streaming only.
- `groq_create_batch`: Create a batch. Start a batch job from a JSONL input file already uploaded with purpose 'batch'. The job runs asynchronously and is billed to the Groq account.
- `groq_cancel_batch`: Cancel a batch. Cancel a batch job that has not finished. Requests already completed stay in the output file.
- `groq_delete_file`: Delete a file. Delete one uploaded file permanently. A batch that still needs this input file can fail.

### Your UsefulAPI plan (4)

- `groq_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `groq_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Groq tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `groq_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Groq (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `groq_cancel_subscription`: Cancel the paid plan. Cancel every paid Groq subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run groq\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Groq in Claude or ChatGPT?

Pick a model and run a chat completion. Check the status of a batch job. Summarize the failed requests of a finished batch. Start a batch job from an uploaded file. Cancel a batch job or delete an old file. See [what you can do](https://usefulapi.io/groq/#uses) for the details.

### Is this an official Groq product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Groq. The server calls the Groq API with your own Groq access, so it sees only the data that your account can see.

### How do I connect Groq to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Groq by UsefulAPI** and the URL `https://groq.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Groq API key**. Then turn on **Groq by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http groq https://groq.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/groq/#connect).

### How do I connect Groq to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Groq by UsefulAPI** and the URL `https://groq.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Groq API key**. Then install **Groq by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Groq MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Groq API key**. See [Before you connect](https://usefulapi.io/groq/#setup) for where to find it.

### Do I put my Groq key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Groq API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Groq credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Groq API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Groq.

### Can the AI change my Groq data?

Yes, if you approve it. 4 of the 10 Groq tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`groq_usage_status` is free). They do not change the limits of the Groq API, which still apply. Each subscription covers this Groq server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `groq_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `groq_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `groq_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Groq tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `groq_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Groq MCP server page](https://usefulapi.io/groq/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
