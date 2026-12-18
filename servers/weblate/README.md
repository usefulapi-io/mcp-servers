# Weblate MCP server

> Read Weblate projects, strings, stats and changes; translate, suggest, comment and autotranslate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Weblate).

- Server URL: https://weblate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/weblate/

## Connect Weblate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Weblate by UsefulAPI, URL https://weblate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Weblate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fweblate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http weblate https://weblate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install weblate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Weblate by UsefulAPI' https://weblate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add weblate --url https://weblate.usefulapi.io/mcp`, then `codex mcp login weblate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Weblate by UsefulAPI, URL https://weblate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Weblate by UsefulAPI, URL https://weblate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://weblate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Weblate API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Weblate: your **profile (user menu) → Settings → API access**; it starts with `wlu_` (a project token, `wlp_`, limits the connection to one project). The token acts with your permissions, so a dedicated user makes its activity easy to track. The instance must be a public `https://` address without a path. Your token is used only to call the Weblate API on your behalf; it is never shown to anyone.

## Example requests

- How complete is each language in my app project?
- Which strings in German still need translating?
- Show the translation changes made this week and who made them.
- Which suggested translations are waiting for review in my project?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API token, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API token, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API token, 1,000,000 tool calls / month

Each paid plan covers this Weblate server only.

## Tools (27)

### Read only (17)

- `weblate_list_projects`: List projects. List the projects visible to this token: name, slug, website and settings (review workflow, access control).
- `weblate_get_project`: Get project. One project by slug: name, website, settings, instructions and links.
- `weblate_list_components`: List components. List translation components (one translatable file set in a repository), with repository, file mask, source language and status flags. Give a project to list only its components. Repository URLs have embedded credentials removed.
- `weblate_get_component`: Get component. One component: repository, branch, file mask, template, source language, commit and merge settings, lock state.
- `weblate_list_translations`: List translations. List the translations (one language each) of a component with their statistics: total, translated, fuzzy, percent, last change.
- `weblate_get_translation`: Get translation. One translation (a component in one language): statistics, language, file name, revision and links.
- `weblate_get_statistics`: Get translation statistics. Translation progress: strings and words total, translated, needing edit, with percentages and checks. Scope by project; add a component for per-language statistics of a component, add a language too for one translation.
- `weblate_list_project_languages`: List project languages. Per-language translation statistics for a whole project (code, total, translated, percentages).
- `weblate_list_languages`: List languages. List the languages known to this Weblate instance: code, name, text direction, plural forms.
- `weblate_list_units`: List strings (units). List or search translation strings (units): source, target, state (0 untranslated, 10 needs editing, 20 translated, 30 approved, 100 read-only), context, location, failing checks. Search with Weblate's query syntax, for example state:\<translated or has:suggestion. Give project + component + language to read one translation; without them all visible strings are searched.
- `weblate_get_unit`: Get string (unit). One string by id: source and target forms, state, context, location, flags, labels, explanation, suggestions/comments flags, web link.
- `weblate_list_unit_comments`: List string comments. Comments on one string (Weblate 5.15+).
- `weblate_list_suggestions`: List suggestions. List suggestions (proposed translations waiting for review), newest first (Weblate 2026.8+). Give a unit id for one string's suggestions.
- `weblate_list_changes`: List changes. The activity log: who changed or translated what, when, with the action name and the changed text. Scope by project, component or translation (language), or filter by user, action id and time range. GET /api/changes/ or the project/component/translation changes endpoint.
- `weblate_search_memory`: Search translation memory. Browse the translation memory entries visible to the token, filtered by source text (substring), languages or project.
- `weblate_lookup_memory`: Look up translation memory. Find translation memory matches (exact or fuzzy) for up to 20 source strings in one language pair. Read-only: nothing is stored.
- `weblate_get_repository_status`: Get repository status. Version-control status: pending changes to commit, upstream changes to merge, changes to push, remote commit, merge failure. For a project (summary of all its repositories) or one component.

### Changes data (6)

- `weblate_update_translation`: Update a translation. WRITE: set the translation of one string (replaces the current target). `target` is the list of plural forms. `state` is required (Weblate rejects a partial update without both): 0 untranslated with an empty target, 10 needs editing, 20 translated or 30 approved (approval needs the review workflow and permission). The number of plural forms must match the language. Changes are committed to the repository by Weblate's normal schedule.
- `weblate_add_suggestion`: Add a suggestion. WRITE: propose a translation for one string; normally a reviewer accepts it later, but the author's automatic upvote (or an existing identical suggestion) can reach the project's auto-accept threshold and apply it at once. Needs the Add suggestion permission and suggestions enabled (Weblate 2026.8+).
- `weblate_accept_suggestion`: Accept a suggestion. WRITE: apply a suggestion to its string (replaces the current translation). `approve` also marks it approved (review workflow and permission needed). Weblate 2026.8+.
- `weblate_add_unit_comment`: Add a string comment. WRITE: add a comment to one string (Markdown, @username mentions notify users). `scope` is global (all languages), translation (this language) or report (a source-string issue report; needs the review workflow). Weblate 5.12+.
- `weblate_repository_operation`: Run a repository operation. WRITE: commit (write pending translations into the local repository), pull (merge upstream changes) or push (publish committed changes to the remote repository) for a project or one component. Push changes the remote repository. reset and cleanup are not offered.
- `weblate_autotranslate`: Run automatic translation. WRITE: fill a translation automatically from other components (auto\_source others, default) or from machine translation (mt, needs engines). `mode` suggest only adds suggestions (default), translate writes translations, fuzzy marks them needing edit. `q` limits it to strings matching a search (default state:\<translated, the strings that are not translated yet); threshold is the minimum match score (default 80). Use background to schedule a task instead of waiting.

### Your UsefulAPI plan (4)

- `weblate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `weblate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Weblate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `weblate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Weblate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `weblate_cancel_subscription`: Cancel the paid plan. Cancel every paid Weblate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run weblate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Weblate in Claude or ChatGPT?

Check how complete each language is. Find strings that still need translating. Review suggestions and accept good ones. See who changed which translations. Translate a string, suggest a translation or comment. Fill missing translations automatically. See [what you can do](https://usefulapi.io/weblate/#uses) for the details.

### Is this an official Weblate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Weblate. The server calls the Weblate API with your own Weblate access, so it sees only the data that your account can see.

### How do I connect Weblate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Weblate by UsefulAPI** and the URL `https://weblate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Weblate API token**. Then turn on **Weblate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http weblate https://weblate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/weblate/#connect).

### How do I connect Weblate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Weblate by UsefulAPI** and the URL `https://weblate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Weblate API token**. Then install **Weblate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Weblate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Weblate API token**. See [Before you connect](https://usefulapi.io/weblate/#setup) for where to find it.

### Do I put my Weblate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Weblate API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Weblate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Weblate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Weblate.

### Can the AI change my Weblate data?

Yes, if you approve it. 6 of the 23 Weblate tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`weblate_usage_status` is free). They do not change the limits of the Weblate API, which still apply. Each subscription covers this Weblate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `weblate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `weblate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `weblate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Weblate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `weblate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Weblate MCP server page](https://usefulapi.io/weblate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
