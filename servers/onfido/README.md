# Onfido MCP server

> Create and read Onfido applicants, documents, checks and reports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Onfido).

- Server URL: https://onfido.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/onfido/

## Connect Onfido to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Onfido by UsefulAPI, URL https://onfido.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Onfido%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fonfido.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http onfido https://onfido.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install onfido@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Onfido by UsefulAPI' https://onfido.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add onfido --url https://onfido.usefulapi.io/mcp`, then `codex mcp login onfido`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Onfido by UsefulAPI, URL https://onfido.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Onfido by UsefulAPI, URL https://onfido.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://onfido.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Onfido API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Onfido → **Settings → API tokens**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the identity checks for applicant ID applicant-1042 and their results.
- List the applicants in our account and tell me how many there are.
- Show which reports passed or failed for identity check ID check-1042.
- Add a new applicant named John Brown with the email john.brown@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Onfido server only.

## Tools (18)

### Read only (12)

- `onfido_list_applicants`: List applicants. List applicant (person) records in the Onfido account, paginated.
- `onfido_get_applicant`: Get applicant. Retrieve a single applicant record by id.
- `onfido_list_documents`: List documents. List the identity documents uploaded for an applicant (metadata only).
- `onfido_get_document`: Get document. Retrieve a single document's metadata by id.
- `onfido_list_checks`: List checks. List the verification checks run for an applicant (results/status, read-only).
- `onfido_get_check`: Get check. Retrieve a single check (status + report ids + result) by id.
- `onfido_list_reports`: List reports. List the individual reports that make up a check (document, facial similarity, watchlist, …).
- `onfido_get_report`: Get report. Retrieve a single report (detailed breakdown + result) by id.
- `onfido_list_workflow_runs`: List workflow runs. List Onfido Studio workflow runs (status/output, read-only — does NOT start a run).
- `onfido_get_workflow_run`: Get workflow run. Retrieve a single Studio workflow run (status, output, task history) by id.
- `onfido_list_live_photos`: List live photos. List the live photos captured for an applicant (metadata only).
- `onfido_list_live_videos`: List live videos. List the live videos captured for an applicant (metadata only).

### Changes data (2)

- `onfido_create_applicant`: Create applicant. Creates an applicant (person) record in Onfido. Onfido API: POST /applicants. Creates a PII record only — runs NO verification check and costs nothing.
- `onfido_update_applicant`: Update applicant. Updates an applicant's details (reversible; runs no verification).

### Your UsefulAPI plan (4)

- `onfido_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `onfido_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Onfido tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `onfido_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Onfido (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `onfido_cancel_subscription`: Cancel the paid plan. Cancel every paid Onfido subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run onfido\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Onfido in Claude or ChatGPT?

Check the verification checks of an applicant. See which reports passed or failed in a check. Review the documents and photos of an applicant. Follow Onfido Studio workflow runs. Add or correct an applicant record. See [what you can do](https://usefulapi.io/onfido/#uses) for the details.

### Is this an official Onfido product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Onfido. The server calls the Onfido API with your own Onfido access, so it sees only the data that your account can see.

### How do I connect Onfido to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Onfido by UsefulAPI** and the URL `https://onfido.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Onfido API token**. Then turn on **Onfido by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http onfido https://onfido.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/onfido/#connect).

### How do I connect Onfido to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Onfido by UsefulAPI** and the URL `https://onfido.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Onfido API token**. Then install **Onfido by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Onfido MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Onfido API token**. See [Before you connect](https://usefulapi.io/onfido/#setup) for where to find it.

### Do I put my Onfido key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Onfido API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Onfido credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Onfido API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Onfido.

### Can the AI change my Onfido data?

Yes, if you approve it. 2 of the 14 Onfido tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`onfido_usage_status` is free). They do not change the limits of the Onfido API, which still apply. Each subscription covers this Onfido server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `onfido_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `onfido_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `onfido_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Onfido tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `onfido_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Onfido MCP server page](https://usefulapi.io/onfido/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
