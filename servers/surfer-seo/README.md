# Surfer SEO MCP server

> Read SEO terms, scores and drafts; create and update Content Editors in Surfer SEO. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Surfer SEO).

- Server URL: https://surfer-seo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/surfer-seo/

## Connect Surfer SEO to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Surfer SEO by UsefulAPI, URL https://surfer-seo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Surfer%20SEO%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsurfer-seo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http surfer-seo https://surfer-seo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install surfer-seo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Surfer SEO by UsefulAPI' https://surfer-seo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add surfer-seo --url https://surfer-seo.usefulapi.io/mcp`, then `codex mcp login surfer-seo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Surfer SEO by UsefulAPI, URL https://surfer-seo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Surfer SEO by UsefulAPI, URL https://surfer-seo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://surfer-seo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Surfer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Get the key in Surfer under **Settings → API** (ask Surfer support for it). Only the **account owner** can use it, and the account needs the **Peace of Mind or Enterprise** plan. Your key is sent only to Surfer to make calls on your behalf.

## Example requests

- List my Surfer workspaces and the Content Editors in the main one that are still scheduled.
- Show the SEO terms and structure Surfer recommends for my completed draft about 'seo tools'.
- Replace the text of this Content Editor with the Markdown I paste, then show the new SEO score.
- Which AI Search facts does Surfer suggest for my article on running shoes?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Surfer SEO server only.

## Tools (30)

### Read only (21)

- `surfer_list_workspaces`: List workspaces. List the Surfer workspaces of the account (each brand or site has one). Start here to get a workspace\_id.
- `surfer_list_content_editors`: List Content Editors. List the Content Editor documents (articles being optimized) in one workspace. Filters by state and creation date; the date range is limited to 90 days.
- `surfer_get_content_editor`: Get a Content Editor. Get one Content Editor: its state, keywords, location, settings, permalinks, outline status and the unified content\_score.
- `surfer_get_content`: Get Content Editor text. Get the current text of a completed Content Editor, as Markdown (default) or HTML. Surfer API: GET .../content\_editors/{id}/content.
- `surfer_get_seo_guidelines`: Get SEO guidelines. Get the full SEO Guidelines of a completed Content Editor in one response: score, status, terms, structure, topics and competitors. The response can be large; use the single-block tools for one part. Surfer API: GET .../seo\_guidelines.
- `surfer_get_seo_score`: Get SEO score. Get the SEO score (0-100) of a completed Content Editor, with its status and calculated\_at time. Surfer API: GET .../seo\_guidelines/score.
- `surfer_get_seo_terms`: Get SEO terms. Get the recommended terms (keywords to use and how often) for a completed Content Editor. Surfer API: GET .../seo\_guidelines/terms.
- `surfer_get_seo_structure`: Get SEO structure. Get the recommended page structure (headings, word counts, paragraphs) for a completed Content Editor. Surfer API: GET .../seo\_guidelines/structure.
- `surfer_get_seo_topics_and_questions`: Get topics and questions. Get the topics and questions the article should cover, for a completed Content Editor. Surfer API: GET .../seo\_guidelines/topics\_and\_questions.
- `surfer_get_seo_competitors`: Get SEO competitors. Get the competitor pages Surfer analyzed for the SERP of a completed Content Editor. Surfer API: GET .../seo\_guidelines/competitors.
- `surfer_get_ai_search_guidelines`: Get AI Search guidelines. Get the AI Search guidelines (how to make the text citable by AI answer engines) for a completed Content Editor. Surfer API: GET .../ai\_search\_guidelines.
- `surfer_get_ai_search_score`: Get AI Search score. Get the AI Search score and its factors for a completed Content Editor. Surfer API: GET .../ai\_search\_guidelines/score.
- `surfer_get_ai_search_facts`: Get AI Search facts. Get the facts Surfer suggests adding to the article for AI Search, for a completed Content Editor. Surfer API: GET .../ai\_search\_guidelines/facts.
- `surfer_get_outline`: Get outline. Get the structural outline of a completed Content Editor, as Markdown (default) or HTML. Empty while generation is pending. Surfer API: GET .../outline.
- `surfer_list_ai_articles`: List AI articles. List the AI articles generated for one Content Editor, with their states. Surfer API: GET .../content\_editors/{id}/ai\_articles.
- `surfer_get_ai_article`: Get an AI article. Get one AI article's state and metadata (new, generating\_outline, waiting\_for\_user\_input, writing, completed, failed). The vendor reference documents only state and metadata here; read the document text with surfer\_get\_content. Surfer API: GET .../ai\_articles/{article\_id}.
- `surfer_get_auto_optimize_job`: Get an Auto-Optimize job. Get the state of one Auto-Optimize job (executing, completed, failed or cancelled) and its result. Surfer API: GET .../auto\_optimize/{job\_id}.
- `surfer_list_content_templates`: List custom content templates. List the custom content templates of a workspace (reusable article structures).
- `surfer_list_custom_voices`: List custom voices. List the custom writing voices of a workspace (ids for custom\_voice\_id).
- `surfer_list_surfer_content_templates`: List Surfer content templates. List the built-in Surfer content templates (ids such as blog\_post for surfer\_template). Read-only.
- `surfer_list_locations`: List supported locations. List the country and region names Surfer supports (the location values for surfer\_create\_content\_editor). No key needed.

