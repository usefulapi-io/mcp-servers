# Homerun MCP server

> Read Homerun vacancies, applications, notes and tags; move an application to a stage or add a note. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Homerun).

- Server URL: https://homerun.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/homerun/

## Connect Homerun to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Homerun by UsefulAPI, URL https://homerun.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Homerun%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhomerun.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http homerun https://homerun.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install homerun@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Homerun by UsefulAPI' https://homerun.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add homerun --url https://homerun.usefulapi.io/mcp`, then `codex mcp login homerun`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Homerun by UsefulAPI, URL https://homerun.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Homerun by UsefulAPI, URL https://homerun.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://homerun.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Homerun API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Homerun → **Settings → Integrations** (the Public API needs a plan that includes it). Give the key only the scopes you need: vacancies:read, job-applications:read, job-application-notes:read, tags:read and job-application-tags:read for reading; add job-applications:write and job-application-notes:write only if you want to move candidates between stages or add notes. Your key is used only to call the Homerun API on your behalf; it is never shown to anyone.

## Example requests

- Which of our job vacancies are currently published?
- How many applications came in for the barista vacancy?
- Show the details and notes on the newest job application.
- Show the hiring stages and application counts for the barista vacancy.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Homerun server only.

## Tools (13)

### Read only (7)

- `homerun_list_vacancies`: List vacancies. List job vacancies (draft, private, public, ...) with title, status, type, location type and expiry. Optionally include location, department, hiring stages (their ids are what homerun\_move\_application\_to\_stage needs), salary indication and the candidate count. GET /vacancies (scope vacancies:read).
- `homerun_get_vacancy`: Get vacancy. One vacancy by id with description, location, department, hiring stages (id + name), salary indication, candidate count and the public job and application-form URLs. GET /vacancies/{vacancy\_id} (scope vacancies:read).
- `homerun_list_applications`: List applications (candidates). List job applications, newest page first as the API orders them. Each item has name, e-mail, vacancy id, current stage (id + name), rating, created/hired dates and disqualified flag. Personal data: no phone number, date of birth, photo or files are returned here; ask for one application with homerun\_get\_application. Filter by vacancy, stage name or disqualified state and page through; do not use it to export all candidates. GET /job-applications (scope job-applications:read).
- `homerun_get_application`: Get application (candidate). One job application in full: contact details (name, e-mail, phone, city, country), links, experience/education, current stage, rating, sources and file names (notes: use homerun\_list\_notes). Date of birth, photo URL and file download links are never returned. Optionally include the answers to the application-form questions. Personal data: fetch only the candidate you need. GET /job-applications/{job\_application\_id} (scope job-applications:read).
- `homerun_list_notes`: List application notes. List the notes on one application: id, author display name, text, sensitive flag and timestamps. GET /job-applications/{job\_application\_id}/notes (scope job-application-notes:read).
- `homerun_list_tags`: List tags. List the company's candidate tags (id + name). GET /tags (scope tags:read).
- `homerun_list_application_tags`: List an application's tags. The tags attached to one application. GET /job-applications/{job\_application\_id}/tags (scope job-application-tags:read).

### Changes data (2)

- `homerun_move_application_to_stage`: Move application to a stage. WRITE: move ONE application to another hiring stage of its vacancy (PATCH with only the stage id; nothing else on the application changes). Get stage ids from homerun\_get\_vacancy. Homerun's own automations for that stage may run (for example automatic e-mails configured in Homerun); this tool sends no e-mail itself and does not reject or delete anyone. PATCH /job-applications/{job\_application\_id} (scope job-applications:write).
- `homerun_add_note`: Add a note to an application. WRITE: add ONE note (1-2000 characters) to one application. It becomes visible to the hiring team in Homerun and cannot be removed with this server. display\_name is free text shown as the author. Nothing is sent to the candidate. POST /job-applications/{job\_application\_id}/notes (scope job-application-notes:write).

### Your UsefulAPI plan (4)

- `homerun_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `homerun_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Homerun tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `homerun_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Homerun (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `homerun_cancel_subscription`: Cancel the paid plan. Cancel every paid Homerun subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run homerun\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Homerun in Claude or ChatGPT?

List your vacancies and check which are published. See the hiring stages and candidate count of a vacancy. Review applications and their current stage. Read the notes and tags on an application. Move an application to a stage or add a note. See [what you can do](https://usefulapi.io/homerun/#uses) for the details.

### Is this an official Homerun product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Homerun. The server calls the Homerun API with your own Homerun access, so it sees only the data that your account can see.

### How do I connect Homerun to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Homerun by UsefulAPI** and the URL `https://homerun.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Homerun API key**. Then turn on **Homerun by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http homerun https://homerun.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/homerun/#connect).

### How do I connect Homerun to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Homerun by UsefulAPI** and the URL `https://homerun.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Homerun API key**. Then install **Homerun by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Homerun MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Homerun API key**. See [Before you connect](https://usefulapi.io/homerun/#setup) for where to find it.

### Do I put my Homerun key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Homerun API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Homerun credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Homerun API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Homerun.

### Can the AI change my Homerun data?

Yes, if you approve it. 2 of the 9 Homerun tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`homerun_usage_status` is free). They do not change the limits of the Homerun API, which still apply. Each subscription covers this Homerun server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `homerun_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `homerun_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `homerun_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Homerun tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `homerun_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Homerun MCP server page](https://usefulapi.io/homerun/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
