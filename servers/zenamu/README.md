# Zenamu MCP server

> List classes, workshops and clients; grant passes or credits to clients in Zenamu. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zenamu).

- Server URL: https://zenamu.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zenamu/

## Connect Zenamu to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zenamu by UsefulAPI, URL https://zenamu.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zenamu%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzenamu.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zenamu https://zenamu.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zenamu@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zenamu by UsefulAPI' https://zenamu.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zenamu --url https://zenamu.usefulapi.io/mcp`, then `codex mcp login zenamu`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zenamu by UsefulAPI, URL https://zenamu.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zenamu by UsefulAPI, URL https://zenamu.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zenamu.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zenamu public API key (zen_pub_…)** and **Zenamu secret API key (zen_live_…)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both keys in Zenamu admin → **Settings → General info → API keys**. The secret key needs the Ultimate plan. Your secret key also identifies your account here, so keep it private. Keys are used only to call the API on your behalf; they are never shown to anyone.

## Example requests

- What classes do we have next week, and which are canceled?
- Which lecturers are teaching the workshops this month?
- Show me the clients with the lowest entry-pass balances.
- Grant 3 entry passes to client 123 with no email, in our 10-entry pass group.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zenamu server only.

## Tools (12)

### Read only (6)

- `zenamu_list_classes`: List classes. List the published schedule of the studio for a date range (YYYY-MM-DD, studio time zone, max 366 days). Returns classes and course sessions (read eventType), with times, lecturerIds, locationId, pricing options and seat capacity when requested. Canceled events are included with isCanceled=true.
- `zenamu_list_workshops`: List workshops. List the studio's public workshops (standalone events such as retreats and intensives) for a date range (YYYY-MM-DD, max 366 days). Each workshop has its own address and pricing. Canceled workshops are excluded.
- `zenamu_list_lecturers`: List lecturers. List the studio's lecturers with name, photo and bio. Use it to turn the lecturerIds from classes and workshops into names. Contact details are never returned.
- `zenamu_list_places`: List places. List the studio's physical locations with name and address. Use it to turn the locationId from classes into an address. Archived places are excluded.
- `zenamu_list_clients`: List clients. List every active client of the studio with contact details, credit and entry-pass balances, pass balances per pass group, make-up sessions and booking totals. Returns personal data. Needs the secret key and the Ultimate plan. Archived and blocked clients are excluded.
- `zenamu_list_pass_groups`: List pass groups. List the studio's entry-pass groups (active and archived) with their id, name and state. Use an id as passGroupId when granting passes. Needs the secret key and the Ultimate plan.

### Changes data (2)

- `zenamu_grant_credits`: Grant credits to a client. WRITE: adds credits to one client's account and returns the new balance. Changes what the client owes or holds. Not idempotent: a retry after an unclear failure can grant twice, so check the balance first with zenamu\_list\_clients. sendEmail=true emails the client.
- `zenamu_grant_passes`: Grant entry passes to a client. WRITE: adds entry passes to one client's account in a pass group and returns the new balance in that group. Changes what the client holds. Not idempotent: a retry after an unclear failure can grant twice, so check the balance first with zenamu\_list\_clients. Omit passGroupId for the studio's default group. sendEmail=true emails the client.

### Your UsefulAPI plan (4)

- `zenamu_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zenamu_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zenamu tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zenamu_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zenamu (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zenamu_cancel_subscription`: Cancel the paid plan. Cancel every paid Zenamu subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zenamu\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zenamu in Claude or ChatGPT?

Check the class schedule for a date range. Review the workshops and who teaches them. Find clients with low entry-pass balances. Grant entry passes or credits to a client. See [what you can do](https://usefulapi.io/zenamu/#uses) for the details.

### Is this an official Zenamu product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zenamu. The server calls the Zenamu API with your own Zenamu access, so it sees only the data that your account can see.

### How do I connect Zenamu to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zenamu by UsefulAPI** and the URL `https://zenamu.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zenamu public API key (zen_pub_…)** and **Zenamu secret API key (zen_live_…)**. Then turn on **Zenamu by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zenamu https://zenamu.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zenamu/#connect).

### How do I connect Zenamu to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zenamu by UsefulAPI** and the URL `https://zenamu.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zenamu public API key (zen_pub_…)** and **Zenamu secret API key (zen_live_…)**. Then install **Zenamu by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zenamu MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zenamu public API key (zen_pub_…)** and **Zenamu secret API key (zen_live_…)**. See [Before you connect](https://usefulapi.io/zenamu/#setup) for where to find them.

### Do I put my Zenamu key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zenamu public API key (zen_pub_…)** and **Zenamu secret API key (zen_live_…)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zenamu credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zenamu API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zenamu.

### Can the AI change my Zenamu data?

Yes, if you approve it. 2 of the 8 Zenamu tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zenamu_usage_status` is free). They do not change the limits of the Zenamu API, which still apply. Each subscription covers this Zenamu server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zenamu_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zenamu_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zenamu_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zenamu tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zenamu_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zenamu MCP server page](https://usefulapi.io/zenamu/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
