# Ausha MCP server

> Read shows, episodes and campaigns; manage playlists of episodes in Ausha. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ausha).

- Server URL: https://ausha.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ausha/

## Connect Ausha to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ausha by UsefulAPI, URL https://ausha.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ausha%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fausha.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ausha https://ausha.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ausha@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ausha by UsefulAPI' https://ausha.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ausha --url https://ausha.usefulapi.io/mcp`, then `codex mcp login ausha`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ausha by UsefulAPI, URL https://ausha.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ausha by UsefulAPI, URL https://ausha.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ausha.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ausha public API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Ausha manager → **My account → Public API** (the token is shown only once). The API needs an Ausha **PRO or Supersonic** plan. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- List my podcast shows and show me the number of episodes in each season.
- Which episodes of my main show are still drafts?
- Create a playlist called 'Best of 2026' and add the three most recent episodes to it.
- Move the episode in position 4 of my 'Interviews' playlist to the top.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ausha server only.

## Tools (21)

### Read only (12)

- `ausha_list_shows`: List shows. List the podcast shows this token can access: the shows the account owns and the shows shared with it. Start here to find a show id. Ausha API: GET /v1/shows/granted (Viewer).
- `ausha_get_show`: Get a show. Get one show by its numeric id. Ausha API: GET /v1/shows/{show} (Viewer).
- `ausha_get_show_by_public_id`: Get a show by public id. Get one show by its public id (the id in its public URL). Ausha API: GET /v1/shows/public\_id/{showByPublicId} (Viewer).
- `ausha_list_seasons`: List seasons of a show. List the seasons of a show, with the podcast count per season. Ausha API: GET /v1/shows/{show}/seasons (Viewer).
- `ausha_get_season`: Get a season. Get one season by its numeric id. Ausha API: GET /v1/seasons/{season} (Viewer).
- `ausha_list_campaigns`: List campaigns of a show. List the ad campaigns of a show (name, type, state, dates, listen limits). Ausha API: GET /v1/shows/{show}/campaigns (Viewer).
- `ausha_get_campaign`: Get a campaign. Get one ad campaign by its numeric id. Ausha API: GET /v1/campaigns/{campaign} (Viewer).
- `ausha_list_podcasts`: List podcasts of a show. List the episodes of a show. Filter by title keyword, season ids, or status (active, draft, scheduled). Ausha API: GET /v1/shows/{show}/podcasts (Viewer).
- `ausha_get_podcast`: Get an episode. Get one episode (podcast) by its numeric id. Ausha API: GET /v1/podcasts/{podcast} (Viewer).
- `ausha_get_podcast_by_public_id`: Get an episode by public id. Get one episode by its public id (the id in its public URL). Ausha API: GET /v1/podcasts/public\_id/{podcastByPublicId} (Viewer).
- `ausha_list_playlists`: List playlists of a show. List the playlists of a show with their privacy and episode count. Ausha API: GET /v1/shows/{show}/playlists (Viewer).
- `ausha_get_playlist`: Get a playlist. Get one playlist by its numeric id, with its episodes in order. Ausha API: GET /v1/playlists/{playlist} (Viewer).

### Changes data (5)

- `ausha_create_playlist`: Create a playlist. Create a playlist in a show. A private playlist needs a password. Creates data, so it is marked as a write. Ausha API: POST /v1/shows/{show}/playlists (Editor).
- `ausha_update_playlist`: Update a playlist. Change a playlist's name, privacy, password, slug or description. Fields you omit stay as they are. Ausha API: PUT /v1/playlists/{playlist} (Editor).
- `ausha_add_podcast_to_playlist`: Add an episode to a playlist. Add one episode to a playlist. The episode must belong to the same show (otherwise HTTP 422). Ausha API: POST /v1/playlists/{playlist}/podcasts/{podcast} (Editor).
- `ausha_move_podcast_in_playlist`: Move an episode in a playlist. Change the position of an episode inside a playlist. playlist\_podcast\_id is the id of the playlist-episode relation, not the episode id. Ausha API: PUT /v1/playlists/{playlist}/podcasts/{playlistPodcast} (Editor).
- `ausha_remove_podcast_from_playlist`: Remove an episode from a playlist. Remove one episode from a playlist. playlist\_podcast\_id is the id of the playlist-episode relation, not the episode id. The episode itself is kept. Ausha API: DELETE /v1/playlists/{playlist}/podcasts/{playlistPodcast} (Editor).

### Your UsefulAPI plan (4)

- `ausha_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ausha_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ausha tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ausha_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ausha (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ausha_cancel_subscription`: Cancel the paid plan. Cancel every paid Ausha subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ausha\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ausha in Claude or ChatGPT?

List shows and their seasons. Find draft and scheduled episodes. Review the ad campaigns of a show. Read a playlist in episode order. Build a playlist and order its episodes. See [what you can do](https://usefulapi.io/ausha/#uses) for the details.

### Is this an official Ausha product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ausha. The server calls the Ausha API with your own Ausha access, so it sees only the data that your account can see.

### How do I connect Ausha to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ausha by UsefulAPI** and the URL `https://ausha.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ausha public API token**. Then turn on **Ausha by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ausha https://ausha.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ausha/#connect).

### How do I connect Ausha to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ausha by UsefulAPI** and the URL `https://ausha.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ausha public API token**. Then install **Ausha by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ausha MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ausha public API token**. See [Before you connect](https://usefulapi.io/ausha/#setup) for where to find it.

### Do I put my Ausha key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ausha public API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ausha credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ausha API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ausha.

### Can the AI change my Ausha data?

Yes, if you approve it. 5 of the 17 Ausha tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ausha_usage_status` is free). They do not change the limits of the Ausha API, which still apply. Each subscription covers this Ausha server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ausha_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ausha_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ausha_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ausha tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ausha_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ausha MCP server page](https://usefulapi.io/ausha/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
