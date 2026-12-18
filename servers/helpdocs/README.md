# HelpDocs MCP server

> Search and read articles and reader stats; create and publish article drafts in HelpDocs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HelpDocs).

- Server URL: https://helpdocs.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/helpdocs/

## Connect HelpDocs to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HelpDocs by UsefulAPI, URL https://helpdocs.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HelpDocs%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhelpdocs.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http helpdocs https://helpdocs.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install helpdocs@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HelpDocs by UsefulAPI' https://helpdocs.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add helpdocs --url https://helpdocs.usefulapi.io/mcp`, then `codex mcp login helpdocs`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HelpDocs by UsefulAPI, URL https://helpdocs.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HelpDocs by UsefulAPI, URL https://helpdocs.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://helpdocs.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HelpDocs API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in HelpDocs → **Settings → API** (create a key with read permission, and write permission if you want drafts and publishing). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our help articles are about refunds, and which of them are out of date?
- What did readers search for last month that we have no article for?
- Draft a new article about changing a password, then show me the draft.
- Publish the draft of the billing FAQ article once I have checked it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HelpDocs server only.

## Tools (20)

### Read only (13)

- `helpdocs_list_articles`: List articles. List knowledge base articles, with optional filters by category, tag, language, search term or update time. Set include\_body to get article text. Good first call to see what the help center holds.
- `helpdocs_get_article`: Get an article. Get one article by id: title, body, category, tags, permission groups and publish state. Set working\_copy to read the unpublished draft.
- `helpdocs_list_article_versions`: List article versions. List the saved versions of one article, newest first, to see its edit history.
- `helpdocs_list_tags`: List article tags. List every article tag in use, with how many articles carry each one.
- `helpdocs_search_articles`: Search articles. Full-text search across the account's published articles, with relevance scores. Use it to find the article that answers a question.
- `helpdocs_list_categories`: List categories. List the categories that organise articles, with their parent links. Set include\_article\_counts to see how many articles each holds.
- `helpdocs_get_category`: Get a category. Get one category by id: title, description, parent, permission groups and language.
- `helpdocs_list_languages`: List languages. List the languages the account's articles and categories are translated into.
- `helpdocs_list_permission_groups`: List permission groups. List the permission groups that limit which readers may see which articles and categories.
- `helpdocs_list_variables`: List variables. List reusable variables, such as a product name, that articles fill in when they render.
- `helpdocs_list_clips`: List clips. List reusable content clips that articles embed, so shared copy is written once. Set template to list only template clips.
- `helpdocs_get_top_articles`: Get most-viewed articles. Get the most-viewed articles for a period, to see what readers use most.
- `helpdocs_get_search_terms`: Get reader search terms. Get what readers searched for in the help center during a period, to find missing or unclear articles.

### Changes data (3)

- `helpdocs_create_article`: Create an article draft. Create a new article as an unpublished draft in a category. It is not visible to readers until helpdocs\_publish\_article runs.
- `helpdocs_update_article`: Update an article draft. Change an article's title, body, description, slug, tags or category. The change is saved to the working copy (a draft) and is not live until helpdocs\_publish\_article runs.
- `helpdocs_publish_article`: Publish an article. Publish an article's working copy, so readers see the latest draft on the live help center. Readers see it at once.

### Your UsefulAPI plan (4)

- `helpdocs_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `helpdocs_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HelpDocs tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `helpdocs_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HelpDocs (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `helpdocs_cancel_subscription`: Cancel the paid plan. Cancel every paid HelpDocs subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run helpdocs\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HelpDocs in Claude or ChatGPT?

Find the article that answers a question. Find gaps from reader search terms. Draft an article and publish it after review. Review an article's edit history. Reuse shared copy and variables. See [what you can do](https://usefulapi.io/helpdocs/#uses) for the details.

### Is this an official HelpDocs product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HelpDocs. The server calls the HelpDocs API with your own HelpDocs access, so it sees only the data that your account can see.

### How do I connect HelpDocs to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HelpDocs by UsefulAPI** and the URL `https://helpdocs.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HelpDocs API key**. Then turn on **HelpDocs by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http helpdocs https://helpdocs.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/helpdocs/#connect).

### How do I connect HelpDocs to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HelpDocs by UsefulAPI** and the URL `https://helpdocs.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HelpDocs API key**. Then install **HelpDocs by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HelpDocs MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HelpDocs API key**. See [Before you connect](https://usefulapi.io/helpdocs/#setup) for where to find it.

### Do I put my HelpDocs key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HelpDocs API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HelpDocs credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HelpDocs API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HelpDocs.

### Can the AI change my HelpDocs data?

Yes, if you approve it. 3 of the 16 HelpDocs tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`helpdocs_usage_status` is free). They do not change the limits of the HelpDocs API, which still apply. Each subscription covers this HelpDocs server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `helpdocs_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `helpdocs_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `helpdocs_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HelpDocs tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `helpdocs_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HelpDocs MCP server page](https://usefulapi.io/helpdocs/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
