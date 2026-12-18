# Submittable MCP server

> Read projects, forms, submissions, form entries, labels and team members in Submittable. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Submittable).

- Server URL: https://submittable.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/submittable/

## Connect Submittable to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Submittable by UsefulAPI, URL https://submittable.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Submittable%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsubmittable.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http submittable https://submittable.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install submittable@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Submittable by UsefulAPI' https://submittable.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add submittable --url https://submittable.usefulapi.io/mcp`, then `codex mcp login submittable`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Submittable by UsefulAPI, URL https://submittable.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Submittable by UsefulAPI, URL https://submittable.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://submittable.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Submittable organization API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An organization admin turns on API access under **More → Integrations → API Access**, then copies the **API key** (Access Token). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which submissions came in for our open grant project this week?
- List the submissions with status in\_progress and show who submitted each one.
- Show the answers in the latest form entry from this applicant.
- Which team members can review submissions for this project?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Submittable server only.

## Tools (15)

### Read only (11)

- `submittable_get_organization`: Get organization. Get the organization that the API key belongs to: name, domain, account status and team capacity. Good first call to confirm the connection.
- `submittable_list_projects`: List projects. List the organization's projects (calls for submissions) with their ids, names, start and end dates and live status. Use the `projectId` values in the other tools.
- `submittable_get_project`: Get project. Get one project by id: its name, dates, review stages, form ids and visibility settings.
- `submittable_list_forms`: List forms. List forms (the submission forms of projects). Filter by form `type` or by `projectId`. Use the form ids in the form-entry tools.
- `submittable_get_form`: Get form. Get one form by id: its name, type, fields and settings.
- `submittable_list_submissions`: List submissions. List submissions (one per submitter and project), with status, submitter name and email, title, labels and review stage. Filter by project, status, date and text. Submitter data is personal data: share it only as the user needs.
- `submittable_get_submission`: Get submission. Get one submission by id: status, submitter, title, labels, review stage and its form entries (the submitted answers and metadata).
- `submittable_get_entry`: Get form entry. Get one form entry by id: the answers a submitter gave on one form (initial, additional, internal, review or reference). Set `includeDrafts` to see unsent drafts.
- `submittable_list_form_entries`: List form entries. List the completed form entries of one form (all submitters), one page at a time.
- `submittable_list_labels`: List labels. List the labels the organization uses to tag submissions. Use the label ids in the submission filters.
- `submittable_list_team_members`: List team members. List the organization's team members with their email, title, permission level and roles.

### Your UsefulAPI plan (4)

- `submittable_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `submittable_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Submittable tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `submittable_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Submittable (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `submittable_cancel_subscription`: Cancel the paid plan. Cancel every paid Submittable subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run submittable\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Submittable in Claude or ChatGPT?

See the submissions that came in this week. Read one applicant's answers. Track submissions by status or label. Review all answers to one form. Check who is on the review team. See [what you can do](https://usefulapi.io/submittable/#uses) for the details.

### Is this an official Submittable product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Submittable. The server calls the Submittable API with your own Submittable access, so it sees only the data that your account can see.

### How do I connect Submittable to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Submittable by UsefulAPI** and the URL `https://submittable.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Submittable organization API key**. Then turn on **Submittable by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http submittable https://submittable.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/submittable/#connect).

### How do I connect Submittable to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Submittable by UsefulAPI** and the URL `https://submittable.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Submittable organization API key**. Then install **Submittable by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Submittable MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Submittable organization API key**. See [Before you connect](https://usefulapi.io/submittable/#setup) for where to find it.

### Do I put my Submittable key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Submittable organization API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Submittable credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Submittable API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Submittable.

### Can the AI change my Submittable data?

All 11 Submittable tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`submittable_usage_status` is free). They do not change the limits of the Submittable API, which still apply. Each subscription covers this Submittable server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `submittable_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `submittable_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `submittable_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Submittable tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `submittable_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Submittable MCP server page](https://usefulapi.io/submittable/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
