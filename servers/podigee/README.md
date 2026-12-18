# Podigee MCP server

> Read podcasts, episodes, analytics and contributors; create and update episodes in Podigee. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Podigee).

- Server URL: https://podigee.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/podigee/

## Connect Podigee to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Podigee by UsefulAPI, URL https://podigee.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Podigee%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpodigee.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http podigee https://podigee.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install podigee@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Podigee by UsefulAPI' https://podigee.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add podigee --url https://podigee.usefulapi.io/mcp`, then `codex mcp login podigee`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Podigee by UsefulAPI, URL https://podigee.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Podigee by UsefulAPI, URL https://podigee.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://podigee.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Podigee API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Podigee → **My account → API**. The key is only used to call the Podigee API on your behalf and to derive a private account id; it is never shown to anyone. The account must have API access on its plan.

## Example requests

- Which of my podcasts had the most downloads last month?
- List the unpublished episodes of my show and their titles.
- Show the analytics of my latest episode for the last 30 days.
- Who are the contributors of my podcast?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Podigee server only.

## Tools (19)

### Read only (13)

- `podigee_get_account`: Get account. Show the Podigee user behind the API key: id, email, locale, country, plan and impression balance. Good first call to confirm the key works.
- `podigee_list_podcasts`: List podcasts. List the podcasts this key can access: id, title, subtitle, language, feeds, episode count and last publication date.
- `podigee_get_podcast`: Get podcast. Get one podcast: title, description, language, categories, feeds, publication state and analytics package.
- `podigee_get_podcast_overview`: Get podcast overview. Unique audience and totals for a podcast over a date interval.
- `podigee_get_podcast_analytics`: Get podcast analytics. Downloads and listening analytics for a podcast over time, per bucket. Needs the Analytics API entitlement (HTTP 403 otherwise).
- `podigee_list_podcast_episode_analytics`: List episode analytics for a podcast. Downloads totals per episode for a podcast over a date interval, with paging. Needs the Analytics API entitlement.
- `podigee_list_analytics_sources`: List analytics sources. List the analytics sources (podigee\_audio, podigee\_video, spotify, youtube) of a podcast, each with its state (for example available or not\_connected).
- `podigee_list_episodes`: List episodes. List episodes, optionally for one podcast, with filters for publication state, type, search text and sort order.
- `podigee_get_episode`: Get episode. Get one episode: title, description, show notes, number, season, publication time, duration, chapter marks and cover image.
- `podigee_get_episode_analytics`: Get episode analytics. Downloads and listening analytics for one episode over time. Needs the Analytics API entitlement (HTTP 403 otherwise).
- `podigee_list_contributors`: List contributors. List the contributors (hosts, guests, crew) of a podcast. Use their ids in episode contributor\_ids.
- `podigee_list_text_snippets`: List text snippets. List the reusable text snippets of a podcast (for example standard show-note blocks).
- `podigee_get_production`: Get production. Get one production (encoding job): its state, files, audio duration and the episode it belongs to.

### Changes data (2)

- `podigee_create_episode`: Create episode. Create an episode record in a podcast with the fields given. This changes the account's data.
- `podigee_update_episode`: Update episode. Update the given fields of one episode, including its publication time. Fields left out stay unchanged. This changes public episode data.

### Your UsefulAPI plan (4)

- `podigee_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `podigee_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Podigee tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `podigee_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Podigee (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `podigee_cancel_subscription`: Cancel the paid plan. Cancel every paid Podigee subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run podigee\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Podigee in Claude or ChatGPT?

Compare podcasts by audience and downloads. Review downloads per episode. Find unpublished episodes. Create an episode record. Change an episode's publication time. See [what you can do](https://usefulapi.io/podigee/#uses) for the details.

### Is this an official Podigee product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Podigee. The server calls the Podigee API with your own Podigee access, so it sees only the data that your account can see.

### How do I connect Podigee to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Podigee by UsefulAPI** and the URL `https://podigee.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Podigee API key**. Then turn on **Podigee by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http podigee https://podigee.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/podigee/#connect).

### How do I connect Podigee to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Podigee by UsefulAPI** and the URL `https://podigee.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Podigee API key**. Then install **Podigee by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Podigee MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Podigee API key**. See [Before you connect](https://usefulapi.io/podigee/#setup) for where to find it.

### Do I put my Podigee key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Podigee API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Podigee credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Podigee API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Podigee.

### Can the AI change my Podigee data?

Yes, if you approve it. 2 of the 15 Podigee tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`podigee_usage_status` is free). They do not change the limits of the Podigee API, which still apply. Each subscription covers this Podigee server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `podigee_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `podigee_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `podigee_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Podigee tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `podigee_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Podigee MCP server page](https://usefulapi.io/podigee/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
