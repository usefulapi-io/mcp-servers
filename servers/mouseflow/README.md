# Mouseflow MCP server

> Read session recordings, funnels, forms, feedback surveys and heatmap pages in Mouseflow. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mouseflow).

- Server URL: https://mouseflow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mouseflow/

## Connect Mouseflow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mouseflow by UsefulAPI, URL https://mouseflow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mouseflow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmouseflow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mouseflow https://mouseflow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mouseflow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mouseflow by UsefulAPI' https://mouseflow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mouseflow --url https://mouseflow.usefulapi.io/mcp`, then `codex mcp login mouseflow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mouseflow by UsefulAPI, URL https://mouseflow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mouseflow by UsefulAPI, URL https://mouseflow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mouseflow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mouseflow account email**, **Mouseflow API key** and **Mouseflow data center**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the API key and your endpoint in Mouseflow under **API Keys**. The key has the same rights as your user, so use a dedicated user if you can. Your key is sent to Mouseflow on each call, as HTTP Basic authentication requires. Revoke the key in Mouseflow to stop access.

## Example requests

- Which recorded sessions on our checkout page had a friction score above 2.5 last week?
- Show the conversion funnel report for our signup funnel for November.
- What did customers answer in our post-purchase feedback survey this month?
- Which form on our site has the most abandonment, and which one should we fix first?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mouseflow server only.

## Tools (23)

### Read only (19)

- `mouseflow_list_websites`: List websites. List the websites (tracked sites) in the Mouseflow account, with their ids, URLs and recording status. Start here to get a website id.
- `mouseflow_get_website`: Get a website. Get one website's settings and recording configuration by id.
- `mouseflow_list_account_users`: List account users. List the users on the Mouseflow account (names, emails and roles). Read-only.
- `mouseflow_list_recordings`: List session recordings. List recorded sessions for a website, with optional filters: date range, free-text search, tags, variables, starred or watched, friction score, entry/exit/funnel page paths and visit length. Use limit and offset to page.
- `mouseflow_get_recording`: Get a session recording. Get the details of one recorded session.
- `mouseflow_list_live_sessions`: List live sessions. List visitors who are on the site now, or whose visit is still being processed. This list cannot be filtered.
- `mouseflow_list_recording_tags`: List recording tags. List the tags used on the website's recordings. Use them as the tags filter of mouseflow\_list\_recordings.
- `mouseflow_list_recording_variables`: List recording variables. List the custom variables recorded on the website's sessions. Use them as the vars filter of mouseflow\_list\_recordings.
- `mouseflow_list_heatmap_pages`: List heatmap pages. List the heatmap pages of a website, optionally for one URL and one segment (browser, country, device, visitor type, referrer).
- `mouseflow_list_heatmap_page_urls`: List heatmap page URLs. List only the page URLs that have heatmap data for a website.
- `mouseflow_list_funnels`: List funnels. List the conversion funnels defined on a website (names, ids and steps).
- `mouseflow_get_funnel_report`: Get a funnel report. Get the report for one conversion funnel over an optional date range.
- `mouseflow_list_forms`: List forms. List the forms tracked on a website for form analytics (names, ids and URLs).
- `mouseflow_get_form_report`: Get a form report. Get the report for one form over an optional date range.
- `mouseflow_list_feedback_surveys`: List feedback surveys. List the feedback surveys defined on a website (names, ids and status).
- `mouseflow_get_feedback_survey`: Get a feedback survey. Get the details of one feedback survey.
- `mouseflow_list_feedback_responses`: List feedback responses. List the answers a feedback survey received, optionally within a date range.
- `mouseflow_list_journeys`: List journeys. List the journey analytics setups of a website (names, ids and focus pages).
- `mouseflow_get_journey`: Get a journey. Get one journey's definition and its settings.

### Your UsefulAPI plan (4)

- `mouseflow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mouseflow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mouseflow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mouseflow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mouseflow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mouseflow_cancel_subscription`: Cancel the paid plan. Cancel every paid Mouseflow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mouseflow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mouseflow in Claude or ChatGPT?

Find sessions that match a friction or page filter. See which visitors are on the site now. Measure a conversion funnel. Find the forms that lose visitors. Read the answers to a feedback survey. Review heatmap pages and journeys. See [what you can do](https://usefulapi.io/mouseflow/#uses) for the details.

### Is this an official Mouseflow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mouseflow. The server calls the Mouseflow API with your own Mouseflow access, so it sees only the data that your account can see.

### How do I connect Mouseflow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mouseflow by UsefulAPI** and the URL `https://mouseflow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mouseflow account email**, **Mouseflow API key** and **Mouseflow data center**. Then turn on **Mouseflow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mouseflow https://mouseflow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mouseflow/#connect).

### How do I connect Mouseflow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mouseflow by UsefulAPI** and the URL `https://mouseflow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mouseflow account email**, **Mouseflow API key** and **Mouseflow data center**. Then install **Mouseflow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mouseflow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mouseflow account email**, **Mouseflow API key** and **Mouseflow data center**. See [Before you connect](https://usefulapi.io/mouseflow/#setup) for where to find them.

### Do I put my Mouseflow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mouseflow account email**, **Mouseflow API key** and **Mouseflow data center**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mouseflow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mouseflow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mouseflow.

### Can the AI change my Mouseflow data?

All 19 Mouseflow tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mouseflow_usage_status` is free). They do not change the limits of the Mouseflow API, which still apply. Each subscription covers this Mouseflow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mouseflow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mouseflow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mouseflow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mouseflow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mouseflow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mouseflow MCP server page](https://usefulapi.io/mouseflow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
