# Bitly MCP server

> Shorten links; read bitlinks, click totals, QR code scans and plan limits in Bitly. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bitly).

- Server URL: https://bitly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bitly/

## Connect Bitly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bitly by UsefulAPI, URL https://bitly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bitly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbitly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bitly https://bitly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bitly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bitly by UsefulAPI' https://bitly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bitly --url https://bitly.usefulapi.io/mcp`, then `codex mcp login bitly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bitly by UsefulAPI, URL https://bitly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bitly by UsefulAPI, URL https://bitly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bitly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bitly generic access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Bitly → **Settings → Developer settings** (Generate token). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Shorten https://example.com/spring-sale and tell me the bitlink.
- Which of our bitlinks got the most clicks this month?
- How many scans did our spring QR code get last week?
- How close are we to our plan's monthly link limit?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bitly server only.

## Tools (17)

### Read only (12)

- `bitly_get_user`: Get the signed-in user. Return the Bitly user that owns the access token (login, name, default group).
- `bitly_list_organizations`: List organizations. List the Bitly organizations this user belongs to.
- `bitly_get_plan_limits`: Get plan limits. Return the monthly plan limits and usage for an organization (API calls, short links, custom back-halves, redirects).
- `bitly_list_groups`: List groups. List the Bitly groups (workspaces) the user can see, optionally in one organization.
- `bitly_get_group`: Get a group. Return one Bitly group with its settings and organization.
- `bitly_list_group_bitlinks`: List bitlinks in a group. List the bitlinks (short links) in a group, newest first, with filters. Page with search\_after from the last result.
- `bitly_get_group_clicks`: Get group clicks over time. Return click counts for every link in a group, bucketed by unit.
- `bitly_get_bitlink`: Get a bitlink. Return one bitlink: its long URL, title, tags, archive state and creation time.
- `bitly_get_bitlink_clicks`: Get bitlink clicks over time. Return click counts for one bitlink, bucketed by unit.
- `bitly_get_bitlink_clicks_summary`: Get a bitlink click total. Return the total clicks for one bitlink over a window.
- `bitly_get_qr_code`: Get a QR code. Return one Bitly QR code: its destination, design and short link.
- `bitly_get_qr_code_scans_summary`: Get QR code scan total. Return the total scans for one QR code over a window.

### Changes data (1)

- `bitly_shorten_link`: Shorten a link. Shorten a long URL into a bitlink. Without force\_new\_link, Bitly returns the existing bitlink for the same URL. With force\_new\_link=true, each call creates another bitlink, so do not retry it.

### Your UsefulAPI plan (4)

- `bitly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bitly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bitly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bitly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bitly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bitly_cancel_subscription`: Cancel the paid plan. Cancel every paid Bitly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bitly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bitly in Claude or ChatGPT?

Shorten a long link for a campaign. Find the clicks of the best links. Count the scans of a QR code. Check the plan limits of an organization. See [what you can do](https://usefulapi.io/bitly/#uses) for the details.

### Is this an official Bitly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bitly. The server calls the Bitly API with your own Bitly access, so it sees only the data that your account can see.

### How do I connect Bitly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bitly by UsefulAPI** and the URL `https://bitly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bitly generic access token**. Then turn on **Bitly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bitly https://bitly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bitly/#connect).

### How do I connect Bitly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bitly by UsefulAPI** and the URL `https://bitly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bitly generic access token**. Then install **Bitly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bitly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bitly generic access token**. See [Before you connect](https://usefulapi.io/bitly/#setup) for where to find it.

### Do I put my Bitly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bitly generic access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bitly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bitly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bitly.

### Can the AI change my Bitly data?

Yes, if you approve it. 1 of the 13 Bitly tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bitly_usage_status` is free). They do not change the limits of the Bitly API, which still apply. Each subscription covers this Bitly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bitly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bitly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bitly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bitly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bitly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bitly MCP server page](https://usefulapi.io/bitly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
