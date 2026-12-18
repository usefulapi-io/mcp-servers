# api.video MCP server

> Manage videos and live streams, inspect captions, players and webhooks, and read play analytics. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by api.video).

- Server URL: https://apivideo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/apivideo/

## Connect api.video to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name api.video by UsefulAPI, URL https://apivideo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=api.video%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fapivideo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http apivideo https://apivideo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install apivideo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'api.video by UsefulAPI' https://apivideo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add apivideo --url https://apivideo.usefulapi.io/mcp`, then `codex mcp login apivideo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name api.video by UsefulAPI, URL https://apivideo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name api.video by UsefulAPI, URL https://apivideo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://apivideo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **api.video API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your api.video dashboard → **API Keys** (dashboard.api.video). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my videos got the most plays in the last 30 days?
- Is my newest video finished processing and ready to play?
- List all videos tagged 'training' with their titles and links.
- Rename my newest video to 'Spring Sale Announcement'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this api.video server only.

## Tools (19)

### Read only (11)

- `apivideo_list_videos`: List videos. List videos in the account, with optional filters (title, tags, metadata, description, liveStreamId) and sorting. Read-only.
- `apivideo_get_video`: Get video. Get a single video object by id (title, assets, player URL, status flags). Read-only.
- `apivideo_get_video_status`: Get video status. Get encoding and ingest status for a video (upload progress, encoding qualities, playability). Read-only.
- `apivideo_list_live_streams`: List live streams. List live streams in the account, with optional filters (streamKey, name) and sorting. Read-only.
- `apivideo_get_live_stream`: Get live stream. Get a single live stream object by id (stream key, RTMP ingest, player URL). Read-only.
- `apivideo_list_captions`: List captions. List caption tracks for a video (language, source URL, default flag). Read-only.
- `apivideo_list_chapters`: List chapters. List chapter tracks for a video. Read-only.
- `apivideo_list_players`: List players. List customized player themes in the account. Read-only.
- `apivideo_list_webhooks`: List webhooks. List webhooks configured in the account, optionally filtered by event name. Read-only.
- `apivideo_get_video_analytics`: Video analytics (plays). Aggregated play analytics for videos over a date range, grouped by a dimension. Read-only.
- `apivideo_get_live_stream_analytics`: Live stream analytics (plays). Aggregated play analytics for live streams over a date range, grouped by a dimension. Read-only.

### Changes data (4)

- `apivideo_create_video`: Create video (write). WRITE. Create a new video object. If `source` (a public video URL) is provided, api.video ingests the video from that URL — recommended for hosted use, since raw file bytes cannot stream through MCP.
- `apivideo_update_video`: Update video (write). WRITE. Update fields on an existing video. Only the provided fields are changed.
- `apivideo_delete_video`: Delete video (write). WRITE. Permanently DELETE a video and all its assets. This cannot be undone.
- `apivideo_create_live_stream`: Create live stream (write). WRITE. Create a new live stream, returning a stream key and RTMP ingest URL to broadcast to.

### Your UsefulAPI plan (4)

- `apivideo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `apivideo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the api.video tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `apivideo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for api.video (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `apivideo_cancel_subscription`: Cancel the paid plan. Cancel every paid api.video subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run apivideo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with api.video in Claude or ChatGPT?

Find your most played videos. Check if a video is ready to play. Find videos by tag, title or metadata. Review live streams and how they are watched. Create a video or update its details. See [what you can do](https://usefulapi.io/apivideo/#uses) for the details.

### Is this an official api.video product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by api.video. The server calls the api.video API with your own api.video access, so it sees only the data that your account can see.

### How do I connect api.video to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **api.video by UsefulAPI** and the URL `https://apivideo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **api.video API key**. Then turn on **api.video by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http apivideo https://apivideo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/apivideo/#connect).

### How do I connect api.video to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **api.video by UsefulAPI** and the URL `https://apivideo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **api.video API key**. Then install **api.video by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted api.video MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **api.video API key**. See [Before you connect](https://usefulapi.io/apivideo/#setup) for where to find it.

### Do I put my api.video key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **api.video API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my api.video credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the api.video API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in api.video.

### Can the AI change my api.video data?

Yes, if you approve it. 4 of the 15 api.video tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`apivideo_usage_status` is free). They do not change the limits of the api.video API, which still apply. Each subscription covers this api.video server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `apivideo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `apivideo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `apivideo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a api.video tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `apivideo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [api.video MCP server page](https://usefulapi.io/apivideo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
