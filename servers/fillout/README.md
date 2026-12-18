# Fillout MCP server

> Read Fillout forms and submissions, export responses, and create submissions and webhooks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fillout).

- Server URL: https://fillout.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fillout/

## Connect Fillout to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fillout by UsefulAPI, URL https://fillout.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fillout%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffillout.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fillout https://fillout.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fillout@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fillout by UsefulAPI' https://fillout.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fillout --url https://fillout.usefulapi.io/mcp`, then `codex mcp login fillout`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fillout by UsefulAPI, URL https://fillout.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fillout by UsefulAPI, URL https://fillout.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fillout.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fillout API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in Fillout → **Settings → Developer** (available on every plan, including Free). Pick **EU** only if your account is hosted on Fillout's EU agent. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many responses did my customer survey form get last month?
- Show the latest 10 submissions on my contact form.
- Which forms do I have in my account, and what questions does each one ask?
- Export all responses from my event signup form.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fillout server only.

## Tools (13)

### Read only (6)

- `fillout_list_forms`: List forms. List every form in the Fillout account — each form's name and formId. Start here to find the formId the other tools need.
- `fillout_get_form`: Get form questions and metadata. Fetch one form's metadata: every question (id, name, type), calculations, URL parameters, scheduling and payment fields, and quiz settings. Use the question ids to read answers or to create submissions.
- `fillout_list_submissions`: List submissions. List one page of a form's submissions (answers to every question, calculations, URL parameters, scheduling, payments, quiz score, login email), filtered by date range, status or free-text search. Offset pagination: the response carries totalResponses and pageCount.
- `fillout_get_submission`: Get one submission. Fetch a single submission by id, with every answer.
- `fillout_count_submissions`: Count submissions. Count a form's submissions matching the same filters as fillout\_list\_submissions (date range, status, search) without pulling the answers — e.g. 'how many responses this week?' or 'how many partial submissions?'. Reads totalResponses from GET /forms/{formId}/submissions with limit=1.
- `fillout_export_submissions`: Export submissions. Fetch many submissions in one call by walking the offset pagination (150 per page, paced under Fillout's 5 requests/second limit), up to max\_submissions. Same filters as fillout\_list\_submissions. Use this for analysis across a whole response set; the result says whether it was truncated. Fillout: GET /forms/{formId}/submissions (repeated). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (3)

- `fillout_create_submissions`: Create submissions. Create up to 10 new submissions on a form, as if respondents had filled it in — e.g. to import responses collected elsewhere. Each submission needs its question answers (question ids from fillout\_get\_form); URL parameters, scheduling, payments, login email and timestamps are optional. Creates real records that trigger the form's integrations.
- `fillout_create_webhook`: Create a submission webhook. Subscribe a URL to a form's new submissions: Fillout will POST each submission (same shape as a fillout\_list\_submissions entry) to it. Returns the webhook id — keep it, it is the only handle for removing the webhook later.
- `fillout_remove_webhook`: Remove a submission webhook. Stop a webhook from receiving submissions. Recoverable: create it again with fillout\_create\_webhook (it gets a new id).

### Your UsefulAPI plan (4)

- `fillout_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fillout_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fillout tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fillout_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fillout (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fillout_cancel_subscription`: Cancel the paid plan. Cancel every paid Fillout subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fillout\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fillout in Claude or ChatGPT?

List your forms and the questions they ask. Count responses in a date range. Read the latest submissions. Export responses of a form and sum them up. Import responses or manage a submission webhook. See [what you can do](https://usefulapi.io/fillout/#uses) for the details.

### Is this an official Fillout product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fillout. The server calls the Fillout API with your own Fillout access, so it sees only the data that your account can see.

### How do I connect Fillout to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fillout by UsefulAPI** and the URL `https://fillout.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fillout API key** and **Region**. Then turn on **Fillout by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fillout https://fillout.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fillout/#connect).

### How do I connect Fillout to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fillout by UsefulAPI** and the URL `https://fillout.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fillout API key** and **Region**. Then install **Fillout by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fillout MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fillout API key** and **Region**. See [Before you connect](https://usefulapi.io/fillout/#setup) for where to find them.

### Do I put my Fillout key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fillout API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fillout credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fillout API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fillout.

### Can the AI change my Fillout data?

Yes, if you approve it. 3 of the 9 Fillout tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fillout_usage_status` is free). They do not change the limits of the Fillout API, which still apply. Each subscription covers this Fillout server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fillout_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fillout_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fillout_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fillout tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fillout_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fillout MCP server page](https://usefulapi.io/fillout/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
