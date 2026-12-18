# RSS.com MCP server

> Read podcasts and episodes; create and edit episodes, chapters and transcripts in RSS.com. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RSS.com).

- Server URL: https://rss-com.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rss-com/

## Connect RSS.com to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RSS.com by UsefulAPI, URL https://rss-com.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RSS.com%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frss-com.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rss-com https://rss-com.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rss-com@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RSS.com by UsefulAPI' https://rss-com.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rss-com --url https://rss-com.usefulapi.io/mcp`, then `codex mcp login rss-com`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RSS.com by UsefulAPI, URL https://rss-com.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RSS.com by UsefulAPI, URL https://rss-com.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rss-com.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RSS.com API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in RSS.com under **API Access** (up to 10 keys). API access needs the Max plan, or Podcast Networks on older subscriptions. The key is sent only to api.rss.com on your behalf and is never shown to anyone.

## Example requests

- List my podcasts and their draft episodes.
- Create a draft episode with these show notes and add three chapters.
- Publish episode 42 as soon as its audio has finished processing.
- Generate a transcript for my latest episode in SRT format.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this RSS.com server only.

## Tools (32)

### Read only (12)

- `rsscom_list_podcasts`: List podcasts. List the podcasts on the account with their ids, titles, language, cover and timestamps. Start here to get a podcast\_id.
- `rsscom_get_podcast`: Get a podcast. Get one podcast by id: title, language, cover, redirect URL, hibernation state and timestamps.
- `rsscom_list_episodes`: List episodes. List the episodes of a podcast, newest or oldest first, optionally filtered by status (draft, scheduled, published) or a search string.
- `rsscom_get_episode`: Get an episode. Get one episode: title, notes, status, schedule and publish times, audio and video URLs, processing state and assigned keywords.
- `rsscom_list_chapters`: List chapters. List the chapters of an episode with start time, duration, title and link. RSS API: GET .../episodes/{episode\_id}/chapters.
- `rsscom_list_soundbites`: List soundbites. List the soundbites (short promo clips) of an episode with start time, duration and title. RSS API: GET .../episodes/{episode\_id}/soundbites.
- `rsscom_list_midrolls`: List midroll ad breaks. List the midroll ad break positions of an episode. RSS API: GET .../episodes/{episode\_id}/midrolls.
- `rsscom_get_transcript`: Get a transcript. Get the transcript of an episode: the text, its format (vtt, srt or txt) and its publishing status. RSS API: GET .../episodes/{episode\_id}/transcript.
- `rsscom_list_keywords`: List keywords. List the keywords of a podcast with their ids. Use the ids in keyword\_ids when you create or edit an episode.
- `rsscom_search_locations`: Search locations. Search the location list by text (at least 3 characters). Returns location ids for the location fields.
- `rsscom_list_categories`: List Apple categories. List the Apple Podcasts category ids and names.
- `rsscom_list_txt_records`: List TXT records. List the DNS TXT records registered for a podcast (for example, a verification record).

### Changes data (16)

- `rsscom_create_episode`: Create an episode. Create one draft episode on a podcast. It is not published until rsscom\_publish\_episode sets a schedule. Creates one episode per call.
- `rsscom_edit_episode`: Edit an episode. Change the fields you pass on one episode; fields you leave out stay as they are. Does not change the guid.
- `rsscom_publish_episode`: Publish an episode. Publish an episode by setting its schedule. With no time, it uses the current time, so the episode publishes as soon as transcoding finishes. RSS API: PATCH .../episodes/{episode\_id} with schedule\_datetime.
- `rsscom_unschedule_episode`: Unschedule an episode. Remove the publish schedule from an episode so it is no longer set to publish. RSS API: PATCH .../episodes/{episode\_id} with schedule\_datetime null.
- `rsscom_create_chapter`: Create a chapter. Add one chapter to an episode at a start time with a duration, both in milliseconds. RSS API: POST .../episodes/{episode\_id}/chapters.
- `rsscom_edit_chapter`: Edit a chapter. Change the fields you pass on one chapter. RSS API: PATCH .../episodes/{episode\_id}/chapters/{chapter\_id}.
- `rsscom_create_soundbite`: Create a soundbite. Add one soundbite clip to an episode: start time, duration and title, all in one call. RSS API: POST .../episodes/{episode\_id}/soundbites.
- `rsscom_edit_soundbite`: Edit a soundbite. Change the fields you pass on one soundbite. RSS API: PATCH .../episodes/{episode\_id}/soundbites/{soundbite\_id}.
- `rsscom_create_midroll`: Create a midroll ad break. Add one midroll ad break to an episode at a start time. RSS API: POST .../episodes/{episode\_id}/midrolls.
- `rsscom_edit_midroll`: Move a midroll ad break. Move one midroll ad break to a new start time. RSS API: PATCH .../episodes/{episode\_id}/midrolls/{midroll\_id}.
- `rsscom_save_transcript`: Save a transcript. Replace the transcript of an episode with the text you pass (vtt, srt or txt). The previous transcript is overwritten. RSS API: PUT .../episodes/{episode\_id}/transcript.
- `rsscom_generate_transcript`: Generate a transcript. Start automatic transcript generation for an episode from its audio, as vtt or srt. Higher quality takes longer. Check rsscom\_get\_transcript first if one already exists. RSS API: POST .../episodes/{episode\_id}/transcript/generate.
- `rsscom_create_keyword`: Create a keyword. Add one keyword to a podcast. Returns its id for keyword\_ids.
- `rsscom_create_txt_record`: Create a TXT record. Add one TXT record value to a podcast, with an optional purpose such as verify.
- `rsscom_edit_txt_record`: Edit a TXT record. Change the value or purpose of one TXT record.
- `rsscom_create_presigned_upload`: Create an upload URL. Get a one-time upload URL for an audio or image file. Send the file with one HTTP PUT to the returned url, using the expected\_mime as Content-Type. Then pass the returned id as audio\_upload\_id or cover\_upload\_id. Multipart uploads are not in this tool. RSS API: POST .../assets/presigned-uploads.

### Your UsefulAPI plan (4)

- `rsscom_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rsscom_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RSS.com tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rsscom_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RSS.com (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rsscom_cancel_subscription`: Cancel the paid plan. Cancel every paid RSS.com subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rsscom\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RSS.com in Claude or ChatGPT?

Review episodes by status. Draft an episode with notes and keywords. Add chapters and soundbites to an episode. Publish an episode when its audio is ready. Generate or save a transcript. See [what you can do](https://usefulapi.io/rss-com/#uses) for the details.

### Is this an official RSS.com product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RSS.com. The server calls the RSS.com API with your own RSS.com access, so it sees only the data that your account can see.

### How do I connect RSS.com to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RSS.com by UsefulAPI** and the URL `https://rss-com.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **RSS.com API key**. Then turn on **RSS.com by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rss-com https://rss-com.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rss-com/#connect).

### How do I connect RSS.com to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RSS.com by UsefulAPI** and the URL `https://rss-com.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **RSS.com API key**. Then install **RSS.com by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RSS.com MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **RSS.com API key**. See [Before you connect](https://usefulapi.io/rss-com/#setup) for where to find it.

### Do I put my RSS.com key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RSS.com API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my RSS.com credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the RSS.com API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in RSS.com.

### Can the AI change my RSS.com data?

Yes, if you approve it. 16 of the 28 RSS.com tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rsscom_usage_status` is free). They do not change the limits of the RSS.com API, which still apply. Each subscription covers this RSS.com server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rsscom_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rsscom_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rsscom_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RSS.com tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rsscom_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RSS.com MCP server page](https://usefulapi.io/rss-com/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