### Changes data (5)

- `surfer_create_content_editor`: Create a Content Editor. Create a Content Editor for a main keyword. Uses one Content Editor credit. Starts asynchronously: the state is scheduled and becomes completed later (poll surfer\_get\_content\_editor). Surfer API: POST .../content\_editors.
- `surfer_update_content`: Replace Content Editor text. Replace the whole text of a completed Content Editor. This overwrites the current text. Scores recalculate afterwards. Surfer API: PUT .../content\_editors/{id}/content.
- `surfer_customize_content_editor`: Customize a Content Editor. Change settings of a completed Content Editor. Only the fields you pass change. Surfer API: PATCH .../content\_editors/{id}.
- `surfer_start_auto_optimize`: Start Auto-Optimize. Start an Auto-Optimize run on a completed Content Editor. The run is asynchronous; its changes apply to the document with no review step. Poll surfer\_get\_auto\_optimize\_job for the state. Uses one Auto-Optimize run of the plan quota. Surfer API: POST .../auto\_optimize.
- `surfer_create_ai_article`: Generate an AI article. Start AI article generation from a completed Content Editor. Some plans spend an AI Article credit per call. Asynchronous: poll surfer\_get\_ai\_article. Surfer API: POST .../ai\_articles.

### Your UsefulAPI plan (4)

- `surfer_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `surfer_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Surfer SEO tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `surfer_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Surfer SEO (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `surfer_cancel_subscription`: Cancel the paid plan. Cancel every paid Surfer SEO subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run surfer\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Surfer SEO in Claude or ChatGPT?

Check the SEO brief of a finished draft. Compare a draft with the competing pages. Prepare a draft for AI answer engines. Start a Content Editor for a new keyword. Replace an article with a new Markdown draft. See [what you can do](https://usefulapi.io/surfer-seo/#uses) for the details.

### Is this an official Surfer SEO product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Surfer SEO. The server calls the Surfer SEO API with your own Surfer SEO access, so it sees only the data that your account can see.

### How do I connect Surfer SEO to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Surfer SEO by UsefulAPI** and the URL `https://surfer-seo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Surfer API key**. Then turn on **Surfer SEO by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http surfer-seo https://surfer-seo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/surfer-seo/#connect).

### How do I connect Surfer SEO to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Surfer SEO by UsefulAPI** and the URL `https://surfer-seo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Surfer API key**. Then install **Surfer SEO by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Surfer SEO MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Surfer API key**. See [Before you connect](https://usefulapi.io/surfer-seo/#setup) for where to find it.

### Do I put my Surfer SEO key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Surfer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Surfer SEO credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Surfer SEO API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Surfer SEO.

### Can the AI change my Surfer SEO data?

Yes, if you approve it. 5 of the 26 Surfer SEO tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`surfer_usage_status` is free). They do not change the limits of the Surfer SEO API, which still apply. Each subscription covers this Surfer SEO server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `surfer_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `surfer_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `surfer_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Surfer SEO tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `surfer_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Surfer SEO MCP server page](https://usefulapi.io/surfer-seo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
