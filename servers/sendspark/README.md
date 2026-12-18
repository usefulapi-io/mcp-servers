# Sendspark MCP server

> Read campaigns, prospects and transcripts; create campaigns and add prospects in Sendspark. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sendspark).

- Server URL: https://sendspark.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sendspark/

## Connect Sendspark to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sendspark by UsefulAPI, URL https://sendspark.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sendspark%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsendspark.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sendspark https://sendspark.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sendspark@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sendspark by UsefulAPI' https://sendspark.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sendspark --url https://sendspark.usefulapi.io/mcp`, then `codex mcp login sendspark`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sendspark by UsefulAPI, URL https://sendspark.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sendspark by UsefulAPI, URL https://sendspark.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sendspark.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sendspark API key** and **Sendspark API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Open Sendspark → **API Credentials** (sendspark.com/settings/api-credentials). Use **GENERATE KEYS** for the API key, then the key icon next to it to generate the API secret. The secret is shown only once. Your key pair is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me our Dynamic Video campaigns and how many prospects each one has.
- Which prospects in the Q3 Outbound campaign have an errored video?
- Add jane@acme.com to the Q3 Outbound campaign, with the company Acme.
- Give me the transcript of the video for the campaign Q3 Outbound as an SRT file.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sendspark server only.

## Tools (16)

### Read only (10)

- `sendspark_get_workspace_id`: Get workspace id for the API key. Return the workspace id that the configured API key belongs to. Use this id in the other tools. Calls GET /v1/workspaces/identifier.
- `sendspark_list_workspaces`: List workspaces. List the workspaces that the signed-in user can access. Calls GET /v1/workspaces.
- `sendspark_list_dynamic_campaigns`: List dynamic video campaigns. List the Dynamic Video campaigns of one workspace, with optional search, sort and paging. Calls GET /v1/workspaces/{workspaceId}/dynamics.
- `sendspark_get_dynamic_campaign`: Get a dynamic video campaign. Get one Dynamic Video campaign: its name, template settings and status. Calls GET /v1/workspaces/{workspaceId}/dynamics/{dynamicId}.
- `sendspark_get_dynamics_settings`: Get dynamic video settings. Get the Dynamic Video settings of a workspace, such as the available options for new campaigns. Calls GET /v1/workspaces/{workspaceId}/dynamics/settings.
- `sendspark_get_prospect`: Get a prospect in a campaign. Get one prospect of a campaign by the prospect's email: video status and engagement data. Calls GET /v1/workspaces/{workspaceId}/dynamics/{dynamicId}/prospects/{contactEmail}.
- `sendspark_get_transcript_status`: Get video transcript status. Check whether a campaign video has a transcript and whether it is ready to read. Never starts a transcription. Calls GET /v1/workspaces/{workspaceId}/campaigns/{campaignId}/transcript/status.
- `sendspark_get_transcript`: Get a video transcript. Read the transcript of a campaign video as JSON, or as a WebVTT or SubRip subtitle file. Reading never starts a transcription. A transcript that is not ready returns not found: check sendspark\_get\_transcript\_status first. Calls GET /v1/workspaces/{workspaceId}/campaigns/{campaignId}/transcript.
- `sendspark_list_webhooks`: List webhooks. List the webhooks of one workspace: the URLs that Sendspark calls on video events. Calls GET /v1/workspaces/{workspaceId}/webhooks.
- `sendspark_get_webhook`: Get a webhook. Get one webhook of a workspace by id. Calls GET /v1/workspaces/{workspaceId}/webhooks/{webhookId}.

### Changes data (2)

- `sendspark_create_dynamic_campaign`: Create a dynamic video campaign. Create a new, empty Dynamic Video campaign with a name. Prospects are added with sendspark\_add\_prospect. Calls POST /v1/workspaces/{workspaceId}/dynamics.
- `sendspark_add_prospect`: Add a prospect and generate its video. Add one prospect to a campaign and generate its personalized video. Can use paid video credits: processAndAuthorizeCharge defaults to false and must be true only when the user agreed to that charge. Calls POST /v1/workspaces/{workspaceId}/dynamics/{dynamicId}/prospect.

### Your UsefulAPI plan (4)

- `sendspark_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendspark_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sendspark tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendspark_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sendspark (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendspark_cancel_subscription`: Cancel the paid plan. Cancel every paid Sendspark subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendspark\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sendspark in Claude or ChatGPT?

Review campaigns and their prospects. Check whether a video has a transcript. Create a new campaign. Add a prospect and generate its video. Review the webhooks of a workspace. See [what you can do](https://usefulapi.io/sendspark/#uses) for the details.

### Is this an official Sendspark product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sendspark. The server calls the Sendspark API with your own Sendspark access, so it sees only the data that your account can see.

### How do I connect Sendspark to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sendspark by UsefulAPI** and the URL `https://sendspark.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sendspark API key** and **Sendspark API secret**. Then turn on **Sendspark by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sendspark https://sendspark.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sendspark/#connect).

### How do I connect Sendspark to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sendspark by UsefulAPI** and the URL `https://sendspark.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sendspark API key** and **Sendspark API secret**. Then install **Sendspark by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sendspark MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sendspark API key** and **Sendspark API secret**. See [Before you connect](https://usefulapi.io/sendspark/#setup) for where to find them.

### Do I put my Sendspark key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sendspark API key** and **Sendspark API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sendspark credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sendspark API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sendspark.

### Can the AI change my Sendspark data?

Yes, if you approve it. 2 of the 12 Sendspark tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendspark_usage_status` is free). They do not change the limits of the Sendspark API, which still apply. Each subscription covers this Sendspark server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendspark_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendspark_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendspark_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sendspark tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendspark_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sendspark MCP server page](https://usefulapi.io/sendspark/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
