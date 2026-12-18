# SproutVideo MCP server

> Read videos and playlists; update videos, create tags, playlists and folders in SproutVideo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SproutVideo).

- Server URL: https://sproutvideo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sproutvideo/

## Connect SproutVideo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SproutVideo by UsefulAPI, URL https://sproutvideo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SproutVideo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsproutvideo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sproutvideo https://sproutvideo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sproutvideo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SproutVideo by UsefulAPI' https://sproutvideo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sproutvideo --url https://sproutvideo.usefulapi.io/mcp`, then `codex mcp login sproutvideo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SproutVideo by UsefulAPI, URL https://sproutvideo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SproutVideo by UsefulAPI, URL https://sproutvideo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sproutvideo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SproutVideo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SproutVideo → **Account** (upper right) → **API** tab. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our videos are still processing, and which failed?
- Make the Q3 webinar video public and add it to the Sales playlist.
- Create a folder called Onboarding inside the Training folder.
- How many videos do we have in each folder, and what plan are we on?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SproutVideo server only.

## Tools (22)

### Read only (12)

- `sproutvideo_get_account`: Get account. Get the SproutVideo account behind this key: company, name, email, plan (name, price, storage, bandwidth) and settings. Good first call to confirm which account is connected.
- `sproutvideo_list_videos`: List videos. List videos in the account, with title, state (inspecting, processing, deployed, failed), privacy, duration, plays, tags, folder and embed code. Filter by tag, folder, playlist, privacy or state.
- `sproutvideo_get_video`: Get a video. Get one video by id: title, description, state, progress, privacy, tags, folder, duration, plays, embed code and asset URLs.
- `sproutvideo_list_subtitles`: List subtitles. List the subtitle tracks of one video: language, label and status.
- `sproutvideo_list_calls_to_action`: List calls to action. List the calls to action (buttons or links shown with one video) of one video.
- `sproutvideo_list_tags`: List tags. List the tags in the account with their names and the video ids tagged with each.
- `sproutvideo_get_tag`: Get a tag. Get one tag by id, with its name and tagged video ids.
- `sproutvideo_list_playlists`: List playlists. List playlists with title, description, privacy and the videos they hold.
- `sproutvideo_get_playlist`: Get a playlist. Get one playlist by id, with its title, description, privacy and video list.
- `sproutvideo_list_folders`: List folders. List the folders in the account, with their names and parent ids.
- `sproutvideo_get_folder`: Get a folder. Get one folder by id, with its name and parent id.
- `sproutvideo_list_live_streams`: List live streams. List the live streams in the account, with title, state and stream settings.

### Changes data (6)

- `sproutvideo_create_tag`: Create a tag. Create a new tag with the given name. Creates data; it does not change existing tags.
- `sproutvideo_update_tag`: Rename a tag. Rename one tag by id. Every video with the tag keeps it.
- `sproutvideo_create_playlist`: Create a playlist. Create a new playlist with a title, optional description and privacy. Creates data; it does not change existing playlists.
- `sproutvideo_create_folder`: Create a folder. Create a new folder, at the root or inside a parent folder. Creates data; it does not move existing content.
- `sproutvideo_update_folder`: Rename or move a folder. Change the name or the parent folder of one folder. Moving a folder moves its contents with it.
- `sproutvideo_update_video`: Update a video. Change the title, description, privacy, password or tags of one video. Setting privacy to 2 (public) makes the video viewable by anyone who has the link.

### Your UsefulAPI plan (4)

- `sproutvideo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sproutvideo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SproutVideo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sproutvideo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SproutVideo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sproutvideo_cancel_subscription`: Cancel the paid plan. Cancel every paid SproutVideo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sproutvideo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SproutVideo in Claude or ChatGPT?

Check which videos are still processing. Make a video public. Create folders for a training library. Review the playlists and tags. Confirm the account and live streams. See [what you can do](https://usefulapi.io/sproutvideo/#uses) for the details.

### Is this an official SproutVideo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SproutVideo. The server calls the SproutVideo API with your own SproutVideo access, so it sees only the data that your account can see.

### How do I connect SproutVideo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SproutVideo by UsefulAPI** and the URL `https://sproutvideo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SproutVideo API key**. Then turn on **SproutVideo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sproutvideo https://sproutvideo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sproutvideo/#connect).

### How do I connect SproutVideo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SproutVideo by UsefulAPI** and the URL `https://sproutvideo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SproutVideo API key**. Then install **SproutVideo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SproutVideo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SproutVideo API key**. See [Before you connect](https://usefulapi.io/sproutvideo/#setup) for where to find it.

### Do I put my SproutVideo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SproutVideo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SproutVideo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SproutVideo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SproutVideo.

### Can the AI change my SproutVideo data?

Yes, if you approve it. 6 of the 18 SproutVideo tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sproutvideo_usage_status` is free). They do not change the limits of the SproutVideo API, which still apply. Each subscription covers this SproutVideo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sproutvideo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sproutvideo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sproutvideo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SproutVideo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sproutvideo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SproutVideo MCP server page](https://usefulapi.io/sproutvideo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
