# AbleSign MCP server

> Read screens, playlists and media plays, and add media to a screen playlist in AbleSign. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AbleSign).

- Server URL: https://ablesign.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ablesign/

## Connect AbleSign to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AbleSign by UsefulAPI, URL https://ablesign.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AbleSign%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fablesign.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ablesign https://ablesign.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ablesign@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AbleSign by UsefulAPI' https://ablesign.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ablesign --url https://ablesign.usefulapi.io/mcp`, then `codex mcp login ablesign`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AbleSign by UsefulAPI, URL https://ablesign.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AbleSign by UsefulAPI, URL https://ablesign.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ablesign.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AbleSign API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in AbleSign CMS under **Account \> API Keys**. Leave the workspace id empty to use your default workspace. The key is used only to call the AbleSign API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our screens are offline right now?
- Which media files played most last month, and on which screens?
- Add the new promo video to the start of the lobby screen playlist for 15 seconds.
- List the media files in the Spring campaign folder that expire this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AbleSign server only.

## Tools (22)

### Read only (15)

- `ablesign_list_workspaces`: List workspaces. List the workspaces this API key can use, with screen, media file and user counts. Use it to find a workspace\_id.
- `ablesign_list_workspace_users`: List workspace users. List the users assigned to one workspace, with their role.
- `ablesign_list_screens`: List screens. List digital signage screens with orientation, online state, group and tags. Good first call to see the estate.
- `ablesign_get_screen`: Get screen details. Get one screen: resolution settings, fit mode, timezone, sync role, heartbeat time and tags.
- `ablesign_get_screen_playlist`: Get screen playlist. Get the playlist that one screen plays: its items in order, with duration, transition and schedule per item.
- `ablesign_list_screen_groups`: List screen groups. List screen groups (screens that share one playlist).
- `ablesign_get_screen_group`: Get screen group. Get one screen group with its title, description and tags.
- `ablesign_list_screen_group_members`: List screen group members. List the screens that belong to one screen group.
- `ablesign_list_folders`: List folders. List media folders, optionally inside one parent folder.
- `ablesign_list_media_files`: List media files. List uploaded images and videos with size, duration, dates and tags.
- `ablesign_get_media_file`: Get media file. Get one media file with its size, duration, dimensions, validity dates and tags.
- `ablesign_list_web_apps`: List web apps. List web apps (web pages shown on screens) with their validity dates and tags.
- `ablesign_list_proof_of_play_records`: List proof of play records. List raw play records: how often and how long one screen played one asset in a period. The window is at most 92 days.
- `ablesign_summarize_plays_by_asset`: Summarize plays by asset. Summarize plays per asset (media file or web app): screens it played on, total plays and total seconds. Use it for 'what played most last month'.
- `ablesign_summarize_asset_plays_by_screen`: Summarize one asset's plays by screen. Summarize how one asset (media file or web app) played on each screen: play count and total seconds per screen.

### Changes data (3)

- `ablesign_create_folder`: Create folder. WRITE: create a media folder, optionally inside a parent folder. Creates a new record on each call.
- `ablesign_rename_folder`: Rename folder. WRITE: change the title of one media folder. Setting the same title again changes nothing.
- `ablesign_add_screen_playlist_items`: Add items to screen playlist. WRITE: add up to 50 media files or web apps to the playlist of one screen. The content plays on the live screen. Each item needs media\_file\_id OR web\_app\_id. Limit: 15 writes per minute and 30 per hour per screen.

### Your UsefulAPI plan (4)

- `ablesign_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ablesign_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AbleSign tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ablesign_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AbleSign (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ablesign_cancel_subscription`: Cancel the paid plan. Cancel every paid AbleSign subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ablesign\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AbleSign in Claude or ChatGPT?

See which screens are online. Check what one screen plays. Find the media that played most. Organize media into folders. Add a video to a screen playlist. See [what you can do](https://usefulapi.io/ablesign/#uses) for the details.

### Is this an official AbleSign product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AbleSign. The server calls the AbleSign API with your own AbleSign access, so it sees only the data that your account can see.

### How do I connect AbleSign to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AbleSign by UsefulAPI** and the URL `https://ablesign.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AbleSign API key**. Then turn on **AbleSign by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ablesign https://ablesign.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ablesign/#connect).

### How do I connect AbleSign to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AbleSign by UsefulAPI** and the URL `https://ablesign.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AbleSign API key**. Then install **AbleSign by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AbleSign MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AbleSign API key**. See [Before you connect](https://usefulapi.io/ablesign/#setup) for where to find it.

### Do I put my AbleSign key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AbleSign API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AbleSign credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AbleSign API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AbleSign.

### Can the AI change my AbleSign data?

Yes, if you approve it. 3 of the 18 AbleSign tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ablesign_usage_status` is free). They do not change the limits of the AbleSign API, which still apply. Each subscription covers this AbleSign server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ablesign_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ablesign_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ablesign_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AbleSign tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ablesign_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AbleSign MCP server page](https://usefulapi.io/ablesign/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
