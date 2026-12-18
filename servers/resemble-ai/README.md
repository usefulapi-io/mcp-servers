# Resemble AI MCP server

> Read voices, clips and deepfake checks; create projects and speech in Resemble AI. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Resemble AI).

- Server URL: https://resemble-ai.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/resemble-ai/

## Connect Resemble AI to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Resemble AI by UsefulAPI, URL https://resemble-ai.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Resemble%20AI%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fresemble-ai.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http resemble-ai https://resemble-ai.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install resemble-ai@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Resemble AI by UsefulAPI' https://resemble-ai.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add resemble-ai --url https://resemble-ai.usefulapi.io/mcp`, then `codex mcp login resemble-ai`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Resemble AI by UsefulAPI, URL https://resemble-ai.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Resemble AI by UsefulAPI, URL https://resemble-ai.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://resemble-ai.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Resemble AI API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Resemble AI → **Account → API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which voices can this account use for text-to-speech?
- Generate a short spoken line with our approved voice and tell me how long the clip is.
- List the deepfake detection jobs from this week and show any with a high fake score.
- How much of this month's Resemble billing usage have we used?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Resemble AI server only.

## Tools (22)

### Read only (16)

- `resemble_get_account`: Get account. Get the account behind the API token: name, email, plan and status. Good first call to confirm the connection works.
- `resemble_get_billing_usage`: Get billing usage. Get the billing usage for the account (credits or usage totals for the current period).
- `resemble_list_voices`: List voices. List the voices available to the account (own voices and shared voices), with names, types and status.
- `resemble_get_voice`: Get voice. Get one voice by uuid: name, type, language and status.
- `resemble_list_recordings`: List voice recordings. List the training recordings attached to one voice.
- `resemble_list_voice_settings_presets`: List voice settings presets. List the saved voice settings presets of the account.
- `resemble_list_pronunciations`: List custom pronunciations. List the custom pronunciations of the account, filtered by language, domain, status or active flag.
- `resemble_list_term_substitutions`: List term substitutions. List the term substitutions of the account (text replacements applied before synthesis).
- `resemble_list_projects`: List projects. List the projects of the account.
- `resemble_get_project`: Get project. Get one project by uuid: name, description, collaboration and archive flags.
- `resemble_list_clips`: List clips. List the clips (generated audio items) in one project.
- `resemble_get_clip`: Get clip. Get one clip by project and clip uuid: title, voice, status, duration and audio link.
- `resemble_list_transcripts`: List transcripts. List speech-to-text transcript jobs of the account with their status and duration.
- `resemble_get_transcript`: Get transcript. Get one transcript job by uuid: status, full text, word timings and speakers.
- `resemble_list_detections`: List deepfake detections. List deepfake detection jobs (audio, video or image) with status and scores.
- `resemble_get_detection`: Get deepfake detection. Get one deepfake detection result by uuid: status, label, score and metrics.

### Changes data (2)

- `resemble_create_project`: Create project. Create a new project to group clips. Writes one project to the account.
- `resemble_create_speech`: Create speech. Generate speech from text with a voice, synchronously, and bill the usage to the account. The audio is NOT returned unless include\_audio is true (base64, large). Returns duration, sample rate and any issues. Resemble API: POST https://f.cluster.resemble.ai/synthesize.

### Your UsefulAPI plan (4)

- `resemble_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `resemble_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Resemble AI tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `resemble_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Resemble AI (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `resemble_cancel_subscription`: Cancel the paid plan. Cancel every paid Resemble AI subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run resemble\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Resemble AI in Claude or ChatGPT?

Check the account and its billing usage. Find a voice and its training recordings. Generate a spoken line with one of our voices. Review the clips in a project. Review deepfake detection results. Create a project to group new clips. See [what you can do](https://usefulapi.io/resemble-ai/#uses) for the details.

### Is this an official Resemble AI product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Resemble AI. The server calls the Resemble AI API with your own Resemble AI access, so it sees only the data that your account can see.

### How do I connect Resemble AI to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Resemble AI by UsefulAPI** and the URL `https://resemble-ai.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Resemble AI API token**. Then turn on **Resemble AI by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http resemble-ai https://resemble-ai.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/resemble-ai/#connect).

### How do I connect Resemble AI to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Resemble AI by UsefulAPI** and the URL `https://resemble-ai.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Resemble AI API token**. Then install **Resemble AI by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Resemble AI MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Resemble AI API token**. See [Before you connect](https://usefulapi.io/resemble-ai/#setup) for where to find it.

### Do I put my Resemble AI key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Resemble AI API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Resemble AI credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Resemble AI API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Resemble AI.

### Can the AI change my Resemble AI data?

Yes, if you approve it. 2 of the 18 Resemble AI tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`resemble_usage_status` is free). They do not change the limits of the Resemble AI API, which still apply. Each subscription covers this Resemble AI server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `resemble_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `resemble_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `resemble_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Resemble AI tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `resemble_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Resemble AI MCP server page](https://usefulapi.io/resemble-ai/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
