# Speechmatics MCP server

> Transcribe audio and video with Speechmatics speech-to-text from Claude and any MCP client. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Speechmatics).

- Server URL: https://speechmatics.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/speechmatics/

## Connect Speechmatics to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Speechmatics by UsefulAPI, URL https://speechmatics.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Speechmatics%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspeechmatics.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http speechmatics https://speechmatics.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install speechmatics@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Speechmatics by UsefulAPI' https://speechmatics.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add speechmatics --url https://speechmatics.usefulapi.io/mcp`, then `codex mcp login speechmatics`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Speechmatics by UsefulAPI, URL https://speechmatics.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Speechmatics by UsefulAPI, URL https://speechmatics.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://speechmatics.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Speechmatics API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Speechmatics **Portal → API Keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show my recent transcription jobs and whether they finished.
- Get the transcript of my latest finished recording.
- How many minutes of audio did I transcribe last month?
- Transcribe the recording at https://example.com/team-meeting.mp3.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Speechmatics server only.

## Tools (11)

### Read only (5)

- `speechmatics_list_jobs`: List jobs. List transcription jobs (most recent first), with status/data\_name/duration.
- `speechmatics_get_job`: Get job. Get a single job's details and status (running | done | rejected | deleted | expired). Poll this until status is "done", then fetch the transcript.
- `speechmatics_get_transcript`: Get transcript. Get a completed job's transcript. format=txt (default, human-readable) | srt (subtitles) | json-v2 (structured words, timings, speakers, translations, summary). Only works once the job status is "done".
- `speechmatics_get_job_log`: Get job log. Get a job's plain-text processing log — useful for debugging a rejected job.
- `speechmatics_get_usage`: Get usage. Get usage statistics (transcription minutes) for the account over a date range.

### Changes data (2)

- `speechmatics_transcribe_url`: Transcribe audio/video from URL. Submit a publicly reachable audio/video URL for speech-to-text transcription (optionally with diarization, translation, and summarization). ASYNC: returns a job id immediately — poll speechmatics\_get\_job until status is "done", then call speechmatics\_get\_transcript.
- `speechmatics_delete_job`: Delete job. ⚠️ Permanently deletes a job and its transcript. Set force=true to delete even while it is still running.

### Your UsefulAPI plan (4)

- `speechmatics_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `speechmatics_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Speechmatics tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `speechmatics_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Speechmatics (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `speechmatics_cancel_subscription`: Cancel the paid plan. Cancel every paid Speechmatics subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run speechmatics\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Speechmatics in Claude or ChatGPT?

Transcribe a recording from a link. Get the transcript of a finished job. Check which jobs are done. Find out why a job was rejected. Check the transcription minutes used. Delete a job and its transcript. See [what you can do](https://usefulapi.io/speechmatics/#uses) for the details.

### Is this an official Speechmatics product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Speechmatics. The server calls the Speechmatics API with your own Speechmatics access, so it sees only the data that your account can see.

### How do I connect Speechmatics to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Speechmatics by UsefulAPI** and the URL `https://speechmatics.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Speechmatics API key**. Then turn on **Speechmatics by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http speechmatics https://speechmatics.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/speechmatics/#connect).

### How do I connect Speechmatics to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Speechmatics by UsefulAPI** and the URL `https://speechmatics.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Speechmatics API key**. Then install **Speechmatics by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Speechmatics MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Speechmatics API key**. See [Before you connect](https://usefulapi.io/speechmatics/#setup) for where to find it.

### Do I put my Speechmatics key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Speechmatics API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Speechmatics credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Speechmatics API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Speechmatics.

### Can the AI change my Speechmatics data?

Yes, if you approve it. 2 of the 7 Speechmatics tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`speechmatics_usage_status` is free). They do not change the limits of the Speechmatics API, which still apply. Each subscription covers this Speechmatics server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `speechmatics_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `speechmatics_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `speechmatics_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Speechmatics tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `speechmatics_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Speechmatics MCP server page](https://usefulapi.io/speechmatics/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
