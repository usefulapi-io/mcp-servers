# Listen Notes MCP server

> Search podcasts and episodes, read shows and transcripts, and create playlists in Listen Notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Listen Notes).

- Server URL: https://listen-notes.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/listen-notes/

## Connect Listen Notes to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Listen Notes by UsefulAPI, URL https://listen-notes.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Listen%20Notes%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flisten-notes.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http listen-notes https://listen-notes.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install listen-notes@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Listen Notes by UsefulAPI' https://listen-notes.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add listen-notes --url https://listen-notes.usefulapi.io/mcp`, then `codex mcp login listen-notes`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Listen Notes by UsefulAPI, URL https://listen-notes.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Listen Notes by UsefulAPI, URL https://listen-notes.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://listen-notes.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Listen Notes API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Listen Notes **API dashboard**. Your key is used only to call the Listen Notes API on your behalf and to derive a private account id; it is never shown to anyone. Your plan (FREE or PRO) sets the search depth and the quota.

## Example requests

- Find the five most recent podcast episodes that mention 'supply chain' and list their shows.
- Which podcasts are similar to the show with id I passed you, and what are their genres?
- Find the episode titled 'Hiring Your First Engineer' and show its publish date and length.
- How many transcript minutes would episode X cost to transcribe on my account?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Listen Notes server only.

## Tools (30)

### Read only (24)

- `listennotes_search`: Search podcasts and episodes. Full-text search of podcasts, episodes or curated lists. Filter by date, language, region, genre or length. FREE plan shows 30 results per query; use offset to page.
- `listennotes_typeahead`: Typeahead suggestions. Short search suggestions for partial text, with optional podcast and genre matches.
- `listennotes_search_episode_titles`: Search episode titles. Find episodes by title text, optionally inside one podcast. Use this when you know a title.
- `listennotes_trending_searches`: Trending searches. Search terms that are trending now on Listen Notes.
- `listennotes_related_searches`: Related searches. Search terms related to a query. PRO and ENTERPRISE plans only.
- `listennotes_spellcheck`: Spell check a search. Suggested spelling for a search term. PRO and ENTERPRISE plans only.
- `listennotes_get_podcast`: Get a podcast. Get one podcast by id: title, publisher, description, RSS, language, episode count and recent episodes.
- `listennotes_podcasts_by_domain`: Podcasts by publisher domain. Podcasts whose publisher uses a website domain, e.g. example.com.
- `listennotes_get_podcast_audience`: Podcast audience. Audience demographics for a podcast (where the API provides them).
- `listennotes_get_podcast_recommendations`: Similar podcasts. Podcasts similar to one podcast.
- `listennotes_best_podcasts`: Best podcasts by genre. Ranked list of best podcasts, optionally by genre, region or language.
- `listennotes_just_listen`: Random episode. One random podcast episode, for discovery.
- `listennotes_get_episode`: Get an episode. Get one episode by id: title, description, audio URL, length, publish date, podcast and link. Set show\_transcript to 1 to include a transcript when the API has one.
- `listennotes_get_episode_recommendations`: Similar episodes. Episodes similar to one episode.
- `listennotes_list_curated_podcasts`: List curated podcast lists. Curated podcast lists made by Listen Notes and its partners.
- `listennotes_get_curated_podcast`: Get a curated podcast list. One curated podcast list with its podcasts.
- `listennotes_get_genres`: List genres. Podcast genres with ids, for use in search and best-podcast filters.
- `listennotes_get_regions`: List regions. Countries and regions supported for best-podcast and search filters.
- `listennotes_get_languages`: List languages. Podcast languages supported by the search and filter parameters.
- `listennotes_estimate_transcript`: Estimate a transcript cost. Estimate what an on-demand transcript of one episode costs on this account, before any transcription starts. This tool does not start a transcription.
- `listennotes_get_transcript`: Get a transcript. Status and download links of an episode transcript on this account. It reads only; it never starts a transcription.
- `listennotes_list_transcripts`: List completed transcripts. Completed episode transcripts on this account, one page at a time.
- `listennotes_list_playlists`: List playlists. Playlists this API account created or joined. Joined playlists may be read-only.
- `listennotes_get_playlist`: Get a playlist. One playlist with its episodes or podcasts.

### Changes data (2)

- `listennotes_create_playlist`: Create a playlist. Create an empty playlist owned by this API account. Name is required. Visibility defaults to public.
- `listennotes_add_playlist_item`: Add an item to a playlist. Add one episode or one podcast to a playlist owned by this API account. Give exactly one of episode\_id or podcast\_id.

### Your UsefulAPI plan (4)

- `listennotes_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `listennotes_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Listen Notes tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `listennotes_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Listen Notes (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `listennotes_cancel_subscription`: Cancel the paid plan. Cancel every paid Listen Notes subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run listennotes\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Listen Notes in Claude or ChatGPT?

Search episodes and podcasts by keyword. Find an episode by its title. Find podcasts similar to a show. Estimate a transcript before it starts. Build a playlist of episodes. See [what you can do](https://usefulapi.io/listen-notes/#uses) for the details.

### Is this an official Listen Notes product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Listen Notes. The server calls the Listen Notes API with your own Listen Notes access, so it sees only the data that your account can see.

### How do I connect Listen Notes to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Listen Notes by UsefulAPI** and the URL `https://listen-notes.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Listen Notes API key**. Then turn on **Listen Notes by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http listen-notes https://listen-notes.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/listen-notes/#connect).

### How do I connect Listen Notes to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Listen Notes by UsefulAPI** and the URL `https://listen-notes.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Listen Notes API key**. Then install **Listen Notes by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Listen Notes MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Listen Notes API key**. See [Before you connect](https://usefulapi.io/listen-notes/#setup) for where to find it.

### Do I put my Listen Notes key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Listen Notes API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Listen Notes credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Listen Notes API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Listen Notes.

### Can the AI change my Listen Notes data?

Yes, if you approve it. 2 of the 26 Listen Notes tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`listennotes_usage_status` is free). They do not change the limits of the Listen Notes API, which still apply. Each subscription covers this Listen Notes server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `listennotes_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `listennotes_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `listennotes_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Listen Notes tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `listennotes_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Listen Notes MCP server page](https://usefulapi.io/listen-notes/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
