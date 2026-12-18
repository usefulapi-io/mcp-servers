# RxNorm MCP server

> Look up drug names, RxCUIs, ingredients and interactions in RxNorm. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RxNorm).

- Server URL: https://rxnorm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rxnorm/

## Connect RxNorm to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RxNorm by UsefulAPI, URL https://rxnorm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RxNorm%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frxnorm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rxnorm https://rxnorm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rxnorm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RxNorm by UsefulAPI' https://rxnorm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rxnorm --url https://rxnorm.usefulapi.io/mcp`, then `codex mcp login rxnorm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RxNorm by UsefulAPI, URL https://rxnorm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RxNorm by UsefulAPI, URL https://rxnorm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rxnorm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your email address and a 6-digit code. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

RxNorm needs no credential.

## Example requests

- What is the standard drug code for atorvastatin 20 mg tablets?
- Which drug class does lisinopril belong to?
- Can you fix the spelling of 'metphormin' and find the right drug?
- Which national drug codes belong to amoxicillin 500 mg capsules?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this RxNorm server only.

## Tools (17)

### Read only (13)

- `rxnorm_find_rxcui_by_name`: Find RxCUI by name. Find RxNorm concept IDs (RxCUIs) matching a drug name string.
- `rxnorm_get_drugs`: Search drugs by name. Search drug products (all term types) matching a name, grouped by concept type.
- `rxnorm_get_concept_properties`: Get concept properties. Get the RxNorm properties (name, synonym, tty, language, suppress, umlscui) of a concept.
- `rxnorm_get_related_by_type`: Get related concepts by type. Get concepts related to a concept, restricted to the specified term types.
- `rxnorm_get_all_related`: Get all related concepts. Get every concept directly or indirectly related to a concept (all term types).
- `rxnorm_get_ndcs`: Get NDCs for a concept. Get the NDCs (National Drug Codes) associated with a concept.
- `rxnorm_get_history_status`: Get concept history / status. Get the status, history and attributes of a concept (active, remapped, quantified, etc).
- `rxnorm_get_property`: Get concept property. Get a named property (category, name, value) of a concept, e.g. ATC code or a synonym.
- `rxnorm_get_spelling_suggestions`: Get spelling suggestions. Get spelling suggestions for a possibly-misspelled drug name.
- `rxnorm_get_approximate_match`: Approximate term match. Fuzzy match a term against RxNorm names — tolerant of abbreviations, misspellings, and extra words.
- `rxnorm_get_term_types`: List term types. List all RxNorm term types (metadata), e.g. SCD, SBD, IN, BN.
- `rxnorm_get_drug_classes`: Get drug classes for a drug. Get the drug classes that contain a drug, by drug name (RxClass API).
- `rxnorm_get_class_members`: Get drug class members. Get the drugs belonging to a drug class (RxClass API).

### Your UsefulAPI plan (4)

- `rxnorm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rxnorm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RxNorm tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rxnorm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RxNorm (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rxnorm_cancel_subscription`: Cancel the paid plan. Cancel every paid RxNorm subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rxnorm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RxNorm in Claude or ChatGPT?

Find the standard code for a drug. Fix a misspelled drug name. Find a drug's class and the drugs in a class. List the national drug codes of a product. Explore related concepts and check status and history. See [what you can do](https://usefulapi.io/rxnorm/#uses) for the details.

### Is this an official RxNorm product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RxNorm. The server calls the public RxNorm API for you.

### How do I connect RxNorm to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RxNorm by UsefulAPI** and the URL `https://rxnorm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your email and the 6-digit code from **login@usefulapi.io** (no RxNorm key needed). Then turn on **RxNorm by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rxnorm https://rxnorm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rxnorm/#connect).

### How do I connect RxNorm to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RxNorm by UsefulAPI** and the URL `https://rxnorm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your email and the 6-digit code from **login@usefulapi.io** (no RxNorm key needed). Then install **RxNorm by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RxNorm MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where it runs. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

Only an email address. You do not need a key for RxNorm.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your email address and a 6-digit code. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### Can the AI change my RxNorm data?

All 13 RxNorm tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rxnorm_usage_status` is free). They do not change the limits of the RxNorm API, which still apply. Each subscription covers this RxNorm server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rxnorm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rxnorm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rxnorm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RxNorm tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rxnorm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RxNorm MCP server page](https://usefulapi.io/rxnorm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
