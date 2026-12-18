# BounceBan MCP server

> Check BounceBan credits, verify emails and read asynchronous bulk verification results. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BounceBan).

- Server URL: https://bounceban.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bounceban/

## Connect BounceBan to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BounceBan by UsefulAPI, URL https://bounceban.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BounceBan%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbounceban.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bounceban https://bounceban.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bounceban@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BounceBan by UsefulAPI' https://bounceban.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bounceban --url https://bounceban.usefulapi.io/mcp`, then `codex mcp login bounceban`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BounceBan by UsefulAPI, URL https://bounceban.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BounceBan by UsefulAPI, URL https://bounceban.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bounceban.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BounceBan API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find or create a key in **BounceBan → API → Settings**. Paste only the key, without a Bearer prefix. Connecting only reads your credit balance and rate limits. Verification tools require confirmation and can spend BounceBan credits. All keys in an account share credits, rate limits and any optional IP whitelist; per-key expiry and credit quotas also apply. If a key is rejected, check API Settings and verify your account email. Changing the key creates a separate UsefulAPI billing identity.

## Example requests

- Check my BounceBan verification credits and rate limits.
- Verify this email and read the existing task if it is still pending.
- Submit a list for bulk verification and check its progress.
- Read a page of deliverable results from a completed bulk task.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BounceBan server only.

## Tools (10)

### Read only (4)

- `bounceban_account`: Read BounceBan credits and rate limits. Read verification credit balance and account rate limits without starting verification. Limits and credit balance are shared across the account's API keys.
- `bounceban_single_status`: Read a BounceBan single verification. Read an existing single verification ID without spending verification credits. Returns success, verifying or queue. Honor try\_again\_at when provided; poll no more than 10 times for an ID within 5 minutes, then stop. Results remain available for 90 days. This tool never starts another verification.
- `bounceban_bulk_status`: Read BounceBan bulk task progress. Read progress and aggregate results of an existing bulk task. Does not start verification. Wait between polls and honor account rate limits. importing/verifying status is still pending; finished means the task has ended.
- `bounceban_bulk_results`: Read one page of BounceBan bulk results. Read up to 100 existing email results and a cursor for the next page. Results are retained for 90 days. No verification is started and no following page is fetched automatically. Omit state to get all processed results while a task is running; filtering by state can omit in-progress results. A pending response means wait and check the existing task later.

### Changes data (2)

- `bounceban_verify_email`: Start BounceBan email verification. Verify one email in regular mode. Costs verification credits on each request, including repeats, and requires confirm:true. Uses the standard API's 15-second result window; returns a final result or a queue/verifying task ID. Read that existing ID with bounceban\_single\_status later. Never resubmit simply because it is still pending. Basic-only mode can return unknown with score -1 for catch-all/SEG-protected addresses.
- `bounceban_create_bulk_verification`: Create a BounceBan bulk verification. Submit 1–1,000 emails for regular-mode asynchronous verification. Starts a task and can consume verification credits; requires confirm:true. Check the dashboard before resubmitting after a lost/invalid response. greylisting\_bypass:auto balances speed and accuracy; speed may yield more risky results; robust waits longer. No callbacks or automatic polling are configured.

### Your UsefulAPI plan (4)

- `bounceban_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bounceban_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BounceBan tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bounceban_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BounceBan (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bounceban_cancel_subscription`: Cancel the paid plan. Cancel every paid BounceBan subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bounceban\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BounceBan in Claude or ChatGPT?

Check credits and account limits. Verify a single contact address. Verify a contact list in bulk. Review an existing bulk task’s results. See [what you can do](https://usefulapi.io/bounceban/#uses) for the details.

### Is this an official BounceBan product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BounceBan. The server calls the BounceBan API with your own BounceBan access, so it sees only the data that your account can see.

### How do I connect BounceBan to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BounceBan by UsefulAPI** and the URL `https://bounceban.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BounceBan API key**. Then turn on **BounceBan by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bounceban https://bounceban.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bounceban/#connect).

### How do I connect BounceBan to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BounceBan by UsefulAPI** and the URL `https://bounceban.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BounceBan API key**. Then install **BounceBan by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BounceBan MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **BounceBan API key**. See [Before you connect](https://usefulapi.io/bounceban/#setup) for where to find it.

### Do I put my BounceBan key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BounceBan API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BounceBan credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BounceBan API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BounceBan.

### Can the AI change my BounceBan data?

Yes, if you approve it. 2 of the 6 BounceBan tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bounceban_usage_status` is free). They do not change the limits of the BounceBan API, which still apply. Each subscription covers this BounceBan server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bounceban_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bounceban_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bounceban_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BounceBan tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bounceban_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BounceBan MCP server page](https://usefulapi.io/bounceban/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
