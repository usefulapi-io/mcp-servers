# mailfloss MCP server

> Verify email addresses one at a time or in batches, and read job and usage reports in mailfloss. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by mailfloss).

- Server URL: https://mailfloss.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailfloss/

## Connect mailfloss to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name mailfloss by UsefulAPI, URL https://mailfloss.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=mailfloss%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailfloss.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailfloss https://mailfloss.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailfloss@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'mailfloss by UsefulAPI' https://mailfloss.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailfloss --url https://mailfloss.usefulapi.io/mcp`, then `codex mcp login mailfloss`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name mailfloss by UsefulAPI, URL https://mailfloss.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name mailfloss by UsefulAPI, URL https://mailfloss.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailfloss.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **mailfloss API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in the mailfloss dashboard under **Developers → API keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Verify sarah@example.com before I add her to the newsletter.
- Verify these 40 addresses as a batch and tell me which ones are undeliverable.
- How many verification credits do I have left this month?
- Is my Klaviyo connection still working?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this mailfloss server only.

## Tools (19)

### Read only (11)

- `mailfloss_get_batch_status`: Get batch job status. Get the status and progress of a batch verification job. Free. Uses GET /v1/batch-verify/{id}/status.
- `mailfloss_get_batch_results`: Get batch job results. Read the per-address verdicts of a batch verification job. Free. The vendor's documented response shows no cursor field, so next is optional and only for a cursor the vendor returns. Uses GET /v1/batch-verify/{id}/results.
- `mailfloss_list_jobs`: List verification jobs. List verification jobs (batch, CSV, widget, API or integration cleanups) with their state and verdict counts. Filter by source or status. Free. Uses GET /v1/jobs.
- `mailfloss_get_job`: Get a verification job. Get one verification job with its verdict counts and the per-reason breakdown (only when completed). Free. Uses GET /v1/jobs/{id}.
- `mailfloss_get_usage_report`: Get usage report. Get verified-email totals for a period (this week, this month, this year or lifetime), with per-status and per-reason counts. The breakdowns are null for lifetime. Optionally scope to one connection. Free. Uses GET /v1/reports/usage.
- `mailfloss_get_organization`: Get organization. Get the organization behind the key: name, status, plan type, credits left, usage and entitlements. Free. Good first call to check the connection. Uses GET /v1/organization.
- `mailfloss_get_account`: Get account. Get the account profile and notification settings for the key's owner. Free. Uses GET /v1/account.
- `mailfloss_list_integrations`: List email platforms. List the email platforms (ESPs) this organization can connect, with a summary of its connections. For one connection's status, use mailfloss\_get\_connection. Free. Uses GET /v1/integrations.
- `mailfloss_get_integration`: Get an email platform. Get one email platform's details and its connections for this organization. Free. Uses GET /v1/integrations/{type}.
- `mailfloss_get_connection`: Get an email platform connection. Get one connection to an email platform: status, settings and checks. Free. Uses GET /v1/integrations/{type}/connections/{id}.
- `mailfloss_list_keywords`: List keyword rules. List a connection's keyword rules: the blacklist (block) or whitelist (allow) of words and addresses. Free. Uses GET /v1/integrations/{type}/connections/{id}/keywords/{list}.

### Changes data (4)

- `mailfloss_verify_email`: Verify one email (1 credit). Verify one email address in real time. Returns status (passed, undeliverable, risky or unknown), reason, and flags for role, disposable and free addresses. Costs 1 credit per call. Uses GET /v1/verify.
- `mailfloss_start_batch_verification`: Start batch verification (1 credit per address). Start a background job that verifies a list of emails. Costs 1 credit per address and cannot be undone except by cancelling the job (unprocessed credits are refunded). Returns the job id; follow it with mailfloss\_get\_batch\_status and read verdicts with mailfloss\_get\_batch\_results. Uses POST /v1/batch-verify.
- `mailfloss_cancel_batch`: Cancel a batch job. Stop a batch verification job. Unprocessed credits are refunded. Cancelling a job that is already stopped does no harm. Uses POST /v1/batch-verify/{id}/cancel.
- `mailfloss_test_connection`: Test an email platform connection. Run the vendor's credential health check on a connection, to see whether its stored ESP credentials still work. Free. Uses POST /v1/integrations/{type}/connections/{id}/test.

### Your UsefulAPI plan (4)

- `mailfloss_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailfloss_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the mailfloss tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailfloss_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for mailfloss (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailfloss_cancel_subscription`: Cancel the paid plan. Cancel every paid mailfloss subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailfloss\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with mailfloss in Claude or ChatGPT?

Verify one address before you add it. Verify a whole list as a background job. Check credits and verified totals. Check that an email platform connection still works. Review keyword block and allow rules. See [what you can do](https://usefulapi.io/mailfloss/#uses) for the details.

### Is this an official mailfloss product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by mailfloss. The server calls the mailfloss API with your own mailfloss access, so it sees only the data that your account can see.

### How do I connect mailfloss to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **mailfloss by UsefulAPI** and the URL `https://mailfloss.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **mailfloss API key**. Then turn on **mailfloss by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailfloss https://mailfloss.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailfloss/#connect).

### How do I connect mailfloss to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **mailfloss by UsefulAPI** and the URL `https://mailfloss.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **mailfloss API key**. Then install **mailfloss by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted mailfloss MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **mailfloss API key**. See [Before you connect](https://usefulapi.io/mailfloss/#setup) for where to find it.

### Do I put my mailfloss key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **mailfloss API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my mailfloss credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the mailfloss API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in mailfloss.

### Can the AI change my mailfloss data?

Yes, if you approve it. 4 of the 15 mailfloss tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailfloss_usage_status` is free). They do not change the limits of the mailfloss API, which still apply. Each subscription covers this mailfloss server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailfloss_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailfloss_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailfloss_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a mailfloss tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailfloss_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [mailfloss MCP server page](https://usefulapi.io/mailfloss/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
