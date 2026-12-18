# Infermedica MCP server

> Run Infermedica symptom checks, diagnosis, triage and condition lookups. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Infermedica).

- Server URL: https://infermedica.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/infermedica/

## Connect Infermedica to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Infermedica by UsefulAPI, URL https://infermedica.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Infermedica%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finfermedica.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http infermedica https://infermedica.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install infermedica@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Infermedica by UsefulAPI' https://infermedica.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add infermedica --url https://infermedica.usefulapi.io/mcp`, then `codex mcp login infermedica`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Infermedica by UsefulAPI, URL https://infermedica.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Infermedica by UsefulAPI, URL https://infermedica.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://infermedica.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Infermedica App-Id** and **Infermedica App-Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both values in the Infermedica **Developer Portal → Applications**. They are used only to call the API on your behalf and to derive a private account id.

## Example requests

- What conditions fit headache, fever and nausea in a 45-year-old woman?
- Which specialist fits weeks of lower back pain in a 45-year-old man?
- What triage level fits chest pain and shortness of breath in a 45-year-old woman?
- What risk factors does the symptom checker ask about for a 45-year-old?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Infermedica server only.

## Tools (21)

### Read only (17)

- `infermedica_list_symptoms`: List symptoms. List all symptoms in the Infermedica medical model (optionally age-filtered).
- `infermedica_get_symptom`: Get symptom. Get a single symptom by its id.
- `infermedica_list_conditions`: List conditions. List all conditions (diseases) in the Infermedica medical model.
- `infermedica_get_condition`: Get condition. Get a single condition by its id.
- `infermedica_list_risk_factors`: List risk factors. List all risk factors in the Infermedica medical model.
- `infermedica_get_risk_factor`: Get risk factor. Get a single risk factor by its id.
- `infermedica_list_lab_tests`: List lab tests. List all lab tests (and their results) in the Infermedica medical model.
- `infermedica_get_lab_test`: Get lab test. Get a single lab test by its id.
- `infermedica_search_concepts`: Search concepts. Search the medical concept database for observations matching a phrase (autocomplete).
- `infermedica_get_info`: Get model info. Get metadata about the current Infermedica medical model (version, last update, concept counts).
- `infermedica_diagnosis`: Compute diagnosis. Run the diagnostic engine over the collected evidence — returns the next question to ask, ranked candidate conditions with probabilities, and a should\_stop flag. Non-mutating computation.
- `infermedica_triage`: Compute triage. Recommend a triage level (emergency\_ambulance | emergency | consultation\_24 | consultation | self\_care) plus any serious/emergency observations, given the evidence. Non-mutating computation.
- `infermedica_explain`: Explain condition. Explain which evidence supports or conflicts with a given target condition, for the collected evidence. Non-mutating computation.
- `infermedica_suggest`: Suggest observations. Suggest additional symptoms/observations the patient is likely to have, to speed up the interview. Non-mutating computation.
- `infermedica_rationale`: Get question rationale. Explain WHY the diagnostic engine wants to ask its next question, given the evidence. Non-mutating computation.
- `infermedica_parse`: Parse clinical text. Extract clinical mentions (symptoms / risk factors) and their states from free-text describing complaints, mapping them to Infermedica evidence ids (NLP). Non-mutating computation.
- `infermedica_recommend_specialist`: Recommend specialist. Recommend the most appropriate medical specialist and consultation channel for the collected evidence (accepts the same body as diagnosis/triage). Non-mutating computation.

### Your UsefulAPI plan (4)

- `infermedica_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `infermedica_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Infermedica tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `infermedica_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Infermedica (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `infermedica_cancel_subscription`: Cancel the paid plan. Cancel every paid Infermedica subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run infermedica\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Infermedica in Claude or ChatGPT?

Look up a symptom, condition or risk factor. Find the concept id for a phrase. Browse the symptoms, conditions or risk factors in the model. Browse lab tests and their results. Check the version and size of the medical model. See [what you can do](https://usefulapi.io/infermedica/#uses) for the details.

### Is this an official Infermedica product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Infermedica. The server calls the Infermedica API with your own Infermedica access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Infermedica to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Infermedica by UsefulAPI** and the URL `https://infermedica.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Infermedica App-Id** and **Infermedica App-Key**. Then turn on **Infermedica by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http infermedica https://infermedica.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/infermedica/#connect).

### How do I connect Infermedica to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Infermedica by UsefulAPI** and the URL `https://infermedica.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Infermedica App-Id** and **Infermedica App-Key**. Then install **Infermedica by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Infermedica MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Infermedica App-Id** and **Infermedica App-Key**. See [Before you connect](https://usefulapi.io/infermedica/#setup) for where to find them.

### Do I put my Infermedica key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Infermedica App-Id** and **Infermedica App-Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Infermedica credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Infermedica API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Infermedica.

### Can the AI change my Infermedica data?

All 17 Infermedica tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`infermedica_usage_status` is free). They do not change the limits of the Infermedica API, which still apply. Each subscription covers this Infermedica server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `infermedica_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `infermedica_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `infermedica_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Infermedica tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `infermedica_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Infermedica MCP server page](https://usefulapi.io/infermedica/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
