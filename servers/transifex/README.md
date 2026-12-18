# Transifex MCP server

> Read projects, resources, strings, progress and tasks; create projects in Transifex. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Transifex).

- Server URL: https://transifex.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/transifex/

## Connect Transifex to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Transifex by UsefulAPI, URL https://transifex.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Transifex%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftransifex.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http transifex https://transifex.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install transifex@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Transifex by UsefulAPI' https://transifex.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add transifex --url https://transifex.usefulapi.io/mcp`, then `codex mcp login transifex`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Transifex by UsefulAPI, URL https://transifex.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Transifex by UsefulAPI, URL https://transifex.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://transifex.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Transifex API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Transifex → your profile → **User settings → API token** → Generate a token. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our projects still have untranslated strings, and for which languages?
- List the translation tasks that are open in our organization and when they are due.
- Show the translation progress for the French language in the website project.
- Create a private project called Mobile App Strings in our organization.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Transifex server only.

## Tools (18)

### Read only (13)

- `transifex_get_user`: Get a user. Get one Transifex user by id: name, username and account details the token can see. Use it to check who the token belongs to.
- `transifex_list_organizations`: List organizations. List the organizations the token belongs to, with their slugs and ids. Start here to find the organization id for other tools.
- `transifex_get_organization`: Get an organization. Get one organization by id: name, slug and settings.
- `transifex_list_projects`: List projects. List the projects of one organization: name, slug, archived state and target languages. Transifex API: GET /projects (filter\[organization\] is required).
- `transifex_get_project`: Get a project. Get one project by id: name, description, privacy, archived state and maintainers.
- `transifex_list_languages`: List languages. List the languages Transifex supports, with codes, names and plural rules. Use it to check a language code before you use it in other tools.
- `transifex_list_resources`: List resources. List the resources (translatable files) of one project: name, slug, priority and categories. Transifex API: GET /resources (filter\[project\] is required).
- `transifex_get_resource`: Get a resource. Get one resource by id: name, slug, priority, categories and whether it accepts translations.
- `transifex_list_resource_strings`: List source strings. List the source strings of one resource: key, source text, context and tags, a page at a time. Transifex API: GET /resource\_strings (filter\[resource\] is required).
- `transifex_list_resource_language_stats`: List translation progress. Show translation progress per resource and language: translated, reviewed and proofread counts and last update times. Transifex API: GET /resource\_language\_stats (filter\[project\] is required).
- `transifex_list_tasks`: List tasks. List translation tasks of one organization: name, status, languages, due date and owner. Transifex API: GET /tasks (filter\[organization\] is required).
- `transifex_get_task`: Get a task. Get one translation task by id: name, status, languages, assignees, due date and completion time.
- `transifex_list_glossaries`: List glossaries. List the glossaries of one organization: name, slug and source language. Transifex API: GET /glossaries (filter\[organization\] is required).

### Changes data (1)

- `transifex_create_project`: Create a project. Create a new project in an organization with a name, slug and privacy flag. It only creates; it deletes nothing and adds no translations. A repeat with the same slug fails and changes nothing.

### Your UsefulAPI plan (4)

- `transifex_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `transifex_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Transifex tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `transifex_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Transifex (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `transifex_cancel_subscription`: Cancel the paid plan. Cancel every paid Transifex subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run transifex\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Transifex in Claude or ChatGPT?

Find languages that still need translations. Review the source strings of a resource. Check open translation tasks. List the glossaries of an organization. Create a project for a new app. See [what you can do](https://usefulapi.io/transifex/#uses) for the details.

### Is this an official Transifex product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Transifex. The server calls the Transifex API with your own Transifex access, so it sees only the data that your account can see.

### How do I connect Transifex to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Transifex by UsefulAPI** and the URL `https://transifex.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Transifex API token**. Then turn on **Transifex by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http transifex https://transifex.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/transifex/#connect).

### How do I connect Transifex to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Transifex by UsefulAPI** and the URL `https://transifex.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Transifex API token**. Then install **Transifex by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Transifex MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Transifex API token**. See [Before you connect](https://usefulapi.io/transifex/#setup) for where to find it.

### Do I put my Transifex key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Transifex API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Transifex credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Transifex API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Transifex.

### Can the AI change my Transifex data?

Yes, if you approve it. 1 of the 14 Transifex tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`transifex_usage_status` is free). They do not change the limits of the Transifex API, which still apply. Each subscription covers this Transifex server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `transifex_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `transifex_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `transifex_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Transifex tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `transifex_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Transifex MCP server page](https://usefulapi.io/transifex/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
