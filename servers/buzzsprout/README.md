# Buzzsprout MCP server

> Read podcasts, episodes, downloads and team access; create and update episodes in Buzzsprout. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Buzzsprout).

- Server URL: https://buzzsprout.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/buzzsprout/

## Connect Buzzsprout to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Buzzsprout by UsefulAPI, URL https://buzzsprout.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Buzzsprout%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbuzzsprout.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http buzzsprout https://buzzsprout.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install buzzsprout@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Buzzsprout by UsefulAPI' https://buzzsprout.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add buzzsprout --url https://buzzsprout.usefulapi.io/mcp`, then `codex mcp login buzzsprout`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Buzzsprout by UsefulAPI, URL https://buzzsprout.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Buzzsprout by UsefulAPI, URL https://buzzsprout.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://buzzsprout.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buzzsprout API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Buzzsprout → **Profile → API**. Your token is used only to call the Buzzsprout API on your behalf and to derive a private account id; it is never shown to anyone. Your Buzzsprout role (owner, admin or editor) limits what the tools can change.

## Example requests

- Which of my podcasts got the most downloads last week?
- List the episodes of my show and tell me which ones are still private.
- How many people downloaded episode 42 yesterday, and from which countries?
- Create a private draft episode called 'Summer Q&A' and set its show notes.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Buzzsprout server only.

## Tools (13)

### Read only (7)

- `buzzsprout_list_podcasts`: List podcasts. List the podcasts this Buzzsprout account can access, with their numeric ids, titles, RSS feed URL and artwork. Call this first to find a podcast\_id.
- `buzzsprout_get_podcast`: Get a podcast. Get one podcast by id: title, description, author, categories, language, timezone, website, contact email and RSS feed URL.
- `buzzsprout_list_episodes`: List episodes. List a podcast's episodes, newest first. Includes private, scheduled and still-processing episodes; check the private flag and duration (-1 means still processing).
- `buzzsprout_get_episode`: Get an episode. Get one episode: title, description, audio or video URL, published\_at, duration, episode and season numbers, visibility and total downloads.
- `buzzsprout_list_podcast_downloads`: Downloads by episode for one day. List the episodes of one podcast that had downloads on one calendar day, with the download count per episode. Dates are podcast-local, YYYY-MM-DD. Returns an empty list for a quiet day.
- `buzzsprout_get_episode_downloads`: Download details for one episode and day. List the individual download records for one episode on one calendar day: podcast app, device type, country, region and city. Paginated: follow next\_page while has\_more is true. Raw user agents and listener identities are not returned.
- `buzzsprout_list_team`: List team members. List the people with Buzzsprout login access to one podcast, with their role (owner, admin or editor). Needs an admin or owner token; editors get HTTP 403.

### Changes data (2)

- `buzzsprout_create_episode`: Create an episode. Create a new episode on a podcast. The episode is PRIVATE unless private is false; a private episode is not published to listeners. Attach audio or video afterwards in Buzzsprout (the upload API is not part of this tool).
- `buzzsprout_update_episode`: Update an episode. Change fields of an existing episode. Set private to false to PUBLISH it (listeners can then download it); set private to true to UNPUBLISH it. Only the fields you pass change. The current explicit flag is kept unless you pass explicit.

### Your UsefulAPI plan (4)

- `buzzsprout_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `buzzsprout_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Buzzsprout tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `buzzsprout_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Buzzsprout (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `buzzsprout_cancel_subscription`: Cancel the paid plan. Cancel every paid Buzzsprout subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run buzzsprout\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Buzzsprout in Claude or ChatGPT?

Check downloads for one episode on a day. Review the episode list. Draft a private episode. Publish or unpublish an episode. Check who has access to a podcast. See [what you can do](https://usefulapi.io/buzzsprout/#uses) for the details.

### Is this an official Buzzsprout product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Buzzsprout. The server calls the Buzzsprout API with your own Buzzsprout access, so it sees only the data that your account can see.

### How do I connect Buzzsprout to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Buzzsprout by UsefulAPI** and the URL `https://buzzsprout.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Buzzsprout API token**. Then turn on **Buzzsprout by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http buzzsprout https://buzzsprout.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/buzzsprout/#connect).

### How do I connect Buzzsprout to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Buzzsprout by UsefulAPI** and the URL `https://buzzsprout.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Buzzsprout API token**. Then install **Buzzsprout by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Buzzsprout MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Buzzsprout API token**. See [Before you connect](https://usefulapi.io/buzzsprout/#setup) for where to find it.

### Do I put my Buzzsprout key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Buzzsprout API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Buzzsprout credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Buzzsprout API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Buzzsprout.

### Can the AI change my Buzzsprout data?

Yes, if you approve it. 2 of the 9 Buzzsprout tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`buzzsprout_usage_status` is free). They do not change the limits of the Buzzsprout API, which still apply. Each subscription covers this Buzzsprout server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `buzzsprout_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `buzzsprout_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `buzzsprout_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Buzzsprout tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `buzzsprout_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Buzzsprout MCP server page](https://usefulapi.io/buzzsprout/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
