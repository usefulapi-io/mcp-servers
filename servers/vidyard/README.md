# Vidyard MCP server

> Read players, videos, tags and encoding status; rename players and create tags in Vidyard. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vidyard).

- Server URL: https://vidyard.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vidyard/

## Connect Vidyard to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vidyard by UsefulAPI, URL https://vidyard.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vidyard%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvidyard.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vidyard https://vidyard.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vidyard@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vidyard by UsefulAPI' https://vidyard.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vidyard --url https://vidyard.usefulapi.io/mcp`, then `codex mcp login vidyard`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vidyard by UsefulAPI, URL https://vidyard.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vidyard by UsefulAPI, URL https://vidyard.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vidyard.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vidyard API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Vidyard → **Admin → API Tokens**. Use the token for the folder you want to work in: it only reaches what its role may do there. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our Vidyard players mention pricing in the description?
- List the videos that are still encoding.
- Show the tags on the player called Q3 onboarding.
- Rename the player with UUID eQSsPVXinqGoesujP2Vteg to Q4 kickoff.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vidyard server only.

## Tools (24)

### Read only (18)

- `vidyard_list_accounts`: List accounts. List the Vidyard accounts this API token can reach, with the token's roles and permissions. Good first call to check the connection. The token value itself is never returned.
- `vidyard_list_organizations`: List organizations. List the organizations (folders) this token can access. Organization ids are needed by some other tools.
- `vidyard_get_organization`: Get an organization. Get one organization (folder) by id.
- `vidyard_list_roles`: List roles. List the roles in the account. Shows what the token's role may do.
- `vidyard_list_users`: List users. List users in the account, optionally filtered by team.
- `vidyard_list_hubs`: List hubs. List Vidyard hubs (branded video pages) in the account.
- `vidyard_list_players`: List players. List players (the shareable video pages that wrap a video) in the account. Use vidyard\_search\_players to filter by name or tag.
- `vidyard_search_players`: Search players. Search players by name, UUID, description, tags or internal notes. All filters combine with AND. Results are paginated.
- `vidyard_get_player`: Get a player. Get one player by id: name, description, status, embed and sharing settings.
- `vidyard_get_player_by_uuid`: Get a player by UUID. Get one player by its UUID.
- `vidyard_get_player_tags`: Get a player's tags. List the tags attached to one player.
- `vidyard_list_videos`: List videos. List videos in the account. A player wraps a video; use vidyard\_list\_players for the shareable page.
- `vidyard_get_video`: Get a video. Get one video by id: name, description, status and length.
- `vidyard_get_video_status`: Get a video's length and status. Get the current length of a video. Use it for a video still in progress.
- `vidyard_get_video_encoding_status`: Get a video's encoding status. Get the encoding status of a video after upload (is it ready to play).
- `vidyard_list_tags`: List tags. List tags, optionally filtered by name or by the id of the item they tag.
- `vidyard_list_tag_names`: List tag names. List distinct tag names that contain a search string.
- `vidyard_search_events`: Search events. Search interactive events (CTAs, overlays, popups) that belong to the organization.

### Changes data (2)

- `vidyard_update_player`: Update a player. Change a player's name or description. Other fields are left as they are. Use the player id from vidyard\_search\_players.
- `vidyard_create_tag`: Create a tag. Create a new tag and attach it to one player or uploader widget. New tags must use Player or UploaderWidget (Vidyard no longer accepts Video for new tags).

### Your UsefulAPI plan (4)

- `vidyard_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vidyard_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vidyard tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vidyard_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vidyard (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vidyard_cancel_subscription`: Cancel the paid plan. Cancel every paid Vidyard subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vidyard\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vidyard in Claude or ChatGPT?

Find players by name, tag or description. Check which videos are still encoding. Review hubs and the users in the account. Rename a player or change its description. Tag a player for a campaign. See [what you can do](https://usefulapi.io/vidyard/#uses) for the details.

### Is this an official Vidyard product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vidyard. The server calls the Vidyard API with your own Vidyard access, so it sees only the data that your account can see.

### How do I connect Vidyard to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vidyard by UsefulAPI** and the URL `https://vidyard.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vidyard API token**. Then turn on **Vidyard by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vidyard https://vidyard.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vidyard/#connect).

### How do I connect Vidyard to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vidyard by UsefulAPI** and the URL `https://vidyard.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vidyard API token**. Then install **Vidyard by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vidyard MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vidyard API token**. See [Before you connect](https://usefulapi.io/vidyard/#setup) for where to find it.

### Do I put my Vidyard key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vidyard API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vidyard credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vidyard API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vidyard.

### Can the AI change my Vidyard data?

Yes, if you approve it. 2 of the 20 Vidyard tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vidyard_usage_status` is free). They do not change the limits of the Vidyard API, which still apply. Each subscription covers this Vidyard server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vidyard_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vidyard_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vidyard_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vidyard tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vidyard_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vidyard MCP server page](https://usefulapi.io/vidyard/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
