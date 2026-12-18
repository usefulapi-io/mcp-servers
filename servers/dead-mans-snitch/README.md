# Dead Man's Snitch MCP server

> Read Dead Man's Snitch monitors and status; create, tag, pause and unpause snitches. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dead Man's Snitch).

- Server URL: https://dead-mans-snitch.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dead-mans-snitch/

## Connect Dead Man's Snitch to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dead Man's Snitch by UsefulAPI, URL https://dead-mans-snitch.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dead%20Man's%20Snitch%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdead-mans-snitch.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dead-mans-snitch https://dead-mans-snitch.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dead-mans-snitch@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dead Man'\''s Snitch by UsefulAPI' https://dead-mans-snitch.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dead-mans-snitch --url https://dead-mans-snitch.usefulapi.io/mcp`, then `codex mcp login dead-mans-snitch`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dead Man's Snitch by UsefulAPI, URL https://dead-mans-snitch.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dead Man's Snitch by UsefulAPI, URL https://dead-mans-snitch.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dead-mans-snitch.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dead Man's Snitch API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key on the **API Keys** page of your Dead Man's Snitch account (the API needs a paid plan). A separate key for this connection makes it easy to revoke. Your key is used only to call the Dead Man's Snitch API on your behalf; it is never shown to anyone.

## Example requests

- Which of my scheduled job monitors are failing or late?
- Show details of my nightly backup monitor.
- List my monitors tagged 'backups' and how often each should check in.
- Pause the monitor for my nightly backup job.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dead Man's Snitch server only.

## Tools (12)

### Read only (2)

- `deadmanssnitch_list_snitches`: List snitches. List the snitches (cron/heartbeat monitors) of the account with status (pending, healthy, failed, errored, paused), interval, alert type, tags and last check-in. Tokens are masked (the token is also the check-in secret); pass the masked token or the name to the other snitch tools. The API has no paging: all snitches come back. Optionally filter by tags (must have all) or status.
- `deadmanssnitch_get_snitch`: Get snitch. One snitch with its full details, including the check-in URL (https://nosnch.in/\<token\>). The check-in URL is a secret: anyone who has it can check in and so silence the alert; share it only where the job runs.

### Changes data (6)

- `deadmanssnitch_create_snitch`: Create snitch. WRITE: create a new snitch (monitor). Returns it with its check-in URL (https://nosnch.in/\<token\>), which the job must call on every run; keep it secret. Fails with 402 when the plan's snitch limit is reached.
- `deadmanssnitch_update_snitch`: Update snitch. WRITE: change a snitch. Only the fields you pass change. `tags` REPLACES the whole tag list (use deadmanssnitch\_add\_tags to add) and `alert_email` replaces the alert recipients (an empty list = all team members). Returns the updated snitch with the token masked.
- `deadmanssnitch_add_tags`: Add tags. WRITE: add one or more tags to a snitch, keeping the existing ones. Returns the snitch's full tag list.
- `deadmanssnitch_remove_tag`: Remove tag. WRITE: remove one tag from a snitch (the snitch itself is untouched). Returns the remaining tags.
- `deadmanssnitch_pause_snitch`: Pause snitch. WRITE: pause a snitch, which SILENCES its alerts: a job that stops running goes unnoticed while it is paused. `until` says when alerting resumes: 'healthy' (default: on the next healthy check-in), 'unpaused' (stays paused until deadmanssnitch\_unpause\_snitch) or a future ISO 8601 time. A snitch that has never checked in (pending) cannot be paused.
- `deadmanssnitch_unpause_snitch`: Unpause snitch. WRITE: resume alerting for a paused snitch (safe on a snitch that is not paused).

### Your UsefulAPI plan (4)

- `deadmanssnitch_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `deadmanssnitch_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dead Man's Snitch tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `deadmanssnitch_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dead Man's Snitch (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `deadmanssnitch_cancel_subscription`: Cancel the paid plan. Cancel every paid Dead Man's Snitch subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run deadmanssnitch\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dead Man's Snitch in Claude or ChatGPT?

Find monitors that are failing or late. Look at the details of one monitor. Create a monitor for a new scheduled job. Pause or unpause a monitor during maintenance. Change a monitor or sort monitors with tags. See [what you can do](https://usefulapi.io/dead-mans-snitch/#uses) for the details.

### Is this an official Dead Man's Snitch product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dead Man's Snitch. The server calls the Dead Man's Snitch API with your own Dead Man's Snitch access, so it sees only the data that your account can see.

### How do I connect Dead Man's Snitch to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dead Man's Snitch by UsefulAPI** and the URL `https://dead-mans-snitch.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Dead Man's Snitch API key**. Then turn on **Dead Man's Snitch by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dead-mans-snitch https://dead-mans-snitch.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dead-mans-snitch/#connect).

### How do I connect Dead Man's Snitch to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dead Man's Snitch by UsefulAPI** and the URL `https://dead-mans-snitch.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Dead Man's Snitch API key**. Then install **Dead Man's Snitch by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dead Man's Snitch MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Dead Man's Snitch API key**. See [Before you connect](https://usefulapi.io/dead-mans-snitch/#setup) for where to find it.

### Do I put my Dead Man's Snitch key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dead Man's Snitch API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dead Man's Snitch credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dead Man's Snitch API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Dead Man's Snitch.

### Can the AI change my Dead Man's Snitch data?

Yes, if you approve it. 6 of the 8 Dead Man's Snitch tools can create or change data. The other 2 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`deadmanssnitch_usage_status` is free). They do not change the limits of the Dead Man's Snitch API, which still apply. Each subscription covers this Dead Man's Snitch server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `deadmanssnitch_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `deadmanssnitch_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `deadmanssnitch_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dead Man's Snitch tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `deadmanssnitch_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dead Man's Snitch MCP server page](https://usefulapi.io/dead-mans-snitch/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
