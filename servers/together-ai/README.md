# Together AI MCP server

> Run Together AI chat, embeddings and images; manage fine-tunes, batches and endpoints. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Together AI).

- Server URL: https://together-ai.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/together-ai/

## Connect Together AI to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Together AI by UsefulAPI, URL https://together-ai.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Together%20AI%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftogether-ai.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http together-ai https://together-ai.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install together-ai@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Together AI by UsefulAPI' https://together-ai.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add together-ai --url https://together-ai.usefulapi.io/mcp`, then `codex mcp login together-ai`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Together AI by UsefulAPI, URL https://together-ai.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Together AI by UsefulAPI, URL https://together-ai.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://together-ai.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Together AI API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one at [api.together.ai → Settings → API Keys](https://api.together.ai/settings/api-keys). Keys are project-scoped, so the server sees that project's files, jobs and endpoints. Inference and endpoint tools spend your Together credits. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my fine-tuning jobs are still running and how far along are they?
- Which dedicated endpoints are running right now and what GPUs do they use?
- List my batch jobs and tell me which ones failed.
- Which chat models are available, and which have the longest context length?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Together AI server only.

## Tools (27)

### Read only (13)

- `together_whoami`: Who am I. Identify the API key: its organization, project and project slug. The project slug forms the `<project_slug>/<endpoint_slug>` model name for dedicated-endpoint inference. A cheap way to confirm the key works.
- `together_list_models`: List models. List Together's models with type (chat, language, code, image, embedding, moderation, rerank), context length, organization, license and per-token pricing.
- `together_list_files`: List files. List uploaded data files (fine-tune, eval and batch-api inputs, plus job outputs) with size, type, purpose and validation status.
- `together_get_file`: Get one file. Fetch one file's metadata, including its processing\_status and validation\_report (why a fine-tune training file was rejected).
- `together_list_fine_tunes`: List fine-tuning jobs. List fine-tuning jobs with status, base model, output model name and training settings.
- `together_get_fine_tune`: Get one fine-tuning job. Fetch one fine-tuning job: status, progress, hyperparameters, token counts, cost and the output model name.
- `together_list_fine_tune_events`: List a fine-tuning job's events. List the event log of one fine-tuning job (queued, started, checkpoint saved, epoch completed, errors). The first place to look when a job failed.
- `together_list_batches`: List batch jobs. List batch inference jobs with status, progress, model and input/output/error file ids.
- `together_get_batch`: Get one batch job. Fetch one batch job: status (VALIDATING, IN\_PROGRESS, COMPLETED, FAILED, EXPIRED, CANCELLED), progress, and the output\_file\_id / error\_file\_id once done.
- `together_list_endpoints`: List endpoints. List endpoints with model, owner and state (PENDING, STARTING, STARTED, STOPPING, STOPPED, ERROR). Use mine=true and type=dedicated to see what is running on your account and billing by the minute.
- `together_get_endpoint`: Get one endpoint. Fetch one dedicated endpoint: state, model, hardware, autoscaling bounds and display name.
- `together_list_hardware`: List hardware. List hardware configurations for dedicated endpoints with GPU type/count/memory and price in cents per minute. Pass a model to get only compatible configurations with live availability.
- `together_list_evaluations`: List evaluation jobs. List LLM-as-a-judge evaluation jobs (classify, score, compare) with status, parameters and results once completed.

### Changes data (10)

- `together_chat_completion`: Chat completion. Run a chat completion on a Together model (billed per token). Non-streaming. For a dedicated endpoint pass its `<project_slug>/<endpoint_slug>` as the model.
- `together_create_embeddings`: Create embeddings. Generate vector embeddings for one or more texts (billed per token).
- `together_generate_image`: Generate an image. Generate images from a prompt (billed per image/megapixel). Returns image URLs by default rather than base64, to keep responses small.
- `together_create_fine_tune`: Create a fine-tuning job. Start a fine-tuning job on an uploaded training file (billed per token processed). Stop it with together\_cancel\_fine\_tune.
- `together_cancel_fine_tune`: Cancel a fine-tuning job. Cancel a running fine-tuning job. Cannot be resumed, but a new job can continue from its last checkpoint via from\_checkpoint.
- `together_create_batch`: Create a batch job. Start an asynchronous batch job over an uploaded JSONL input file (purpose batch-api), at a discount to real-time inference.
- `together_cancel_batch`: Cancel a batch job. Cancel a batch job that has not finished.
- `together_create_endpoint`: Create a dedicated endpoint. Deploy a model on dedicated GPUs. The endpoint STARTS AUTOMATICALLY and bills per minute of uptime until stopped — set inactive\_timeout to auto-stop it, and use together\_list\_hardware for valid hardware ids.
- `together_start_endpoint`: Start a dedicated endpoint. Start a stopped dedicated endpoint. It bills per minute of uptime until stopped. Reversible with together\_stop\_endpoint. Together: PATCH /endpoints/{endpointId} with state=STARTED.
- `together_stop_endpoint`: Stop a dedicated endpoint. Stop a running dedicated endpoint, which stops its per-minute billing. Requests to it fail until it is started again. Together: PATCH /endpoints/{endpointId} with state=STOPPED.

### Your UsefulAPI plan (4)

- `together_ai_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `together_ai_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Together AI tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `together_ai_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Together AI (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `together_ai_cancel_subscription`: Cancel the paid plan. Cancel every paid Together AI subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run together\_ai\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Together AI in Claude or ChatGPT?

Compare available models. Check fine-tuning jobs and why one failed. Check batch job status and output files. Review dedicated endpoints and hardware options. Start or stop a dedicated endpoint. See [what you can do](https://usefulapi.io/together-ai/#uses) for the details.

### Is this an official Together AI product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Together AI. The server calls the Together AI API with your own Together AI access, so it sees only the data that your account can see.

### How do I connect Together AI to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Together AI by UsefulAPI** and the URL `https://together-ai.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Together AI API key**. Then turn on **Together AI by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http together-ai https://together-ai.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/together-ai/#connect).

### How do I connect Together AI to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Together AI by UsefulAPI** and the URL `https://together-ai.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Together AI API key**. Then install **Together AI by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Together AI MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Together AI API key**. See [Before you connect](https://usefulapi.io/together-ai/#setup) for where to find it.

### Do I put my Together AI key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Together AI API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Together AI credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Together AI API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Together AI.

### Can the AI change my Together AI data?

Yes, if you approve it. 10 of the 23 Together AI tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`together_ai_usage_status` is free). They do not change the limits of the Together AI API, which still apply. Each subscription covers this Together AI server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `together_ai_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `together_ai_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `together_ai_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Together AI tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `together_ai_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Together AI MCP server page](https://usefulapi.io/together-ai/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
