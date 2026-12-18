# Gem MCP server

> Read jobs, applications, candidates, interviews and CRM notes; add candidate notes in Gem. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gem).

- Server URL: https://gem.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gem/

## Connect Gem to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gem by UsefulAPI, URL https://gem.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gem%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgem.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gem https://gem.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gem@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gem by UsefulAPI' https://gem.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gem --url https://gem.usefulapi.io/mcp`, then `codex mcp login gem`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gem by UsefulAPI, URL https://gem.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gem by UsefulAPI, URL https://gem.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gem.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gem team API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A team admin creates the key in Gem → **Team Settings** (API keys). It is a 40-character string. The ATS tools need Gem ATS enabled on the account. Your key is used only to call the Gem API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which jobs are open right now, and how many applications does each one have?
- Show the active applications for the Senior Engineer job and their current stage.
- Find the CRM candidate with this email and list the notes the team wrote about them.
- Which interviews are scheduled for this week, and who is the organizer?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Gem server only.

## Tools (23)

### Read only (18)

- `gem_list_users`: List team users. List the users on the Gem team (id, name, email). Use the id as user\_id in other tools.
- `gem_list_candidates`: List CRM candidates. List candidates in the Gem CRM (name, emails, phone, location, profiles). Filter by email.
- `gem_get_candidate`: Get a CRM candidate. Get one CRM candidate by id.
- `gem_list_candidate_notes`: List notes on a CRM candidate. List the notes written on one CRM candidate.
- `gem_list_projects`: List CRM projects. List CRM projects (pipelines of candidates), with name, owner user\_id and archive state.
- `gem_get_project`: Get a CRM project. Get one CRM project by id, with its custom project fields.
- `gem_list_project_candidates`: List candidates in a CRM project. List the candidates in one CRM project.
- `gem_list_sequences`: List CRM sequences. List the outreach sequences in the Gem CRM (id, name, owner user\_id).
- `gem_list_jobs`: List ATS jobs. List ATS jobs with status, departments, offices and open dates. Filter by status or last update.
- `gem_get_job`: Get an ATS job. Get one ATS job by id.
- `gem_list_applications`: List ATS applications. List job applications in Gem ATS: candidate, job, current stage, status and last activity.
- `gem_get_application`: Get an ATS application. Get one ATS application by id, with its jobs and current stage.
- `gem_list_ats_candidates`: List ATS candidates. List candidates in Gem ATS (name, company, title, emails, phones, tags).
- `gem_get_ats_candidate`: Get an ATS candidate. Get one ATS candidate by id, with contact details, employments and education.
- `gem_list_offers`: List ATS offers. List job offers in Gem ATS with status, start date and compensation.
- `gem_list_scheduled_interviews`: List scheduled interviews. List scheduled interviews in Gem ATS with start and end times, status, and the organizer.
- `gem_list_openings`: List ATS openings. List the openings (open positions) that belong to ATS jobs, with status and updated time.
- `gem_list_ats_users`: List ATS users. List the users on the Gem ATS account (id, name, email, status).

### Changes data (1)

- `gem_create_candidate_note`: Add a note to a CRM candidate. Write a note on a CRM candidate, attributed to user\_id (get it from gem\_list\_users). The note is visible to the team unless is\_private is true.

### Your UsefulAPI plan (4)

- `gem_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gem_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gem tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gem_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gem (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gem_cancel_subscription`: Cancel the paid plan. Cancel every paid Gem subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gem\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gem in Claude or ChatGPT?

Review open jobs and the applications for them. Review the interviews scheduled this week. Look up a CRM candidate and the team's notes. Follow the candidates in a CRM project. Add a note to a CRM candidate. See [what you can do](https://usefulapi.io/gem/#uses) for the details.

### Is this an official Gem product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gem. The server calls the Gem API with your own Gem access, so it sees only the data that your account can see.

### How do I connect Gem to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gem by UsefulAPI** and the URL `https://gem.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gem team API key**. Then turn on **Gem by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gem https://gem.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gem/#connect).

### How do I connect Gem to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gem by UsefulAPI** and the URL `https://gem.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gem team API key**. Then install **Gem by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gem MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gem team API key**. See [Before you connect](https://usefulapi.io/gem/#setup) for where to find it.

### Do I put my Gem key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gem team API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gem credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gem API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gem.

### Can the AI change my Gem data?

Yes, if you approve it. 1 of the 19 Gem tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gem_usage_status` is free). They do not change the limits of the Gem API, which still apply. Each subscription covers this Gem server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gem_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gem_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gem_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gem tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gem_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gem MCP server page](https://usefulapi.io/gem/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
