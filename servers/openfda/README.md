# openFDA MCP server

> Search openFDA drug, device, food and adverse-event datasets. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by openFDA).

- Server URL: https://openfda.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/openfda/

## Connect openFDA to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name openFDA by UsefulAPI, URL https://openfda.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=openFDA%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fopenfda.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http openfda https://openfda.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install openfda@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'openFDA by UsefulAPI' https://openfda.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add openfda --url https://openfda.usefulapi.io/mcp`, then `codex mcp login openfda`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name openFDA by UsefulAPI, URL https://openfda.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name openFDA by UsefulAPI, URL https://openfda.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://openfda.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your email address and a 6-digit code. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

openFDA needs no credential. An optional key only raises the public rate limit.

## Example requests

- What are the most commonly reported side effects of ibuprofen?
- Have there been any Class I food recalls for peanut products recently?
- Is amoxicillin currently listed as a drug shortage, and what is the reason?
- What warnings are on the official label for metformin?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this openFDA server only.

## Tools (18)

### Read only (14)

- `openfda_search_drug_events`: Search drug adverse-event reports (FAERS). Search the FDA Adverse Event Reporting System (FAERS): reports of drug side effects, adverse reactions and medication errors submitted to the FDA. Returns individual case reports. openFDA drug/event endpoint.
- `openfda_search_drug_labels`: Search drug product labels (SPL). Search Structured Product Labeling (SPL): the official prescribing information for drugs — indications, warnings, dosage, adverse reactions, drug interactions and more. openFDA drug/label endpoint.
- `openfda_search_drug_ndc`: Search the National Drug Code directory. Search the National Drug Code (NDC) directory: every drug product's code, name, dosage form, route, active ingredients, marketing status and labeler. openFDA drug/ndc endpoint.
- `openfda_search_drug_recalls`: Search drug recall enforcement reports. Search drug recall enforcement reports: recalled drug products with the reason, classification (Class I/II/III), recalling firm, distribution and status. openFDA drug/enforcement endpoint.
- `openfda_search_drugsfda`: Search Drugs@FDA approved products. Search Drugs@FDA: FDA-approved drug products and their applications (NDA/ANDA/BLA), sponsors, approval dates, products and submissions. openFDA drug/drugsfda endpoint.
- `openfda_search_drug_shortages`: Search drug shortages. Search current and resolved drug shortages: the affected product, status, reason, availability and related dates. openFDA drug/shortages endpoint.
- `openfda_search_device_events`: Search device adverse-event reports (MAUDE). Search the MAUDE database: medical device adverse events — reported injuries, deaths and malfunctions involving medical devices. openFDA device/event endpoint.
- `openfda_search_device_510k`: Search 510(k) premarket clearances. Search 510(k) premarket notification clearances: devices cleared for market as substantially equivalent to a predicate, with applicant, decision, product code and dates. openFDA device/510k endpoint.
- `openfda_search_device_recalls`: Search device recalls. Search medical device recalls: recalled devices with the reason, recalling firm, classification, product code and status. openFDA device/recall endpoint.
- `openfda_search_device_classification`: Search device classification. Search the FDA device classification database: a device type's product code, device class (I/II/III), regulation number, medical specialty and submission requirements. openFDA device/classification endpoint.
- `openfda_search_food_events`: Search food/supplement/cosmetic adverse events (CAERS). Search the CFSAN Adverse Event Reporting System (CAERS): adverse events and product complaints for foods, dietary supplements and cosmetics. openFDA food/event endpoint.
- `openfda_search_food_recalls`: Search food recall enforcement reports. Search food recall enforcement reports: recalled food products with the reason, classification (Class I/II/III), recalling firm, distribution state and status. openFDA food/enforcement endpoint.
- `openfda_count`: Count/aggregate over an openFDA dataset. openFDA's most valuable feature: aggregate over any dataset by a field to get a top-terms histogram (returns `results: [{term, count}]` instead of records). Use the '.exact' field suffix to count whole phrases. Example: endpoint 'drug/event', field 'patient.reaction.reactionmeddrapt.exact', search 'patient.drug.medicinalproduct:"aspirin"' → the most common reactions reported for aspirin.
- `openfda_query`: Query any openFDA endpoint (generic). Generic escape hatch to query ANY supported openFDA endpoint with the full parameter set — covers the less-common datasets (device/pma, device/registrationlisting, device/udi, device/covid19serology, drug/orangebook, other/nsde, other/substance, tobacco/problem, etc.). Use the named search tools for the common datasets; use this for everything else or for advanced queries. openFDA REST API.

### Your UsefulAPI plan (4)

- `openfda_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `openfda_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the openFDA tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `openfda_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for openFDA (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `openfda_cancel_subscription`: Cancel the paid plan. Cancel every paid openFDA subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run openfda\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with openFDA in Claude or ChatGPT?

Review a drug's prescribing information. Find the most reported side effects of a drug. Look up drug recalls and shortages. Find food recalls and food adverse events. Check device clearance, class, recalls and events. Look up approved drug products and drug codes. See [what you can do](https://usefulapi.io/openfda/#uses) for the details.

### Is this an official openFDA product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by openFDA. The server calls the public openFDA API for you.

### How do I connect openFDA to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **openFDA by UsefulAPI** and the URL `https://openfda.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your email and the 6-digit code from **login@usefulapi.io** (no openFDA key needed). Then turn on **openFDA by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http openfda https://openfda.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/openfda/#connect).

### How do I connect openFDA to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **openFDA by UsefulAPI** and the URL `https://openfda.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your email and the 6-digit code from **login@usefulapi.io** (no openFDA key needed). Then install **openFDA by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted openFDA MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where it runs. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

Only an email address. You do not need a key for openFDA.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your email address and a 6-digit code. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### Can the AI change my openFDA data?

All 14 openFDA tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`openfda_usage_status` is free). They do not change the limits of the openFDA API, which still apply. Each subscription covers this openFDA server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `openfda_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `openfda_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `openfda_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a openFDA tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `openfda_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [openFDA MCP server page](https://usefulapi.io/openfda/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
