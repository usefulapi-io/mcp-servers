# Captivate MCP server

> Read shows, episodes, media and download analytics; update episode text in Captivate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Captivate).

- Server URL: https://captivate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/captivate/

## Connect Captivate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Captivate by UsefulAPI, URL https://captivate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Captivate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcaptivate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http captivate https://captivate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install captivate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Captivate by UsefulAPI' https://captivate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add captivate --url https://captivate.usefulapi.io/mcp`, then `codex mcp login captivate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Captivate by UsefulAPI, URL https://captivate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Captivate by UsefulAPI, URL https://captivate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://captivate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Captivate user ID** and **Captivate API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in your Captivate dashboard, in the **API** section of your user settings. They are used only to call the API for you and to derive a private account id.

## Example requests

- How many downloads did my podcast get in the last 28 days?
- List my scheduled episodes and their publish dates.
- Which of my episodes has the most downloads of all time?
- Rewrite the shownotes of my latest episode to add a link to the sponsor.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Captivate server only.

## Tools (21)

### Read only (16)

- `captivate_get_user`: Get a user. Get a Captivate user profile by user id; without user\_id, the signed-in user.
- `captivate_list_user_shows`: List a user's shows. List the podcasts (shows) a user can access in any role; without user\_id, the signed-in user. Good first call to find show ids.
- `captivate_get_show`: Get a show. Get a podcast show by id: title, description, categories, artwork, status and settings.
- `captivate_get_show_feed`: Get a show RSS feed URL. Get the public RSS feed URL of a show.
- `captivate_list_episodes`: List episodes of a show. List the episodes of a show with their status, publish date, titles and shownotes, plus a total count. Returns 10 episodes per call by default: pass limit and offset (next\_offset from the reply) to read more.
- `captivate_list_scheduled_episodes`: List scheduled episodes. List the episodes of a show that are scheduled for a future publish date.
- `captivate_get_episode`: Get an episode. Get the full record of one episode by id.
- `captivate_get_media`: Get a media file. Get the record of one uploaded media (audio) file by id.
- `captivate_list_show_media`: List media of a show. List the uploaded media files of a show (20 per page) with totalCount.
- `captivate_get_overview_analytics`: Podcast overview analytics. Download analytics overview of a show for a date range, optionally with top episodes.
- `captivate_get_episode_overview_analytics`: Episode overview analytics. Download analytics overview of one episode for a date range.
- `captivate_get_average_analytics`: Podcast average downloads. Average downloads per interval of a show (default 28-day intervals).
- `captivate_get_total_analytics`: Podcast all-time downloads. All-time download total of a show.
- `captivate_get_episode_total_analytics`: Episode all-time downloads. All-time download total of one episode.
- `captivate_get_monthly_analytics`: Podcast monthly downloads. Month-by-month downloads of a show for the past 12 months.
- `captivate_get_episode_monthly_analytics`: Episode monthly downloads. Month-by-month downloads of one episode.

### Changes data (1)

- `captivate_update_episode`: Update an episode's text. WRITE. Change the text fields of an existing episode (title, shownotes, summary, subtitle). Only the fields you pass are sent. It does not publish, delete or change media.

### Your UsefulAPI plan (4)

- `captivate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `captivate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Captivate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `captivate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Captivate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `captivate_cancel_subscription`: Cancel the paid plan. Cancel every paid Captivate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run captivate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Captivate in Claude or ChatGPT?

Check the downloads of a show. Compare episodes. See what is scheduled. Fix the title or notes of an episode. Find the feed and media of a show. See [what you can do](https://usefulapi.io/captivate/#uses) for the details.

### Is this an official Captivate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Captivate. The server calls the Captivate API with your own Captivate access, so it sees only the data that your account can see.

### How do I connect Captivate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Captivate by UsefulAPI** and the URL `https://captivate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Captivate user ID** and **Captivate API token**. Then turn on **Captivate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http captivate https://captivate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/captivate/#connect).

### How do I connect Captivate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Captivate by UsefulAPI** and the URL `https://captivate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Captivate user ID** and **Captivate API token**. Then install **Captivate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Captivate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Captivate user ID** and **Captivate API token**. See [Before you connect](https://usefulapi.io/captivate/#setup) for where to find them.

### Do I put my Captivate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Captivate user ID** and **Captivate API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Captivate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Captivate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Captivate.

### Can the AI change my Captivate data?

Yes, if you approve it. 1 of the 17 Captivate tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`captivate_usage_status` is free). They do not change the limits of the Captivate API, which still apply. Each subscription covers this Captivate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `captivate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `captivate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `captivate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Captivate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `captivate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Captivate MCP server page](https://usefulapi.io/captivate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
