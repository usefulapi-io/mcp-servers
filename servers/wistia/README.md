# Wistia MCP server

> Read media, stats and captions; update, move, archive and tag media in Wistia. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wistia).

- Server URL: https://wistia.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wistia/

## Connect Wistia to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wistia by UsefulAPI, URL https://wistia.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wistia%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwistia.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wistia https://wistia.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wistia@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wistia by UsefulAPI' https://wistia.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wistia --url https://wistia.usefulapi.io/mcp`, then `codex mcp login wistia`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wistia by UsefulAPI, URL https://wistia.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wistia by UsefulAPI, URL https://wistia.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wistia.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wistia API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Wistia → **Account Settings → API** (only the account owner can create tokens). Give it the permissions you need: a read-only token works for the read tools. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our videos got the most plays this month?
- Move the webinar recordings from May into the Archive folder.
- Add the tags 'product-launch' and '2026' to all videos in the Marketing folder.
- How many captions does our onboarding video have, and in which languages?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wistia server only.

## Tools (27)

### Read only (18)

- `wistia_get_account`: Get account. Show the current Wistia account: name, id, URL and counts of media, folders and channels. Good first call.
- `wistia_get_token`: Get API token details. Show the API token in use: its type, scopes and expiry. Use it to debug a permission error (403).
- `wistia_get_account_usage`: Get account usage. Show storage, bandwidth and plan usage for the account.
- `wistia_get_credit_balance`: Get credit balance. Show the remaining credit balance (used for paid add-ons such as captions and translations).
- `wistia_get_account_stats`: Get account stats. Show current account-wide playback stats (plays, visitors, engagement totals).
- `wistia_get_account_analytics`: Get account analytics. Show account analytics (plays, engagement, top content) for a date range.
- `wistia_list_media`: List media. List the media (videos, audio, images, documents) in the account, with filters. Offset paging only: use page and per\_page.
- `wistia_show_media`: Show media. Show one media item by its hashed id: name, description, duration, assets and URLs.
- `wistia_get_media_stats`: Get media stats. Show aggregated tracking stats (plays, visitors, engagement) for one media item.
- `wistia_list_media_captions`: List captions. List the caption tracks of one media item (language and status).
- `wistia_list_deleted_media`: List deleted media. List media in the Recently Deleted area (restorable until the restore window ends).
- `wistia_search`: Search. Search the account for media, folders, channels, channel episodes and webinars by text, tag or type.
- `wistia_list_folders`: List folders. List the folders in the account (name, media count, sharing). Offset paging only.
- `wistia_show_folder`: Show folder. Show one folder by its id: name, description, media count and sharing.
- `wistia_list_channels`: List channels. List the channels (video series with episodes) in the account.
- `wistia_list_webinars`: List webinars. List the webinars in the account, with their schedule and whether they started.
- `wistia_list_tags`: List tags. List the tags used in the account.
- `wistia_get_background_job`: Get background job status. Show the status of a background job. Archive, move, copy and import calls return a job id; poll this tool until the job finishes.

### Changes data (5)

- `wistia_update_media`: Update media. WRITE: change a media item's name, description, tags or custom metadata. Only the fields you pass change. Data API: PUT /medias/{mediaHashedId}. Needs a token with 'Read, update & delete anything'.
- `wistia_create_folder`: Create folder. WRITE: create a folder. Data API: POST /folders. Needs a token with 'Read, update & delete anything'.
- `wistia_move_media`: Move media. WRITE: move up to 100 media items to a folder (and optional subfolder). Limited to 10 calls per 5 minutes; a 429 means wait before the next call.
- `wistia_archive_media`: Archive media. WRITE: archive up to 100 media items. Archived media is hidden from viewers, not deleted, and can be restored in Wistia. Runs as a background job: poll wistia\_get\_background\_job.
- `wistia_bulk_tag_media`: Tag media in bulk. WRITE: add tags to 2-100 media items at once (for one item use wistia\_update\_media). Existing tags stay. Data API: POST /taggings/bulk\_create. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).

### Your UsefulAPI plan (4)

- `wistia_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wistia_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wistia tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wistia_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wistia (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wistia_cancel_subscription`: Cancel the paid plan. Cancel every paid Wistia subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wistia\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wistia in Claude or ChatGPT?

Review plays and engagement. Find a video by text or tag. Check captions of a video. Organize videos into a new folder. Tag or rename media. Archive old recordings. See [what you can do](https://usefulapi.io/wistia/#uses) for the details.

### Is this an official Wistia product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wistia. The server calls the Wistia API with your own Wistia access, so it sees only the data that your account can see.

### How do I connect Wistia to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wistia by UsefulAPI** and the URL `https://wistia.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Wistia API token**. Then turn on **Wistia by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wistia https://wistia.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wistia/#connect).

### How do I connect Wistia to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wistia by UsefulAPI** and the URL `https://wistia.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Wistia API token**. Then install **Wistia by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wistia MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Wistia API token**. See [Before you connect](https://usefulapi.io/wistia/#setup) for where to find it.

### Do I put my Wistia key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wistia API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wistia credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wistia API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wistia.

### Can the AI change my Wistia data?

Yes, if you approve it. 5 of the 23 Wistia tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wistia_usage_status` is free). They do not change the limits of the Wistia API, which still apply. Each subscription covers this Wistia server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wistia_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wistia_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wistia_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wistia tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wistia_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wistia MCP server page](https://usefulapi.io/wistia/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
