# SmartRecruiters MCP server

> Search jobs and candidates, read applications, and add candidate tags in SmartRecruiters. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SmartRecruiters).

- Server URL: https://smartrecruiters.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smartrecruiters/

## Connect SmartRecruiters to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SmartRecruiters by UsefulAPI, URL https://smartrecruiters.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SmartRecruiters%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmartrecruiters.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smartrecruiters https://smartrecruiters.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smartrecruiters@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SmartRecruiters by UsefulAPI' https://smartrecruiters.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smartrecruiters --url https://smartrecruiters.usefulapi.io/mcp`, then `codex mcp login smartrecruiters`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SmartRecruiters by UsefulAPI, URL https://smartrecruiters.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SmartRecruiters by UsefulAPI, URL https://smartrecruiters.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smartrecruiters.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartRecruiters API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in SmartRecruiters → **Settings → Credential Manager → New Credential → API Key**. An Administrator must create it, and it is shown only once. The key is used only to call the SmartRecruiters API on your behalf; it is never shown to anyone.

## Example requests

- Which jobs in our company are open right now, and how many candidates applied to each?
- Show me the candidates who applied for the Senior Engineer job this week.
- What is the status of candidate 1234 for the Product Manager role?
- Tag candidate 1234 as 'shortlist-2026' without removing their other tags.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SmartRecruiters server only.

## Tools (18)

### Read only (10)

- `smartrecruiters_search_jobs`: Search jobs. Search the company's job requisitions by keyword, status, city, department or update time. Returns content with each job, totalFound and nextPageId.
- `smartrecruiters_get_job`: Get job. Get one job requisition by id: title, status, location, department and hiring team.
- `smartrecruiters_search_candidates`: Search candidates. Search candidates who have at least one job application, by keyword, job, status, tag or update time. Returns content, totalFound and nextPageId. Call one page at a time: this endpoint allows one concurrent request.
- `smartrecruiters_get_candidate`: Get candidate. Get one candidate's profile by id: name, contact details, source, tags and properties.
- `smartrecruiters_get_candidate_application`: Get candidate application. Get one candidate's application to one job: status, substatus, rating and screening answers.
- `smartrecruiters_list_candidate_attachments`: List candidate attachments. List the files attached to a candidate, such as a CV or cover letter (metadata only).
- `smartrecruiters_search_offers`: Search offers. Search job offers by status, keyword or posting id. The key must belong to a user with the Extended or Admin system role.
- `smartrecruiters_list_users`: List users. List the users of the company, such as recruiters and hiring managers, with name, email and system role.
- `smartrecruiters_get_job_ads`: List job ads. List the job ads of one job: title, language, posting status and visibility.
- `smartrecruiters_get_job_ad`: Get job ad. Get one job ad of a job: title, language, posting status and visibility.

### Changes data (4)

- `smartrecruiters_add_candidate_tags`: Add candidate tags. Add tags to one candidate. Existing tags stay; this call never replaces or removes tags. Up to 100 tags, 150 characters each.
- `smartrecruiters_publish_job_ad`: Publish job ad. WRITE: publish one job ad to internal sources (career pages, job widget, Facebook app, WordPress plugin, posting API) and, by default, to free job aggregators. Visibility defaults to PUBLIC, so the ad becomes public. Ask the user before publishing.
- `smartrecruiters_unpublish_job_ad`: Unpublish job ad. WRITE: remove one job ad from all sources, including career pages and job aggregators. Ask the user before unpublishing.
- `smartrecruiters_update_job`: Update job. WRITE: change one job requisition with JSON Patch operations (RFC 6902 add, replace or remove), applied in order. Some changes can start an approval workflow. Ask the user before changing a job. SmartRecruiters: PATCH /jobs/{jobId}, Content-Type application/json-patch+json.

### Your UsefulAPI plan (4)

- `smartrecruiters_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smartrecruiters_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SmartRecruiters tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smartrecruiters_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SmartRecruiters (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smartrecruiters_cancel_subscription`: Cancel the paid plan. Cancel every paid SmartRecruiters subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smartrecruiters\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SmartRecruiters in Claude or ChatGPT?

Track open jobs and their candidates. Review one candidate's application. Tag candidates for a shortlist. Check recruiters and job offers. See [what you can do](https://usefulapi.io/smartrecruiters/#uses) for the details.

### Is this an official SmartRecruiters product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SmartRecruiters. The server calls the SmartRecruiters API with your own SmartRecruiters access, so it sees only the data that your account can see.

### How do I connect SmartRecruiters to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SmartRecruiters by UsefulAPI** and the URL `https://smartrecruiters.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SmartRecruiters API key**. Then turn on **SmartRecruiters by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smartrecruiters https://smartrecruiters.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smartrecruiters/#connect).

### How do I connect SmartRecruiters to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SmartRecruiters by UsefulAPI** and the URL `https://smartrecruiters.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SmartRecruiters API key**. Then install **SmartRecruiters by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SmartRecruiters MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SmartRecruiters API key**. See [Before you connect](https://usefulapi.io/smartrecruiters/#setup) for where to find it.

### Do I put my SmartRecruiters key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartRecruiters API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SmartRecruiters credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SmartRecruiters API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SmartRecruiters.

### Can the AI change my SmartRecruiters data?

Yes, if you approve it. 4 of the 14 SmartRecruiters tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smartrecruiters_usage_status` is free). They do not change the limits of the SmartRecruiters API, which still apply. Each subscription covers this SmartRecruiters server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smartrecruiters_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smartrecruiters_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smartrecruiters_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SmartRecruiters tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smartrecruiters_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SmartRecruiters MCP server page](https://usefulapi.io/smartrecruiters/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
