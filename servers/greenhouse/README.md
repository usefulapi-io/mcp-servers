# Greenhouse MCP server

> Read jobs, candidates, applications, interviews, scorecards and offers in Greenhouse. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Greenhouse).

- Server URL: https://greenhouse.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/greenhouse/

## Connect Greenhouse to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Greenhouse by UsefulAPI, URL https://greenhouse.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Greenhouse%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgreenhouse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http greenhouse https://greenhouse.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install greenhouse@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Greenhouse by UsefulAPI' https://greenhouse.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add greenhouse --url https://greenhouse.usefulapi.io/mcp`, then `codex mcp login greenhouse`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Greenhouse by UsefulAPI, URL https://greenhouse.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Greenhouse by UsefulAPI, URL https://greenhouse.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://greenhouse.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Greenhouse Client ID** and **Greenhouse Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Greenhouse, open **Configure → Dev Center → API Credential Management**, click **Create new API credentials** and choose **Harvest V3 (OAuth)**. Allow only the endpoints you want this server to read. The client secret is shown once. The optional user id sets whose permissions apply; leave it empty to use the credential's service user.

## Example requests

- Which jobs are open right now, and how many applications does each one have?
- Show the candidates who applied to the Senior Engineer job this month.
- List the interviews scheduled for next week with their stages.
- Which offers were sent in the last 30 days and what is their status?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Greenhouse server only.

## Tools (18)

### Read only (14)

- `greenhouse_list_jobs`: List jobs. List jobs in the Greenhouse account, template jobs included, with status and dates. Start here to get job ids.
- `greenhouse_list_departments`: List departments. List the departments of the account.
- `greenhouse_list_offices`: List offices. List the offices of the account.
- `greenhouse_list_application_stages`: List application stages. List the interview stages of the hiring pipeline, with their ids.
- `greenhouse_list_rejection_reasons`: List rejection reasons. List the rejection reasons configured for applications.
- `greenhouse_list_sources`: List sources. List the candidate sources (where candidates came from).
- `greenhouse_list_users`: List users. List the users of the account, active and deactivated. Greenhouse limits this list to Site Admins; other users get an empty list or a refusal.
- `greenhouse_list_candidates`: List candidates. List candidates and prospects, one record per person, page by page. For free-text or job filters, use greenhouse\_search\_candidates.
- `greenhouse_search_candidates`: Search candidates. Search candidates and prospects by free text, job, tag or person id. Returns one result per person.
- `greenhouse_list_applications`: List applications. List applications page by page. For filters by job, candidate or stage, use greenhouse\_search\_applications.
- `greenhouse_search_applications`: Search applications. Search applications by job, candidate, interview stage, source or referrer.
- `greenhouse_list_scorecards`: List scorecards. List interview scorecards submitted for applications.
- `greenhouse_list_interviews`: List interviews. List scheduled interviews.
- `greenhouse_list_offers`: List offers. List job offers, with status and dates.

### Your UsefulAPI plan (4)

- `greenhouse_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `greenhouse_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Greenhouse tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `greenhouse_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Greenhouse (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `greenhouse_cancel_subscription`: Cancel the paid plan. Cancel every paid Greenhouse subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run greenhouse\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Greenhouse in Claude or ChatGPT?

See open jobs and their applications. Find a candidate and their applications. Review interviews, stages and scorecards. Track job offers and their status. Look up the setup lists of the account. See [what you can do](https://usefulapi.io/greenhouse/#uses) for the details.

### Is this an official Greenhouse product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Greenhouse. The server calls the Greenhouse API with your own Greenhouse access, so it sees only the data that your account can see.

### How do I connect Greenhouse to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Greenhouse by UsefulAPI** and the URL `https://greenhouse.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Greenhouse Client ID** and **Greenhouse Client Secret**. Then turn on **Greenhouse by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http greenhouse https://greenhouse.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/greenhouse/#connect).

### How do I connect Greenhouse to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Greenhouse by UsefulAPI** and the URL `https://greenhouse.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Greenhouse Client ID** and **Greenhouse Client Secret**. Then install **Greenhouse by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Greenhouse MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Greenhouse Client ID** and **Greenhouse Client Secret**. See [Before you connect](https://usefulapi.io/greenhouse/#setup) for where to find them.

### Do I put my Greenhouse key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Greenhouse Client ID** and **Greenhouse Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Greenhouse credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Greenhouse API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Greenhouse.

### Can the AI change my Greenhouse data?

All 14 Greenhouse tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`greenhouse_usage_status` is free). They do not change the limits of the Greenhouse API, which still apply. Each subscription covers this Greenhouse server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `greenhouse_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `greenhouse_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `greenhouse_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Greenhouse tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `greenhouse_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Greenhouse MCP server page](https://usefulapi.io/greenhouse/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
