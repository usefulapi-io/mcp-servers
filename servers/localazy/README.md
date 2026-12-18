# Localazy MCP server

> Read Localazy projects, files, keys and glossary; submit translations, import keys, AI suggestions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Localazy).

- Server URL: https://localazy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/localazy/

## Connect Localazy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Localazy by UsefulAPI, URL https://localazy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Localazy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flocalazy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http localazy https://localazy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install localazy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Localazy by UsefulAPI' https://localazy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add localazy --url https://localazy.usefulapi.io/mcp`, then `codex mcp login localazy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Localazy by UsefulAPI, URL https://localazy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Localazy by UsefulAPI, URL https://localazy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://localazy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Localazy project token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it at **localazy.com/developer/tokens** (project owners only). A project token reaches that one project with read and write access, so the translation, glossary and import tools act as that project. Your token is used only to call the Localazy API on your behalf; it is never shown to anyone.

## Example requests

- Which projects do I have, and which files are in my app project?
- Show the French translations of the strings in my main app file.
- What machine translation suggestions exist for the string 'Add to cart' in German?
- Which terms are in our glossary for the app project?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per organization, 1,000,000 tool calls / month

Each paid plan covers this Localazy server only.

## Tools (21)

### Read only (11)

- `localazy_list_projects`: List projects. List the Localazy projects the token can reach (a project token reaches one project): id, slug, name, source language, your role and visibility. Optionally add owning-organization limits (keys used/available, feature flags) and per-language progress counts (active, review, current, translated, sourceChanged, needImprovement).
- `localazy_list_import_formats`: List import file types. List the file types Localazy can store strings as (type id, name, support for plurals/arrays/structured keys). The `json` type is what localazy\_import\_keys uses.
- `localazy_list_files`: List files. List the files in a project (id, name, type, optional path). Use a file id with localazy\_get\_file\_keys to read its strings.
- `localazy_get_file_keys`: Get file keys and translations. Read the strings of one file in one language: key id, key path, current translation (a string, an array or a plural object keyed @one/@other). Pages of up to 1000 keys; pass `next` for the following page. Set extra\_info for hidden/limit/deprecated/comment, no\_content to list keys without text. Counts against the project's daily fetch cap.
- `localazy_list_key_links`: List key links (duplicities). List links between duplicate source keys (key id, linked project id, linked key id), paged. Needs the Reviewer role.
- `localazy_list_cdn_metadata`: List CDN metadata files. List the Localazy CDN release tags of a project and the URL of each tag's metadata file (languages, plural rules). Needs the Manager role.
- `localazy_get_import_progress`: Get import progress. Progress of an import batch started with localazy\_import\_keys (pass its `import_batch`). The endpoint is used by Localazy's own API client but is not in the public docs yet, so the reply is returned as Localazy sends it.
- `localazy_get_tm_suggestions`: Get translation memory suggestions. Translation Memory suggestions for one source key into a target language: earlier translations of the same text, with the project they came from. Free; no Localazy credits.
- `localazy_get_mt_suggestions`: Get machine translation suggestions. Machine Translation suggestions (one per engine) for one source key into a target language. Free: it does not consume Localazy credits (Localazy AI does; see localazy\_translate\_with\_ai). The first request for a key can be slower. Nothing is saved.
- `localazy_list_glossary`: List glossary terms. All glossary terms of a project: id, description, translate/case-sensitive/exact-match flags and the term in each language.
- `localazy_get_glossary_term`: Get glossary term. One glossary term by id.

### Changes data (6)

- `localazy_create_glossary_term`: Create glossary term. WRITE: add one term to a project's glossary (max 1,000 terms per project). Needs the Reviewer role. The term guides translators and Localazy AI from now on.
- `localazy_update_glossary_term`: Update glossary term. WRITE: replace the content of one glossary term (the term list and any flags you pass overwrite the old values). Needs the Reviewer role. Read the term first with localazy\_get\_glossary\_term.
- `localazy_submit_translation`: Submit a translation. WRITE: set the translation of ONE source key in ONE target language. Reviewers, managers, owners and trusted translators set it as the current version (it overwrites the existing translation and goes live in the next download/CDN release); a translator's value is stored as a candidate for review. Values are stored as-is, with no placeholder, plural or length check, and the source language cannot be written. Check the reply's `stored`.
- `localazy_import_keys`: Import a few keys. WRITE: add or update up to 50 string keys in ONE file, in ONE language (flat key -\> text; use a key like "home.title" for the key name). Needs the Owner role. Nothing is deleted or deprecated, and Localazy does not overwrite existing current translations by default (translations identical to the source are skipped). By default the language is the project's source language, so this adds new source keys or changes the source text of existing ones (which marks their translations as changed); pass a different language to import translations, optionally through review with import\_as\_new. Imports count against the project's daily import cap (Free plan: 100/day). Returns an import\_batch id for localazy\_get\_import\_progress.
- `localazy_update_key_properties`: Update key comment/limit/visibility. WRITE: change a source key's translator comment, maximum translation length, or hidden flag (fields you omit stay as they are). Needs the Manager role. It does not change texts and cannot deprecate or delete the key.
- `localazy_translate_with_ai`: Translate texts with Localazy AI (spends credits). COSTS CREDITS: translate up to 10 texts with Localazy AI. Every call consumes Localazy credits from the account balance, by the number of translated words (see localazy.com/pricing); nothing is stored in the project, the translations are only returned. Limits: 10 requests/minute, 32 items and 16,384 characters per request. Beta. Needs the Owner role.

### Your UsefulAPI plan (4)

- `localazy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `localazy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Localazy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `localazy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Localazy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `localazy_cancel_subscription`: Cancel the paid plan. Cancel every paid Localazy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run localazy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Localazy in Claude or ChatGPT?

See your projects and the files in a project. Read the translations of a file in one language. Get translation suggestions for a string. Read, add or update glossary terms. Submit a translation for a string. Add or update string keys in a file. See [what you can do](https://usefulapi.io/localazy/#uses) for the details.

### Is this an official Localazy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Localazy. The server calls the Localazy API with your own Localazy access, so it sees only the data that your account can see.

### How do I connect Localazy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Localazy by UsefulAPI** and the URL `https://localazy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Localazy project token**. Then turn on **Localazy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http localazy https://localazy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/localazy/#connect).

### How do I connect Localazy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Localazy by UsefulAPI** and the URL `https://localazy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Localazy project token**. Then install **Localazy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Localazy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Localazy project token**. See [Before you connect](https://usefulapi.io/localazy/#setup) for where to find it.

### Do I put my Localazy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Localazy project token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Localazy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Localazy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Localazy.

### Can the AI change my Localazy data?

Yes, if you approve it. 6 of the 17 Localazy tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`localazy_usage_status` is free). They do not change the limits of the Localazy API, which still apply. Each subscription covers this Localazy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `localazy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `localazy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `localazy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Localazy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `localazy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Localazy MCP server page](https://usefulapi.io/localazy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
