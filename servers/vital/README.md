# Vital MCP server

> Read wearables and lab health data — sleep, activity, workouts, timeseries, lab tests and orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vital).

- Server URL: https://vital.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vital/

## Connect Vital to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vital by UsefulAPI, URL https://vital.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vital%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvital.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vital https://vital.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vital@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vital by UsefulAPI' https://vital.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vital --url https://vital.usefulapi.io/mcp`, then `codex mcp login vital`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vital by UsefulAPI, URL https://vital.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vital by UsefulAPI, URL https://vital.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vital.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vital API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your key in the Vital / Junction dashboard → **Settings → API keys**, and pick the region that key belongs to (US, EU, or Sandbox). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show sleep from the last seven days for the first user in my account.
- Show workouts from the past two weeks for the first user in my account.
- Which wearables or fitness apps has the first user in my account connected?
- What lab tests do we offer, and which orders are still pending?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Vital server only.

## Tools (25)

### Read only (19)

- `vital_list_users`: List users. List all Vital users in your team, paginated.
- `vital_get_user`: Get user. Get a single Vital user by their Vital user\_id.
- `vital_resolve_user`: Resolve user by client\_user\_id. Look up a Vital user by your own client\_user\_id (the stable id you assigned).
- `vital_get_user_connected_providers`: Get user's connected providers. List the wearables/data sources (providers) a user has connected.
- `vital_get_user_latest_info`: Get user's latest info. Get the latest device/app info reported for a user.
- `vital_list_providers`: List supported providers. List all providers (wearables/data sources) Vital supports.
- `vital_get_sleep`: Sleep. Get sleep summaries for a user over a date range.
- `vital_get_activity`: Activity. Get activity summaries for a user over a date range.
- `vital_get_workouts`: Workouts. Get workouts summaries for a user over a date range.
- `vital_get_body`: Body. Get body summaries for a user over a date range.
- `vital_get_meal`: Meal. Get meal summaries for a user over a date range.
- `vital_get_menstrual_cycle`: Menstrual cycle. Get menstrual cycle summaries for a user over a date range.
- `vital_get_profile`: Profile. Get a user's profile summary (height, and other static attributes).
- `vital_get_timeseries`: Get timeseries data. Get timeseries data points for a user and resource over a date range. Supported resources: heartrate, hrv, glucose, blood\_pressure, blood\_oxygen, steps, respiratory\_rate, body\_weight, body\_fat, distance, water, vo2\_max, stress\_level, mindfulness\_minutes, calories\_active, calories\_basal, floors\_climbed, caffeine, cholesterol.
- `vital_list_lab_tests`: List lab tests. List the lab tests available/configured for your team.
- `vital_get_lab_test`: Get lab test. Get a single lab test by id.
- `vital_list_orders`: List orders. List lab-test orders with filters, paginated.
- `vital_get_order`: Get order. Get a single lab-test order by id.
- `vital_get_order_results`: Get order results. Get the lab-test results for an order.

### Changes data (2)

- `vital_create_user`: Create user. Creates a Vital user record (additive). Returns the Vital user\_id.
- `vital_create_link_token`: Create link token. Creates a short-lived Link token to connect a user's wearable/provider (no health data is modified).

### Your UsefulAPI plan (4)

- `vital_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vital_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vital tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vital_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vital (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vital_cancel_subscription`: Cancel the paid plan. Cancel every paid Vital subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vital\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vital in Claude or ChatGPT?

Check which wearables a user has connected. Review sleep, activity and workouts for a user. Read wearable timeseries and body summaries. Find a user by id or list your team's users. Check which lab tests you offer. Create a user and a link token for a wearable. See [what you can do](https://usefulapi.io/vital/#uses) for the details.

### Is this an official Vital product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vital. The server calls the Vital API with your own Vital access, so it sees only the data that your account can see.

### How do I connect Vital to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vital by UsefulAPI** and the URL `https://vital.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vital API key** and **Region**. Then turn on **Vital by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vital https://vital.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vital/#connect).

### How do I connect Vital to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vital by UsefulAPI** and the URL `https://vital.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vital API key** and **Region**. Then install **Vital by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vital MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vital API key** and **Region**. See [Before you connect](https://usefulapi.io/vital/#setup) for where to find them.

### Do I put my Vital key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vital API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vital credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vital API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vital.

### Can the AI change my Vital data?

Yes, if you approve it. 2 of the 21 Vital tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vital_usage_status` is free). They do not change the limits of the Vital API, which still apply. Each subscription covers this Vital server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vital_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vital_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vital_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vital tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vital_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vital MCP server page](https://usefulapi.io/vital/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
