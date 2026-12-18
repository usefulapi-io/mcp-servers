# Phrase MCP server

> Read projects, keys and translations; create keys and update translations in Phrase. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Phrase).

- Server URL: https://phrase.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/phrase/

## Connect Phrase to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Phrase by UsefulAPI, URL https://phrase.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Phrase%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fphrase.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http phrase https://phrase.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install phrase@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Phrase by UsefulAPI' https://phrase.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add phrase --url https://phrase.usefulapi.io/mcp`, then `codex mcp login phrase`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Phrase by UsefulAPI, URL https://phrase.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Phrase by UsefulAPI, URL https://phrase.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://phrase.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Phrase access token** and **Phrase account region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Phrase → **your profile → Access tokens**. Writes need a token with the write scope. Your token is used only to call the Phrase Strings API for you and to derive a private account id; it is never shown to anyone.

## Example requests

- Which keys in the web app project still have no German translation?
- List the translation jobs that are in progress and their due dates.
- Create a key named checkout.title tagged web in our project.
- Show the translations of the signup.button key in every locale.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Phrase server only.

## Tools (21)

### Read only (15)

- `phrase_list_projects`: List projects. List the Phrase projects this token can access, with their name, main format and account. Good first call to find a project\_id.
- `phrase_get_project`: Get project. Get one Phrase project: name, main format, account, space and timestamps.
- `phrase_list_accounts`: List accounts. List the Phrase accounts this token belongs to.
- `phrase_list_locales`: List locales. List the target and source locales (languages) of a project, with their codes and default flags.
- `phrase_get_locale`: Get locale. Get one locale of a project by its ID.
- `phrase_list_keys`: List keys. List translation keys of a project: names, descriptions, tags and data type. Keys hold no translation text; use phrase\_list\_translations for that. Search with q; wildcards and qualifiers follow Phrase's search syntax.
- `phrase_get_key`: Get key. Get one translation key: name, description, tags, plural flag and data type.
- `phrase_list_translations`: List translations. List translations of a project, optionally for one key or one locale, with content, review state and key and locale references.
- `phrase_get_translation`: Get translation. Get one translation by ID: content, unverified and excluded flags, state and locale.
- `phrase_list_jobs`: List jobs. List translation jobs of a project, optionally by state (draft, in\_progress, completed) or for one key.
- `phrase_get_job`: Get job. Get one translation job: name, state, due date, owner and the keys and locales it covers.
- `phrase_list_branches`: List branches. List the branches of a project that uses branching.
- `phrase_list_uploads`: List uploads. List the file uploads of a project: file name, format, state, tags and summary.
- `phrase_get_upload`: Get upload. Get one file upload by ID with its processing state and summary counts.
- `phrase_list_tags`: List tags. List the tags used on keys of a project.

### Changes data (2)

- `phrase_create_key`: Create key. Create one translation key (a source string) in a project. Needs a token with the write scope (HTTP 403 without it).
- `phrase_update_translation`: Update translation. Change one existing translation. Send content to replace the text (this overwrites it); omit content to change only the flags. Changing text can mark linked locale translations unverified unless minor\_change is true. Pluralized keys need plural\_suffix.

### Your UsefulAPI plan (4)

- `phrase_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `phrase_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Phrase tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `phrase_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Phrase (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `phrase_cancel_subscription`: Cancel the paid plan. Cancel every paid Phrase subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run phrase\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Phrase in Claude or ChatGPT?

Find keys that lack a translation. Track translation jobs. Check the processing of file uploads. Add a new source key. Correct one translation. See [what you can do](https://usefulapi.io/phrase/#uses) for the details.

### Is this an official Phrase product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Phrase. The server calls the Phrase API with your own Phrase access, so it sees only the data that your account can see.

### How do I connect Phrase to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Phrase by UsefulAPI** and the URL `https://phrase.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Phrase access token** and **Phrase account region**. Then turn on **Phrase by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http phrase https://phrase.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/phrase/#connect).

### How do I connect Phrase to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Phrase by UsefulAPI** and the URL `https://phrase.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Phrase access token** and **Phrase account region**. Then install **Phrase by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Phrase MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Phrase access token** and **Phrase account region**. See [Before you connect](https://usefulapi.io/phrase/#setup) for where to find them.

### Do I put my Phrase key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Phrase access token** and **Phrase account region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Phrase credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Phrase API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Phrase.

### Can the AI change my Phrase data?

Yes, if you approve it. 2 of the 17 Phrase tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`phrase_usage_status` is free). They do not change the limits of the Phrase API, which still apply. Each subscription covers this Phrase server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `phrase_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `phrase_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `phrase_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Phrase tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `phrase_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Phrase MCP server page](https://usefulapi.io/phrase/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
