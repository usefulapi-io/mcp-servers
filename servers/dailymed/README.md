# DailyMed MCP server

> Search DailyMed drug labels, SPLs, NDCs and packaging. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DailyMed).

- Server URL: https://dailymed.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dailymed/

## Connect DailyMed to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DailyMed by UsefulAPI, URL https://dailymed.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DailyMed%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdailymed.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dailymed https://dailymed.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dailymed@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DailyMed by UsefulAPI' https://dailymed.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dailymed --url https://dailymed.usefulapi.io/mcp`, then `codex mcp login dailymed`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DailyMed by UsefulAPI, URL https://dailymed.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DailyMed by UsefulAPI, URL https://dailymed.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dailymed.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your email address and a 6-digit code. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

DailyMed needs no credential.

## Example requests

- Find the label for the drug ibuprofen and its latest version.
- What package sizes and codes exist for amoxicillin?
- Show the active ingredients listed on the acetaminophen label.
- Show the packaging images listed for the ibuprofen label.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this DailyMed server only.

## Tools (16)

### Read only (12)

- `dailymed_search_labels`: Search FDA drug labels (SPLs). Search Structured Product Labels (SPLs) — one label per marketed drug product. Filter by drug name, NDC, RxCUI, UNII, application (NDA/ANDA) number, marketing category, or publish date. Returns setid, title, spl\_version and published\_date for each match (use the setid with dailymed\_get\_label and the label\_\* tools).
- `dailymed_get_label`: Get full SPL label document (XML). Fetch the complete Structured Product Label for a SETID as HL7 v3 SPL XML — the full FDA-approved labeling: indications, dosage, warnings, boxed warning, adverse reactions, active/inactive ingredients, etc. NOTE: DailyMed serves the full document only as XML (there is no JSON form), so this returns raw XML text. Use dailymed\_search\_labels first to find the setid.
- `dailymed_label_history`: Get label version history. List every published version (spl\_version + published\_date) of a label for a SETID — useful to see how a drug's labeling has changed over time.
- `dailymed_label_ndcs`: Get NDC codes for a label. List the National Drug Codes (package-level NDCs) associated with a label's current version, for a SETID.
- `dailymed_label_media`: Get label media (images). List media assets (product/packaging images, with mime\_type and URL) for a label's current version, for a SETID.
- `dailymed_label_packaging`: Get label packaging & ingredients. Get packaging descriptions plus product names and active ingredients (name + strength) for each product in a label, by SETID.
- `dailymed_list_drug_names`: List / search drug names. List drug names in DailyMed (name + name\_type B=brand/G=generic). Pass drug\_name to filter by a substring — a fast way to discover exact spellings before searching labels.
- `dailymed_list_ndcs`: List all NDC codes. List National Drug Codes across all labels in DailyMed (paginated; the full set is large).
- `dailymed_list_rxcuis`: List product-level RxCUIs. List product-level RxNorm concept identifiers (rxcui + rxstring + rxtty term type) known to DailyMed (paginated).
- `dailymed_list_uniis`: List UNII active moieties. List FDA UNII codes and their active-moiety names (paginated). Use a unii\_code to filter labels in dailymed\_search\_labels.
- `dailymed_list_drug_classes`: List drug classes. List pharmacologic drug classes linked to labels (code, coding system, type — e.g. EPC Established Pharmacologic Class — and name).
- `dailymed_list_application_numbers`: List FDA application numbers. List FDA application numbers (NDA/ANDA/BLA) with their marketing category code, across all labels (paginated).

### Your UsefulAPI plan (4)

- `dailymed_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dailymed_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DailyMed tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dailymed_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DailyMed (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dailymed_cancel_subscription`: Cancel the paid plan. Cancel every paid DailyMed subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dailymed\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DailyMed in Claude or ChatGPT?

Find the label of a drug and its latest version. Read the full text of a drug label. See how a label changed over time. List package codes (NDC) and package sizes. Check active ingredients and packaging images. Find labels by NDC, RxCUI, UNII or application number. See [what you can do](https://usefulapi.io/dailymed/#uses) for the details.

### Is this an official DailyMed product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DailyMed. The server calls the public DailyMed API for you.

### How do I connect DailyMed to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DailyMed by UsefulAPI** and the URL `https://dailymed.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your email and the 6-digit code from **login@usefulapi.io** (no DailyMed key needed). Then turn on **DailyMed by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dailymed https://dailymed.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dailymed/#connect).

### How do I connect DailyMed to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DailyMed by UsefulAPI** and the URL `https://dailymed.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your email and the 6-digit code from **login@usefulapi.io** (no DailyMed key needed). Then install **DailyMed by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DailyMed MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where it runs. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

Only an email address. You do not need a key for DailyMed.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your email address and a 6-digit code. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### Can the AI change my DailyMed data?

All 12 DailyMed tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dailymed_usage_status` is free). They do not change the limits of the DailyMed API, which still apply. Each subscription covers this DailyMed server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dailymed_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dailymed_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dailymed_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DailyMed tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dailymed_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DailyMed MCP server page](https://usefulapi.io/dailymed/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
